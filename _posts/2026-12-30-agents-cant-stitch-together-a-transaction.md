---
layout: post
title: Agents Can’t Stitch Together a Transaction
tags:
  - ai
  - agents
  - security
---

Back in July I wrote that you should [let an AI agent do exactly as much as you can verify](https://jason.wadsworth.dev/how-much-should-you-let-an-ai-agent-do/). The agent shouldn’t hold the keys. It proposes an action, something outside it decides, and the decision rests on facts the agent can’t fake.

At re:Invent in December, AWS put [Greenlight for Agents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) into preview, and its open source agent sandbox, [Strands Box](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/), [came to AgentCore Runtime](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/) the same week. After digging into both, and sitting in on a session about Strands Box and Dogwood, I think they close the gap I wrote about significantly.

But not completely. The biggest piece left is one that no amount of chained operations can account for: transactions. If an agent can check a balance and then perform a transaction, a swarm of agents can attack that system. Agents can’t be used to just stitch together any operation a system can perform. Operations need to be thought out, and many of them need to do their own checks, inside the transaction.

## What Greenlight gets right

Greenlight is a policy engine that checks every tool call before it runs, outside the agent. The rules are written in Dogwood, an open source language that extends Cedar, and they run on an AgentCore gateway or inside a Strands Box, where shell commands, Python, network calls and MCP tools all pass through the same checks.

The part that matters most for July’s argument is that Dogwood rules remember. A rule can look back at the session’s earlier calls and responses and require a match. AWS’s own [example](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal-authoring.html) only pays out a claim if an approve_claim response with the same claim ID came back within the last hour.

That proves an approval happened for this claim. It doesn’t prove the approval was for this amount. For our refund, the rule can check both:

```
permit (
  principal,
  action == AgentCore::Action::"PaymentsAPI___issue_refund",
  resource == AgentCore::Gateway::"arn:aws:bedrock-agentcore:us-west-2:123456789012:gateway/payments-gw-a1b2c3d4e5"
)
when temporal {
  formerly within 1h AgentCore::Action::"PaymentsAPI___approve_refund"::response{
    eventResource: resource,
    output.chargeId: context.input.chargeId,
    output.amountCents: context.input.amountCents
  }
};
```

The refund goes through only if, within the last hour, the approval tool said yes for the same charge and the same amount the agent is now asking to refund. Both values come from the approval’s response, not from anything the agent says now, so it can’t get $50 approved and then refund $500.

Two design choices make that work. The approval tool should return an error when the person says no, because the gateway only records a response when a tool succeeds, so a response means yes. And it has to declare chargeId and amountCents in its output schema, because a rule can only check output fields a tool declares.

So the agent can’t skip the approval, can’t forge it, and can’t change the amount after the fact. There’s one catch, though. As written, one approval could cover two identical refunds in the same session. A second rule that forbids a refund once one has gone through for that charge closes that, at least for refunds that have finished. Of course, that still leaves the refunds that haven’t finished, and that turns out to be the bigger problem.

Greenlight also helps you get those rules right, and I think that’s the most important part of the product. An LLM drafts rules from your procedures and your agent’s past calls, a person approves them, and a solver searches every possible sequence of calls in a session for one that breaks a requirement you wrote down. If it finds one, you get the trace. It only checks requirements someone wrote, and AWS’s [getting started guide](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html) warns that it “can misread what you meant.” Still, seeing the sequence that breaks your rule before you deploy beats finding it in production.

## The check and the action are two different moments

Here’s what no rule about the order of calls can fix. Say the agent has two tools, look up a charge and issue a refund, and the policy says a refund needs a lookup earlier in the session showing a real charge that hasn’t been refunded. For one agent, that works.

Now run twenty agents against the same customer. Each one looks up the same $42 charge and sees that it hasn’t been refunded, because none of the refunds have landed yet. Each one passes the policy, because it really did the lookup, and then issues the refund. That’s $840 back on a $42 charge, and every check passed.

The same goes for a balance. If an agent can check a balance and then perform a transaction, any agent that gets past the check before another agent’s transaction lands can perform that transaction too.

Of course, this isn’t a new problem. It’s a time-of-check to time-of-use race, and anyone who has built on shared data has run into it. What’s different with agents is the scale and the speed. A person clicking a button can’t get twenty requests into that gap. A swarm of agents can, and it can keep trying until it does. It doesn’t even take a swarm: one agent making parallel tool calls can do it.

## Why the policy layer can’t close it

AWS is upfront about the pieces of this. Dogwood’s [history is scoped to a session](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal.html), and “starting a new session begins a new count.” Twenty agents are usually twenty sessions, and on a gateway the caller picks the session ID. Within one session, AWS’s [Dogwood post](https://aws.amazon.com/blogs/opensource/introducing-dogwood-runtime-verification-for-ai-agents/) warns that “agents can make parallel tool calls” and shows how to count requests instead of completed responses, so calls still in flight count toward a limit. That handles a burst from one agent against a total.

That doesn’t help here, because the thing being checked lives in the ledger, not in the session. The gateway knows what the lookup said, not what’s true by the time the refund runs. AWS says coordinating across agents, including “which agent holds a lock,” is where it ultimately wants Dogwood to go. It isn’t there today.

To close the gap from outside, you’d need a system that tracks every way that data can change, from other agents, other sessions, people and batch jobs, and lines them all up. That’s a massively complex system to track unknown paths to change. At that point you’ve basically rebuilt a database, just in the wrong place.

## Put the check inside the transaction

The fix is to make the operation that changes the data do the check, in the same transaction as the change. Stripe already works this way. Its [refund API](https://docs.stripe.com/api/refunds/create) “can refund only up to the remaining, unrefunded amount of the charge,” and raises an error on a charge that’s already been refunded. Send it twenty refunds for the same $42 charge and only $42 goes back, however the agents race.

If you build it yourself, putting the lookup and the refund in one tool isn’t enough by itself. A tool that reads the charge and then writes the refund in two steps has the same race inside it. The check and the write have to happen as one step. Here’s what that might look like as a single conditional update in SQL:

```sql
UPDATE charges
SET refunded = refunded + :amount
WHERE id = :charge_id
  AND customer_id = :customer_id
  AND refunded + :amount <= amount
RETURNING id;
```

If no row comes back, the refund is refused. When two of these hit the same row at once, [PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html) makes the second one wait for the first and re-checks the WHERE clause against the updated row, so only the refunds that fit get through. A row lock, a serializable transaction that retries, or a [DynamoDB conditional write](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) gets you the same thing. In a real system you’d record the refund this way and then hand it to your payment processor with an idempotency key, so a retry can’t send it twice.

What doesn’t work is a write that trusts an earlier read without checking it again at the moment of the change, no matter who makes the calls.

## Design the operations

So what does this mean for how we build tools for agents? Well, we don’t build that way for people. A support rep’s refund button doesn’t trust them to look up the charge first. The backend does it, in the same transaction as the refund. Agents need the same thing:

- **Reads stay granular.** Let the agent search and look things up freely. A wrong read is cheap.
- **Writes that matter are designed operations.** “Refund this charge” checks the charge, the customer and what’s left to refund inside the transaction, and refuses if any of it doesn’t hold.
- **Anything unforeseen goes to a person.** If no operation fits, the agent doesn’t improvise one out of primitives.

Designed doesn’t always mean one big tool. A read that returns a version number, paired with a write that only succeeds if the version hasn’t changed, is a designed operation too. What matters is that the system of record makes the final check at the moment of the change, and the agent’s sequencing doesn’t.

That doesn’t mean the policy layer isn’t useful. Totals and rates across calls, which tools an agent may use at all, and the order of steps in a workflow belong there, and Greenlight is a real help in getting those rules right. The transaction just covers the part that only the system of record can check.

## The question hasn’t changed

In July I said the answer to “how much should an agent do?” is “how much can we actually verify?” Greenlight and Dogwood answer most of where that verifying happens: outside the agent, against rules a person approved and a solver checked. The last piece happens where the data lives.

**Don’t let agents stitch your operations together. Design the operations, and put the check inside the transaction.** Letting the agents decide is a recipe for attack.
