This application uses [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) for managing operations (DevOps). This page includes patterns and best practices for working with CloudWatch that are used in this application.

## Setup operations infrastructure in a separate stack

Operations infrastructure like alarms and dashboards are setup in a separate stack from the primary backend service infrastructure. This keeps deployment of operations infrastructure decoupled from deployment of the actual backend service. This is useful because generally you will want to deploy changes to alarms and dashboards quickly compared to deployment of the actual production service. It also helps you avoid hitting CloudFormation stack resource limits since a complex service can have many alarms.

In this application, the ops stack is broken up into 2 nested stacks: one for alarms and one for dashboards. However, note in a more complex service, you may choose to organize alarms into multiple nested stacks, e.g., alarms for synchronous API request processing vs alarms for async stream processing.

**Examples in this project:**

1. Operations infrastructure is created as part of a [separate ops stack](https://github.com/awslabs/realworld-serverless-application/blob/6b98360059490878f5ec43083dc27b09e096952e/ops/sam/app/template.yaml), which [contains nested stacks for alarms and dashboards](https://github.com/awslabs/realworld-serverless-application/blob/6b98360059490878f5ec43083dc27b09e096952e/ops/sam/app/template.yaml#L27-L38).

## Alarming on API metrics vs Lambda metrics

For Lambda functions that handle synchronous API requests, it's better to add alarming on error and latency metrics produced by Amazon API Gateway rather than metrics produced by AWS Lambda. Amazon API Gateway metrics are more granular, providing per-operation metrics as well as splitting error metrics into 4xx (client errors) and 5xx (service errors), which is useful for differentiating when a service bug caused an issue vs a normal client error such as an input validation error. The latency metrics provided by Amazon API Gateway are also closer to what the client is actually experiencing since it includes the overhead of Amazon API Gateway processing the request in addition to Lambda.

For asynchronous Lambda functions, e.g., those triggered by an S3 bucket write or an SQS queue, assuming you're following the best practice of [configuring a DLQ on all async processing Lambda functions](https://github.com/awslabs/realworld-serverless-application/wiki/AWS-Lambda#configure-async-lambda-functions-with-a-dead-letter-queue-dlq), you should alarm on DLQ message counts (SQS `ApproximateNumberOfMessagesVisible` metric) rather than Lambda function errors. This is because the Lambda service will automatically retry failed async Lambda requests. If you configure your alarm on Lambda function errors, it could give you false alarms when functions encounter transient errors but then succeed on retry.

**Examples in this project:**

1. [Configuring API alarms against Amazon API Gateway metrics](https://github.com/awslabs/realworld-serverless-application/blob/6b98360059490878f5ec43083dc27b09e096952e/ops/sam/app/alarm.template.yaml#L26-L97) rather than Lambda metrics.