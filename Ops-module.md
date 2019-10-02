aws-serverless-app-repo-reference-implementation-ops module defines the operational resources for the project using SAM templates. It creates Amazon CloudWatch alarms and dashboards for the project. Learn more about CloudWatch alarms and dashboard in their [user guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html).

## Alarms
CloudWatch alarms are used to detect anomalies in a running service. When a metric breaches its threshold(s), CloudWatch alarms go into 'Alarm' state and can send a notification (via Amazon SNS) to relevant stakeholders. 

## Dashboard
The CloudWatch dashboard in aws-serverless-app-repo-reference-ops module includes CloudWatch metrics and insights query results. The CloudWatch metrics can be used to monitor the health of the service. The CloudWatch insights query results can help quickly identify the top users or errors of the service.

Here is an example dashboard that shows the metrics when you deploy the module into your AWS account:

![Dashboard](../raw/master/aws-serverless-app-repo-reference-ops/images/dashboard.png)
