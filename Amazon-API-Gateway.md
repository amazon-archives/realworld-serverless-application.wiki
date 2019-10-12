This application uses [Amazon API Gateway](https://aws.amazon.com/api-gateway/) for the backend REST API. Each REST endpoint is configured to invoke an [AWS Lambda](https://aws.amazon.com/lambda/) function to process each request. This page includes patterns and best practices for working with Amazon API Gateway that are used in this application.

## Enable API Logging

Amazon API Gateway supports two types of API logging in CloudWatch: execution logging and access logging.

### Execution Logging

Execution logging provides detailed logs for each API request. It can be enabled to log either at the INFO or ERROR level. In test environments, it's good to log at the INFO level for easier debugging. For very high volume APIs, the log level can be set to ERROR in production to reduce cost. API Gateway also has a setting to enable data trace, which logs request and response data to the execution log. This can be helpful in test environments for debugging, but should NOT be enabled in production environments to protect customer data.

### Access Logging

Access logging provides a single, highly structured log per request to the API. When used together with [CloudWatch Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html), this becomes a powerful way to quickly understand how your API is being used.

For more information on setting up logging in Amazon API Gateway, see the [Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html).

**Examples in this project:**

1. Enabling logging first requires [creating an IAM role](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L132-L145) that allows API Gateway to push logs to CloudWatch and [associating it with API Gateway](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L146-L149).
1. [Enabling execution logging at the INFO level](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L44) with [data trace only enabled in non-prod stages](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L43).
1. Enabling access logging first requires [defining a log group for the access logs](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L150-L154), then [enabling it on the API and defining the format of the log](https://github.com/awslabs/realworld-serverless-application/blob/850ddf56764e59e1dd4ca2c40fd5bc8130061313/backend/sam/app/api.template.yaml#L48-L50).