---
layout: post
title: Lambda Retries and Dead Letter Queues
last_modified_at: 2026-09-25
update_summary: Reviewed against current AWS documentation; clarified delivery failures, stream destinations, and batch retries.
tags:
  - aws
  - serverless
  - Lambda
  - events
  - error handling
  - dlq
  - retry
---

As you may know, I'm a big fan of serverless in AWS. The primary compute component of serverless in AWS is [AWS Lambda](https://aws.amazon.com/lambda/), so as you might imagine, I use it a lot. When using Lambda, I try to follow best practices for retries and dead-letter-queues (DLQs) or error destinations, but there are so many ways to do it I often find myself needing to look them up. So, I thought it might be useful to have a simple guide. Here it is.

To make this easier to use quickly I'm including a quick reference table for each integration or integration type. The table will look something like this:

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Up to 2* | ✅ Service dependent | ✅ Yes | ✅ Yes |

I'll do my best to include more information when necessary. An asterisk marks a default retry policy explained below the table. In these tables, **DLQ at integration** includes failure storage and destinations on an event source mapping or the source service. **At function** refers to Lambda's asynchronous invocation settings; those settings don't apply to synchronous calls or event source mappings.

## Asynchronous or Synchronous

There are two ways to invoke a Lambda function. The type of invocation is key to how you handle errors and retries. Understanding the difference between asynchronous and synchronous invocations will help you narrow down the options pretty quickly.

### Asynchronous Invocations

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Up to 2* | ✅ Service dependent | ✅ Yes | ✅ Yes |



For [asynchronous invocations](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html), Lambda queues the event internally and retries **function errors** twice by default, waiting one minute before the first retry and two minutes before the second. You can configure zero, one, or two retries. Throttling and system errors follow a separate backoff policy, with retries for up to six hours by default; the two-retry limit does not apply to those failures. Events can be delivered more than once, so make your handler safe to run again for the same event.

You can configure a function DLQ or an [on-failure destination](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html) to retain events that exhaust retries or expire. A DLQ receives the original event with error attributes; a destination receives an invocation record with request and response details. DLQs support SQS and SNS. On-failure destinations also support Lambda, EventBridge, and S3.

There are two different failure points here: **delivery to Lambda** and **processing by your function**. Some sources have their own retries and DLQs for delivery failures, including [EventBridge rule targets](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html) and [SNS subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-dead-letter-queues.html). Once Lambda accepts an event, function errors are handled by Lambda's asynchronous retry and failure settings, not by the source's delivery DLQ.

The following are examples of integrations that asynchronously invoke your Lambda function. This is not an exhaustive list of every Lambda integration.

