Operations plays a vital role in a production service. In this project, we have captured how we, at AWS, implement operational best practices, such as setting up alarms, dashboards, and CI/CD pipelines. When you deploy the project following the Quickstart guide, the operations component will be deployed automatically in your AWS account. We will leverage [Amazon Cloudwatch](https://aws.amazon.com/cloudwatch/) for alarms and dashboards and [AWS CodePipeline](https://aws.amazon.com/codepipeline/) for CI/CD pipelines. You can follow the steps laid out in this walkthrough to learn more.  

## Alarms
To view the alarms setup by the project deployment:
1. Login to your AWS account that you deployed the project to. If you have not deployed the project, check [Quick Start](./Quick-Start).
1. Go to CloudWatch console and click "Alarms".
1. Search for "<stack-name>-Ops" and you will see four alarms: Api4xxErrors, ApiLatencyP90, ApiAvailability and ApiLatencyP50. The alarms monitor for the most critical operational problems: error rate, availability and latency.
1. Click on one of the alarms and you will see the detail page for the alarm.

TODO: ADD SCREENSHOT FOR ALARMS

If the alarms go into "ALARM" state, messages will be sent to an [Amazon SNS](https://aws.amazon.com/sns/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc) topic, called "AlarmsTopic". To receive notifications from the topic, you can subscribe to the topic:
1. Go to Amazon SNS console, click "Topics" and choose the "AlarmsTopic".
1. On the detail page, click "Create subscription" and use the desired protocol and endpoint.
## Dashboard
1. Go to CloudWatch console and click "Dashboards".
1. Click on the name "Dashboard-xxx" and you will see the dashboard

The dashboard is composed of three parts: API Gateway metrics, API Lambda metrics and CloudWatch Insights queries.
### API Gateway metrics
API Gateway metrics provide a view of API usage and health. Metrics include 5XX error count and availability, request count, 4XX error count, and latency.
### API Lambda metrics
API Lambda metrics measure usage and health of the lambda function. Metrics include error count and success rate, invocations, and latency.
### CloudWatch Insights queries
CloudWatch Insights provides insights to API performance and how customers are impacted by performance issues. Queries include "Top 10 customers by Request Count", "Top 10 Customers Impacted by API 5xx", "Top 10 API 5xx Errors", "Top 10 API 4xx Errors" and "Top 10 API 4xx Errors". 

## CI (Continuous Integration)
## CD (Continuous Deployment)



