Welcome to the realworld-serverless-application wiki!

This project is an adaptation of the [AWS Serverless Application Repository](https://aws.amazon.com/serverless/serverlessrepo/). Its primary objective is to serve as a case study of how to build a real world application using a combination of serverless technologies and approaches. The project captures key architectural components, code structure, deployment techniques, testing approaches, and operational practices of the AWS Serverless Application Repository - a production-grade AWS service, written in Java and built using serverless technologies.

## What is in it

1) A request-response backend component that uses AWS Lambda and API Gateway to support 5 APIs: CreateApplication, GetApplication, UpdateApplication, DeleteApplication, and ListApplications
2) A frontend website component hosted on S3 with authentication and authorization provided by [Amazon Cognito](https://aws.amazon.com/cognito/).
3) An operations (DevOps) component providing alarms and dashboards provided by [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/).
4) An analytics component that provides ad hoc service data queries provided by [Amazon Athena](https://aws.amazon.com/athena/).

## How to use it

You can use it in the following ways:
1. As a study: All the source code, tests, and infrastructure templates are available to review, fork and modify for custom use.
1. Deploy it all at once: This will deploy the whole project in your AWS account. See the [Quick Start](https://github.com/awslabs/realworld-serverless-application/wiki/Quick-Start) for a step by step guide.
1. Setup a more production-like deployment environment where each individual component is configured with its own independent Continuous Integration (CI) and Continuous Deployment (CD) pipeline. See the [CI/CD setup instructions](https://github.com/awslabs/realworld-serverless-application/wiki/CI-CD#cicd-setup) for a step by step guide.