* [EventBridge event bus rules (formerly CloudWatch Events)](https://docs.aws.amazon.com/lambda/latest/dg/services-cloudwatchevents.html)
* [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/services-cloudwatchlogs.html)
* [CloudFormation](https://docs.aws.amazon.com/lambda/latest/dg/services-cloudformation.html)
* [CodePipeline](https://docs.aws.amazon.com/lambda/latest/dg/services-codepipeline.html)
* [Cognito (custom sender triggers)](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-working-with-lambda-triggers.html)
* [EC2](https://docs.aws.amazon.com/lambda/latest/dg/services-ec2.html)
* [IoT](https://docs.aws.amazon.com/lambda/latest/dg/services-iot.html)
* [S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
* [SNS](https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html)
* [Step Functions (with `InvocationType: Event`)](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html)

AWS IoT Events appeared in the original version of this list, but [the service shut down on May 20, 2026](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html).

### Synchronous Invocations

For [synchronous invocations](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html) you won't get a DLQ or error destination at the function itself. For these integrations it's up to the caller to handle retries and errors, so you may get retries and DLQs in some cases, but not others.

> When you invoke a function synchronously, Lambda runs the function and waits for a response. When the function completes, Lambda returns the response from the function's code with additional data, such as the version of the function that was invoked.

> If Lambda isn't able to run the function, the error is displayed in the output.

Here is a list of each integration and how its retries and DLQs work.

#### CLI & SDK

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Some | ❌ No | ❌ No | ❌ No |

[CLI & SDK](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html) invocations can call your function either synchronously or asynchronously. The table describes synchronous calls: SDK retry settings can retry some request failures, but function errors returned in a successful Invoke API response require caller handling. Calls using `InvocationType: Event` follow the asynchronous behavior above after Lambda accepts the event.

#### API Gateway

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ❌ None | ❌ No | ❌ No | ❌ No |

[API Gateway](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway-errors.html) normally invokes your function synchronously. It does not retry Lambda invocations, and the integration does not support a DLQ. REST API non-proxy integrations can also be [configured for asynchronous invocation](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-integration-async.html); those calls follow Lambda's asynchronous retry settings after acceptance.

#### Cognito (except custom sender triggers)

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Some retryable failures | ❌ No | ❌ No | ❌ No |

[Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-working-with-lambda-triggers.html) invokes your function synchronously except for custom sender triggers.

The function must respond within five seconds. Cognito may retry eligible calls that do not respond in time, but this is not a blanket guarantee of two retries. Cognito does not retry Invoke errors with HTTP status codes 500–599.

#### DynamoDB Streams

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Until expiry* | ✅ On mapping | ❌ No | ❌ No |

[DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) invoke your function synchronously in batches. If the function returns an error or times out the entire batch will be retried until the message expires by default. The integration is an [event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html), which includes several configuration options to control retries and failure destinations. The failure destination belongs to the event source mapping, not the function's asynchronous invocation settings.

* BisectBatchOnFunctionError allows you to isolate a single record that is causing a problem. Every error will result in splitting the batch in order to isolate the error. These retries do not count toward the MaximumRetryAttempts.
* `DestinationConfig` supports an on-failure destination such as SQS, SNS, or S3. SQS and SNS receive metadata about the failed batch; S3 also retains the invocation payload, which is useful for replay after stream records expire.
* `MaximumRetryAttempts` controls the number of retries after a function error before the record is discarded (or sent to a failure destination if configured). The default value is -1, which retries until the record expires.
* `MaximumRecordAgeInSeconds` can bound how long Lambda keeps retrying a record. Source retention still applies.
* `ReportBatchItemFailures` lets your handler report a failed sequence number so retries resume at the earliest failed record, rather than automatically retrying the whole batch. Enable it on the mapping and return the required response from your code.

DynamoDB Streams retains records for 24 hours. See the current [DynamoDB failure handling and destination guidance](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html).

#### Elastic Load Balancing - Application Load Balancer

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ❌ No | ❌ No | ❌ No | ❌ No |

[Application Load Balancer](https://docs.aws.amazon.com/lambda/latest/dg/services-alb.html) invokes your function synchronously. There are no retries when making calls to your function, and the integration does not support a DLQ.

<a id="kinesis-firehose"></a>

#### Amazon Data Firehose (formerly Kinesis Firehose)

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ User controlled | ✅ S3 failure output | ❌ No | ❌ No |

[Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/data-transformation.html) calls your function synchronously. You can configure the retry count; the default is three retries for invocation failures such as network timeouts or invocation limits. There is no Lambda DLQ, but Firehose writes unsuccessfully processed records to S3 under `processing-failed`. See [Firehose transformation failure handling](https://docs.aws.amazon.com/firehose/latest/dev/data-transformation-failure-handling.html).

#### Kinesis Streams

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Until expiry* | ✅ On mapping | ❌ No | ❌ No |

[Kinesis Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html) invoke your function synchronously in batches. If the function returns an error or times out the entire batch will be retried until the message expires by default. The integration is an [event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html), which includes several configuration options to control retries and failure destinations.

* BisectBatchOnFunctionError allows you to isolate a single record that is causing a problem. Every error will result in splitting the batch in order to isolate the error. These retries do not count toward the MaximumRetryAttempts.
* `DestinationConfig` supports an on-failure destination such as SQS, SNS, or S3. SQS and SNS receive metadata about the failed batch; S3 also retains the invocation payload, which is useful for replay after stream records expire.
* `MaximumRetryAttempts` controls the number of retries after a function error before the record is discarded (or sent to a failure destination if configured). The default value is -1, which retries until the record expires.
* `MaximumRecordAgeInSeconds` can bound how long Lambda keeps retrying a record. Source retention still applies.
* `ReportBatchItemFailures` lets your handler report a failed sequence number so retries resume at the earliest failed record, rather than automatically retrying the whole batch. Enable it on the mapping and return the required response from your code.

Kinesis retention is configured on the stream. See the [mapping parameters](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-parameters.html) and [failure destination guidance](https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html).

#### Lex

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ❌ None | ❌ No | ❌ No | ❌ No |

[Lex V2](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) invokes your function synchronously. There are no retries when making calls to your function, and the integration does not support a DLQ.

#### Amazon MQ

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Until success or expiry | ✅ Broker dependent | ❌ No | ❌ No |

[Amazon MQ](https://docs.aws.amazon.com/lambda/latest/dg/with-mq.html) invokes your function synchronously through an event source mapping. If a batch fails, Lambda retries the whole batch until it succeeds or the messages expire. The mapping does not expose the stream-style retry limits or on-failure destinations. Broker dead-letter behavior is configured separately; do not assume a broker DLQ replaces Lambda's batch retry handling.

#### S3 Batch

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Yes | ❌ No | ❌ No | ❌ No |

[S3 Batch](https://docs.aws.amazon.com/lambda/latest/dg/services-s3-batch.html) invokes your function synchronously. There is no option for a DLQ. If the Lambda function returns a `TemporaryFailure` response code, Amazon S3 retries the operation.

#### SQS

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Configured in SQS | ✅ On source queue | ❌ No | ❌ No |

[SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) invokes your function synchronously through an event source mapping. Configure a redrive policy on the **source queue**, with a DLQ and `maxReceiveCount`. Failed messages become visible again after the visibility timeout and can be received again; the redrive policy moves repeatedly received messages to the DLQ. Without a DLQ, messages remain subject to the queue's retention period rather than being discarded at a configured retry count.

By default, a failed batch makes even successfully processed messages available again. Enable `ReportBatchItemFailures` on the mapping and return failed message IDs from your handler to retry only those messages. For FIFO queues, stop after the first failure and report failed and unprocessed messages to preserve ordering. See [SQS error handling and partial batch responses](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html).

Lambda backs off when function errors or throttling occur. Throttled invocations are retried within the visibility timeout; subsequent receives and the queue's redrive policy govern further attempts. These are separate from Lambda's asynchronous two-retry setting.

#### Step Functions (synchronous invoke)

|Retries|DLQ at integration|DLQ at function|Error destination at function|
|-------|------------------|---------------|-----------------------------|
| ✅ Controlled in retry configuration | ✅ Explicit failure-handling state | ❌ No | ❌ No |

[Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html) can invoke a Lambda synchronously. When doing so you can use the [retry](https://states-language.net/spec.html#retrying-after-error) setting to control the retries. Any error logic can be handled in the state machine using the [catch](https://states-language.net/spec.html#fallback-states) setting and sending the message to an SQS queue or SNS topic within the state machine itself.
