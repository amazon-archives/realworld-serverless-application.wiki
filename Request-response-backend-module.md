- [Architecture](#architecture)
- [Build from Source](#build-from-source)
- [Swagger Codegen](#swagger-codegen)
- [Serverless Container](#serverless-container)
- [List API Pagination](#list-api-pagination)
- [Integration Tests](#integration-tests)
  * [Cucumber](#cucumber)
  * [API Gateway generated SDK](#api-gateway-generated-sdk)
  * [Running Integration Tests](#running-integration-tests)

aws-serverless-app-repo-reference-backend is a backend service built using AWS API Gateway and Lambda. It has the following 5 APIs:
* CreateApplication: create an application 
* UpdateApplication: update the application metadata
* GetApplication: get the details of an application
* ListApplications: list applications that you have created
* DeleteApplication: delete an application

## Architecture
![](../raw/master/aws-serverless-app-repo-reference-backend/images/architecture.png)

1. The client talks to Amazon Cognito to get access token.
1. Amazon Cognito returns access token to the client.
1. The client uses the access token to invoke API Gateway API.
1. API Gateway validates the access token with Amazon Cognito.
1. If the access token is valid, API Gateway invokes the API Lambda to process the request. If not, API Gateway returns Unauthorized back to the client.
1. API Lambda makes CRUD request to DynamoDB based on the API request.

## Build from Source
To build and use the service manually from your machine, you will need to install and configure [Maven](https://maven.apache.org/index.html) and [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
 - Maven references: [download](https://maven.apache.org/download.cgi) and [install](https://maven.apache.org/install.html)
 - AWS CLI references: [install](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)

After downloading the source code from GitHub, run the following maven command to build the source code of aws-serverless-app-repo-reference-backend:
```bash
cd aws-serverless-app-repo-reference-backend
mvn clean compile
```
## Swagger Codegen
APIs for the backend service are defined using Open API’s Swagger specification. See API definitions [here](../blob/master/aws-serverless-app-repo-reference-backend/swagger/api.yaml). [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) is used to generate the server side models and interfaces for the backend service. The generated code is not included in this repository. You can run the following command to generate the server side models and interfaces on your machine:

```bash
cd aws-serverless-app-repo-reference-backend
mvn clean generate-sources
```

The code will be generated under `aws-serverless-app-repo-reference-backend/target/generated-sources/swagger` folder. See how the module is configured to use Swagger Codegen [here](../master/aws-serverless-app-repo-reference-backend/pom.xml#L239-L267). `ApplicationsService` [class](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/api/impl/ApplicationsService.java) implements the generated interface `ApplicationsApi` to include the business logic for the APIs.

## Serverless Container

[aws-serverless-java-container](https://github.com/awslabs/aws-serverless-java-container) is used to translate API Gateway proxy events into the request format accepted by Jersey and HTTP responses from Jersey into the object structure API Gateway expects as a return value from Lambda.

See how aws-serverless-java-container is used in the backend service [here](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/container/ApiLambdaHandler.java).

## List API Pagination
List APIs can return a lot of results. It is a good idea to have pagination on List APIs to:
1. Make sure the response won't exceed the length limit of the framework that is handling it.
1. Precisely control how many results to return in one API call.

With List API pagination, one API call only returns one page of results along with a next token. The next token can be used in the next API call to list the results of the next page.

When it comes to the next token implementation, there are several things to consider:
1. Security. The token should be encrypted to avoid any internal implementation details leaked to users. This prevents malicious users from generating a valid token to hack the service. We use AWS KMS to encrypt and decrypt a token in this project. See [implementation](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/api/impl/pagination/EncryptedTokenSerializer.java). 
1. Expiration. The token should expire after a finite time. This prevents malicious users from using the valid token to attack the service. A TTL for token expiration is included when generating the token in this project. See [implementation](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/api/impl/pagination/TimeBasedTokenSerializer.java).

In backend service, data is stored in DynamoDB. ListApplications API uses DynamoDB's query API on hash key. DynamoDB has native pagination support. It returns a startKey from query API that can be used to query on the next page of DynamoDB records. The startKey is deserialized into a JSON string and a TTL is added to it. It is then encrypted to become the next token used in ListApplications API. See [implementation](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/api/impl/pagination/PaginationTokenSerializer.java).


## Integration Tests
### Cucumber
[Cucumber](https://cucumber.io) is used in integration tests for the backend service. It allows us to translate user requirements into the test scenarios in plain english that all stakeholders can understand, review and agree upon before implementation. Here is an example for a test scenario in Cucumber:

```
  Scenario: User creates an application
    When a user creates an application
    Then a new application should be created
```

See [Here](../master/aws-serverless-app-repo-reference-backend/src/test/java/com/amazonaws/serverless/apprepo/cucumber/features/) for all the test scenarios for the backend service. 
### API Gateway generated SDK
The integration tests use the API Gateway generated Java SDK to call the backend service. The generated SDK is included in the source code [here](../master/aws-serverless-app-repo-reference-backend/src/test/java/com/amazonaws/serverless/apprepo/api/client). You can also use [`generate-sdk.sh`](../master/aws-serverless-app-repo-reference-backend/bin/generate-sdk.sh) script to generate the client if you have deployed the backend service into your AWS account:
```bash
cd aws-serverless-app-repo-reference-backend
bin/generate-sdk.sh -i <API GW Rest API ID>
```

### Running Integration Tests
You will need an Amazon S3 bucket to run the integration tests. If you don't have one, you can run the following AWS CLI command to create one:
```bash
aws s3 mb s3://<your S3 bucket name>
```
The S3 bucket will store the packaged artifacts, and AWS CloudFormation will use them for deployment.

Then run the following commands to run the integration tests:
```bash
cd aws-serverless-app-repo-reference-backend
mvn clean verify -DpackageBucket=<your S3 bucket name>
```

The command will run the following three integration tests phases:
1. `pre-integration-test`: it deploys the service into your AWS account as a test CloudFormation stack. It also deploys a stack to bring up the resources that are needed for the integration tests.
1. `integration-test`: it runs the integration tests against the created API Gateway endpoint from the test CloudFormation stack. 
1. `post-integration-test`: it deletes the CloudFormation stacks created in `pre-integration-test` phase.

