Operations plays a vital role in a production service. In this project, we have captured how we, at AWS, implement operational best practices, such as setting up alarms, dashboards, and CI/CD pipelines. When you deploy the project following the Quickstart guide, the operations component will be deployed automatically in your AWS account. We will leverage [Amazon Cloudwatch](https://aws.amazon.com/cloudwatch/) for alarms and dashboards, [AWS CodeBuild](https://aws.amazon.com/codebuild) for CI and [AWS CodePipeline](https://aws.amazon.com/codepipeline/) for CD. You can follow the steps laid out in this walkthrough to learn more.  

- [Alarms](#alarms)
- [Dashboard](#dashboard)
- [CI (Continuous Integration)](#ci-continuous-integration)
- [CD (Continuous Deployment)](#cd-continuous-deployment)

## Alarms
To view the alarms setup by the project deployment:
1. Login to your AWS account that you deployed the project to. If you have not deployed the project, check [Quick Start](./Quick-Start).
1. Go to CloudWatch console and click "Alarms".
1. Search for "realworld-serverless-application-ops-Alarm" and you will see four alarms: Api4xxErrors, ApiAvailability, ApiLatencyP90 and ApiLatencyP50. The alarms monitor for the most critical operational problems: error rate, availability and latency.
1. Click on one of the alarms and you will see the detail page for each alarm.
    1. Api4xxErrors: it alarms when 4xx error rate is above 0.3 for 5 mins. 4xx is treated as expected during normal application running while a large percentage of 4xx can also denote a bad version deployment.
    1. ApiAvailability: it alarms when 5xx error rate is above 0.1 for 5 mins. 5xx is not expected and indicates server error.
    1. ApiLatencyP90: it alarms when latency P90 is above 2000 for 5 mins. It indicates a latency spike and notifies you when customers are experience outstanding high latency.
    1. ApiLatencyP50: it alarms when latency P50 is above 200 for 5 mins. It monitors the average latency for the most slowest 50 percent of requests and indicates the general experience of customers.

Here is an example of alarms:

![Dashboard](../raw/master/ops/images/alarms.png)

If the alarms go into "ALARM" state, messages will be sent to an [Amazon SNS](https://aws.amazon.com/sns/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc) topic, called "AlarmsTopic" and prefixed with "realworld-serverless-application-ops-Alarm". To receive notifications from the topic, you can subscribe to the topic:
1. Go to Amazon SNS console, click "Topics" and choose the topic "realworld-serverless-application-ops-Alarm-xxx-AlarmsTopic".
1. On the detail page, click "Create subscription" and use the desired protocol and endpoint. For example, if you want to receive email notification, you can choose "Email" under "Protocol" and put your email address under "Endpoint".

Here is an example email notification:

![Dashboard](../raw/master/ops/images/alarm-email.png)

## Dashboard
1. Go to CloudWatch console and click "Dashboards".
1. Click on the name "Dashboard-xxx" and you will see the dashboard

The dashboard is composed of three parts: API Gateway metrics, API Lambda metrics and CloudWatch Insights queries.

Here is an example dashboard:

![Dashboard](../raw/master/ops/images/dashboard.png)

### API Gateway metrics
API Gateway metrics provide a view of API usage and health. Metrics include 5XX error count and availability, request count, 4XX error count, and latency.
### API Lambda metrics
API Lambda metrics measure usage and health of the lambda function. Metrics include error count and success rate, invocations, and latency.
### CloudWatch Insights queries
CloudWatch Insights provides insights to API performance and how customers are impacted by performance issues. Queries include "Top 10 customers by Request Count", "Top 10 Customers Impacted by API 5xx", "Top 10 API 5xx Errors", "Top 10 API 4xx Errors" and "Top 10 API Latency Requests". 

"Top 10 customers by Request Count" and "Top 10 Customers Impacted by API 5xx" respectively show customers who are most actively using the service and who are most impacted by service issues. 

"Top 10 API 5xx Errors", "Top 10 API 4xx Errors" provides the error messages or error types.

"Top 10 API Latency Requests" allows you to understand which types of requests are experiencing highest latencies.

## CI (Continuous Integration)
Serverless application [aws-sam-codebuild-ci](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:646794253159:applications~aws-sam-codebuild-ci) is used to setup CI for this GitHub repository using AWS CodeBuild. You can follow the steps in the [README](https://github.com/awslabs/aws-sam-codebuild-ci) of aws-sam-codebuild-ci to setup CI for your GitHub repository or your fork of realworld-serverless-application repository.

aws-sam-codebuild-ci application creates an AWS CodeBuild project. The project runs the build commands specified in [buildspec.yaml](../blob/master/buildspec.yaml) that compile and run unit tests for the project when a PR is created or when a commit is pushed to master branch. 

Branch rule is set on master branch that a PR can't be merged until the AWS CodeBuild project passes. This ensures the quality of the code submitted in the PR.

You can also see the AWS CodeBuild Badge on the [README](../blob/master/README.md) file that shows the build status of master branch. This helps us ensure the quality of the code that is committed to master branch.

## CD (Continuous Deployment)
Serverless application [aws-sam-codepipeline-cd](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:646794253159:applications~aws-sam-codepipeline-cd) is used to setup CD for this GitHub repository using AWS CodePipeline. See the [README](https://github.com/awslabs/aws-sam-codepipeline-cd) of aws-sam-codepipeline-cd for details on how to use it.

In this repository, aws-sam-codepipeline-cd is used as a nested application in a template template.yaml under `sam/cicd` folder for each component. Each component has its own CD pipeline for deployment that is created by the cicd template. Changes in a component only deploy in the component's pipeline and other components won't need a deployment. This can reduce the impact of a production deployment and also make it easier to deploy changes into multiple components independently.

When a change is pushed to the master branch, the CD pipeline for the component will automatically builds the code based on buildspec.yaml([example](../blob/master/backend/buildspec.yaml)) in the component, run integration tests for the component based on buildspec-integ-tests.yaml([example](../blob/master/backend/buildspec-integ-tests.yaml)) in the component if applicable and deploy the component.

CICD template for each component:
* [Backend](../blob/master/backend/sam/cicd/template.yaml)
* [Website](../blob/master/static-website/sam/cicd/template.yaml)
* [Ops](../blob/master/ops/sam/cicd/template.yaml)
* [Analytics](../blob/master/analytics/sam/cicd/template.yaml)

Here are the steps to deploy the CICD template for a component into your account and setup CD for your fork of realworld-serverless-application:
1. Create a fork of realworld-serverless-application by clicking the Fork button on top-right of the repository page.
1. Create GitHub OAuth token by following the instructions [here](https://github.com/awslabs/aws-sam-codepipeline-cd/blob/master/README.md#creating-a-github-oauth-token)
1. Run the following AWS CLI command to save your GitHub OAuth token in [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)

```
aws secretsmanager create-secret --name GitHubOAuthToken --secret-string <your github oauth token>
```

4. Run the following AWS CLI command to deploy the CICD template into your account and setup CD for your fork of realworld-serverless-application. <component> can be backend, ops, static-website or analytics
```
aws cloudformation deploy --template-file <component>/sam/cicd/template.yaml --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --stack-name <your-stack-name> --parameter-overrides GitHubOwner=<your github name>
```
Once the CD pipeline is created, whenever you push changes to your fork of realworld-serverless-application, the CD pipeline will automatically build and deploy your changes.




