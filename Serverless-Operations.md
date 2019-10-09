The walkthrough for ops module provides a thorough view of operational resources for the project. The ops module consists of Amazon CloudWatch alarms and dashboards.
## Alarms
1. Login to your AWS account that you deployed the project to. If you have not deployed the project, check [Quickstart](https://github.com/awslabs/aws-serverless-app-repo-reference-implementation/wiki/Quick-Start) guide.
1. Go to CloudWatch console and click "Alarms".
1. Search for "ops" and you will see four alarms: Api4xxErrors, ApiLatencyP90, ApiAvailability and ApiLatencyP50.
1. Click on one of the alarms and you will see the detail page for the alarm.

If the alarms go into "ALARM" state, messages will be sent to "AlarmsTopic" SNS topic. To receive notification from the topic, you can create subscription to the topic:
1. Go to Amazon SNS console, click "Topics" and choose the "AlarmsTopic".
1. On the detail page, click "Create subscription" and use the desired protocol and endpoint.
