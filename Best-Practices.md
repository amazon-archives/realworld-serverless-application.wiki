## Template Hierarchy

## SSM Parameters
We use CloudFormation to create resources for the service. It is best practise to not hard code a resource physical name but let CloudFormation creates the resource physical name with random String in it. This avoids name conflicts and allows you to deploy multiple stacks from the same template. 

However, due to the random String in the resource physical name, it is no longer deterministic where you can follow a naming convention and hard code it in your code or other places that use it. When you need to access the resource, you can:
1. Pass the name using CloudFormation's `!Ref` or `!GetAtt` intrinsic functions if the resources are in the same stack or
1. Output and export the resource name from a stack to be used in other stacks.

Those options have several downsides:
1. In order to access the resources in Lambda function, we usually use Lambda environment variable to pass the resource names into Lambda function. The Lambda environment variable has a hard [limit](https://docs.aws.amazon.com/lambda/latest/dg/limits.html) of 4KB which is very easy to hit if you are running a complex service on Lambda that need to access a lot of resources.
1. CloudFormation Parameters and Outputs have limits as well. We usually use nested stacks to get pass the CloudFormation limits such as resource count limit. But in order to allow the resources in nested stacks to reference resources from other nested stack or parent stack, we usually simply pass the resource physical name around using Parameters. Again, the 60 Parameter limit is very easy to hit if you are running a complex service.

The best practice we have learn around manging the resource names is using [AWS SSM parameter store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html). You can store data in SSM parameter store with hierarchy names.

Here is an example for storing the SSM parameter for a DynamoDB table name in CloudFormation:

```
  MyTableName:
    Type: "AWS::SSM::Parameter"
    Properties:
      Name: !Sub "/applications/myStack/resources/ddb/MyTable/TableName"
      Type: "String"
      Value: !Ref MyTable
      Description: "MyTable Table name"
```
In your Lambda function code, you can call SSM API to get the table name. We also released a Java library [aws-ssm-java-caching-client](https://github.com/awslabs/aws-ssm-java-caching-client) to cache SSM parameters. This can reduce latency and cost when using SSM.

SSM parameter store solves the issue for Lambda environment variable limit. Also its hierarchy of organizing parameters provides a centralized way to get and view all the parameters under a specific prefix.

You can also store any service related parameters such as configuration values in SSM. This allows you to separate the deployment of your service and the management of your configuration value.

See more examples on how we use SSM parameters in this repository:
1. [Set SSM parameter in CloudFormation template](../master/aws-serverless-app-repo-reference-backend/sam/app/database.template.yaml#L35-L70)
1. [Initialize SSM caching client](../master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/container/factory/SsmConfigProviderFactory.java#L23-L29)
1. [Retrieve SSM parameter](../tree/master/aws-serverless-app-repo-reference-backend/src/main/java/com/amazonaws/serverless/apprepo/container/config/SsmConfigProvider.java#L18)
## Continuous Deployment
