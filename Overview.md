This repository is an adaptation of the AWS Serverless Application Repository. It is built using serverless technologies and is meant to serve as a case study of how to build a production grade application using a combination of serverless technologies and approaches. It includes common architecture patterns such as request-response, and operational best practices such as alarms, CICD pipelines and testing.

It can be deployed all at once using the steps described in Quick Start (insert link), or individual modules can be deployed as separate applications using the steps described in their respective sections.

## Deploying together
Deploying it all at once will deploy request-response backend and a front-end static website. The website will provide a default  AWS Cognito based authentication mechanism. It will provide a user interface to authenticated users to perform CRUD operations on the backend. It will setup CloudWatch alarms and a dashboard to monitor the deployed service