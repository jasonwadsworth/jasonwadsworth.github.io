---
layout: post
title: Agents Can’t Stitch Together a Transaction
tags:
  - ai
  - agents
  - security
---

Back in July I wrote that you should [let an AI agent do exactly as much as you can verify](https://jason.wadsworth.dev/how-much-should-you-let-an-ai-agent-do/). The agent shouldn’t hold the keys. It proposes an action, something outside it decides, and the decision rests on facts the agent can’t fake.

At re:Invent in December, AWS put [Greenlight for Agents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) into preview, and its open source agent sandbox, [Strands Box](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/), [came to AgentCore Runtime](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/) the same week. After digging into both and sitting in on a session about Strands Box and Dogwood, I think AWS has made a lot of progress toward what I was describing in July.

There’s still a piece missing, though. In that post I used the example of an agent getting a $50 refund approved and then trying to refund $500. What if the agent issues two $50 refunds instead? Even if the policy correctly checks each request, the system has to make sure that approval can only be used once. That’s a transaction problem, and it matters quite a bit more when you start letting agents make the calls.

## What Greenlight gets right

[Greenlight](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) helps you write and verify policies. The policies are written in Dogwood, an open source language that extends Cedar. When you enable enforcement, the AgentCore gateway or Strands Box evaluates those policies outside the agent. Strands Box can also keep credentials out of the agent’s environment and attach them to permitted requests on the way out, which is exactly what I was looking for in July. In Strands Box, the same policy can govern operations from the shell, Python, network requests and MCP tools as they pass through the Box’s enforcement points.

The part that matters most for July’s argument is that Dogwood rules remember. A rule can look back at the session’s earlier calls and responses and require a match. AWS’s own [example](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal-authoring.html) only pays out a claim if an approve_claim response with the same claim ID came back within the last hour.

That checks the claim ID, assuming that a successful response really means the claim was approved. For a refund we also need to know how much was approved and which approval we’re using. Here’s what the policy might look like:

```
permit (
  principal,
  action == AgentCore::Action::"PaymentsAPI___issue_refund",
  resource == AgentCore::Gateway::"arn:aws:bedrock-agentcore:us-west-2:123456789012:gateway/payments-gw-a1b2c3d4e5"
)
when temporal {
  formerly within 1h AgentCore::Action::"PaymentsAPI___approve_refund"::response{
    eventResource: resource,
    output.approved: true,
    output.approvalId: context.input.approvalId,
    output.chargeId: context.input.chargeId,
    output.amountCents: context.input.amountCents
  }
};
```

The policy permits a refund only if, within the last hour, the approval tool returned an approval for the same ID, charge and amount the agent is now asking to use. Those values come from a trusted approval tool, not from something the agent made up. Assuming that tool actually verifies the approval and there’s no other policy permitting the refund, the agent can’t get $50 approved and then refund $500.

The approval tool needs to return a unique approval ID and an explicit indication of whether the request was approved. All the fields we check need to be in its declared output schema, and the gateway needs a separate policy that allows the agent to request approval. A successful tool call alone doesn’t necessarily mean the person said yes. Of course the approval itself needs to be tied to the right customer and authorized person.

What this policy doesn’t do is use up the approval. One approval could still cover two identical refunds. Dogwood could limit the number of requests for that approval in this session, but ultimately the system making the refund needs to make sure the approval can only be used once.

What I like most about Greenlight is how it helps you get those rules right. An LLM drafts rules from your procedures and your agent’s past calls, a person approves them, and a solver searches every possible sequence of calls in a session for one that breaks a requirement you wrote down. If it finds one, you get the trace. Those checks depend on the requirements and assumptions supplied, and AWS’s [getting started guide](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html) warns that it “can misread what you meant.” Still, seeing the sequence that breaks your rule before you deploy beats finding it in production.

## The check and the action are two different moments

Let’s look at another problem with the refund. Say the agent has two tools, look up a charge and issue a refund, and the policy says a refund needs a lookup earlier in the session showing a real charge that hasn’t been refunded. As long as nobody else is changing the charge and the agent works through its calls one at a time, that seems to work.

Now imagine twenty agents asking to refund the same $42 charge. If they all do the lookup before the first refund changes the record, every one of them passes the policy. If the refund tool trusts that earlier check, you could end up refunding $840 for a $42 charge.

Of course, this isn’t a new problem. It’s a time-of-check to time-of-use race, and anyone who has built on shared data has probably run into it. But agents make the problem worse because they can act so much faster than a person. Someone working through a UI is likely making requests seconds apart. An agent can issue several requests in the time it takes a person to make one. It can make calls in parallel and retry immediately. We could already write code to do that, but now we’re giving software the ability to put together sequences of calls we didn’t design in advance. It doesn’t take twenty agents or even a malicious one for this to go wrong.

## Why the policy layer can’t close it on its own

AWS is upfront about the pieces of this. Dogwood’s [history is scoped to a session](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal.html), and “starting a new session begins a new count.” Each agent might have its own session, and on a gateway the calling application supplies the session ID. Within one session, AWS’s [Dogwood post](https://aws.amazon.com/blogs/opensource/introducing-dogwood-runtime-verification-for-ai-agents/) warns that “agents can make parallel tool calls” and shows how to count requests instead of completed responses, so calls still in flight count toward a limit. That handles a burst from one agent against a total.

That doesn’t help here, because the thing being checked lives in the ledger, not in the session. The gateway knows what the lookup said, not what’s true by the time the refund runs. AWS says coordinating across agents, including “which agent holds a lock,” is where it ultimately wants Dogwood to go. It isn’t there today.

To close the gap from outside, you’d need a system that tracks every way that data can change, from other agents, other sessions, people and batch jobs, and lines them all up. You’d have to make sure every write went through that coordination mechanism. But the system that owns the data already has to deal with concurrent writes. Why try to solve the same problem in another place?

## Put the check inside the transaction

The fix is to make the operation that changes the data do the check, in the same transaction as the change. Stripe’s API is a good example of what the interface should guarantee. Its [refund API](https://docs.stripe.com/api/refunds/create) “can refund only up to the remaining, unrefunded amount of the charge,” and raises an error when the charge has been fully refunded. In other words, the caller doesn’t need to coordinate with every other caller to make sure the customer never gets back more than the original charge.

If you build it yourself, putting the lookup and the refund in one tool isn’t enough by itself. A tool that reads the charge and then writes the refund in two steps has the same race inside it. The check and the write have to happen as one step. Here’s what that might look like as a single conditional update in SQL:

```sql
UPDATE charges
SET refunded = refunded + :amount
WHERE id = :charge_id
  AND customer_id = :authorized_customer_id
  AND :amount > 0
  AND refunded + :amount <= amount
RETURNING id;
```

Here `refunded` includes money already reserved for a refund, even if the refund is still in progress, and `authorized_customer_id` comes from the backend’s authorization check, not from the agent. If no row comes back, the refund is refused. When two of these hit the same row at once, [PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html), at its default Read Committed isolation level, makes the second one wait for the first and re-checks the WHERE clause against the updated row. Only the refunds that fit get through. A row lock, a serializable transaction that retries, or a [DynamoDB conditional write](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) can give you the same guarantee.

This update covers the total amount that can be refunded. Remember, though, that we also had the problem of using an approval twice. As part of the same transaction you’d verify and consume the approval, reserve the refund amount (including amounts for refunds still being processed) and create a record of the refund to be sent to the payment processor. If any of those steps fails, none of them should commit. The processor call happens separately, using an [idempotency key](https://docs.stripe.com/api/idempotent_requests) tied to the refund record. That way you can safely retry the processor call with the same key. You also have a record to reconcile if the call fails or the result is unknown. If the processor no longer recognizes that key, reconcile the original request before retrying.

What doesn’t work is a write that trusts an earlier read without checking it again at the moment of the change, no matter who makes the calls.

## Design the operations

So what does this mean for how we build tools for agents? Think about how we build an application for a support rep. We don’t trust the rep to look up a charge first just because there’s a refund button on the screen. A well-designed backend checks the charge as part of issuing the refund. Why should we build the agent’s tools any differently?

- **Reads stay granular.** Let the agent search and look things up within the bounds of what it’s allowed to see. Don’t expose sensitive information just because a read doesn’t change anything.
- **Writes that matter are designed operations.** “Refund this charge” checks which customer can be refunded, whether approval is required and valid, and what’s left to refund. The checks that depend on data that can change happen in the transaction.
- **Anything unforeseen goes to a person.** If no operation fits, the agent doesn’t improvise one out of primitives.

Designed doesn’t always mean one big tool. A read that returns a version number, paired with a write that only succeeds if the version hasn’t changed, is a designed operation too. What matters is that the system of record makes the final check at the moment of the change, and the agent’s sequencing doesn’t.

That doesn’t mean the policy layer isn’t useful. Session-level totals and rates across calls, which tools an agent may use at all, and the order of steps in a workflow belong there, and Greenlight is a real help in getting those rules right. The transaction just covers the part that only the system of record can check.

## The question hasn’t changed

In July I said the answer to “how much should an agent do?” is “how much can we actually verify?” Greenlight and Dogwood help us do some of that verification outside the agent, against rules a person approved and a solver checked. But verifying that the agent followed the right steps isn’t the same as verifying the operation is still valid. That last check belongs in the system that owns the data.

**Let the agent decide what it wants to do. Don’t let it decide whether the operation is safe.**
