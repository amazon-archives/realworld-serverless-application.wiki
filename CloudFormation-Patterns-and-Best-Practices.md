## Use pseudo parameters for increased portability

Pseudo parameters are parameters that are predefined by AWS CloudFormation. You do not declare them in your template. Use them the same way as you would a parameter, as the argument for the `Ref` function. Pseudo parameters are useful for making your template portable so you can use it to deploy stacks in different accounts, regions, and even AWS partitions, e.g., AWS GovCloud regions. Pseudo parameters like `AWS::AccountId`, `AWS::Region`, and `AWS::Partition` should be used in place of hardcoded values whenever possible. To learn more about CloudFormation pseudo parameters, see the [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html).

**Examples in this project:**

1. [Setting the access log destination log group ARN](https://github.com/awslabs/aws-serverless-app-repo-reference-implementation/blob/0d97eaf56b2320ce961c1e033733fc06a32b3858/aws-serverless-app-repo-reference-backend/sam/app/api.template.yaml#L49)
1. [Mapping an API Gateway resource method to a Lambda function](https://github.com/awslabs/aws-serverless-app-repo-reference-implementation/blob/0d97eaf56b2320ce961c1e033733fc06a32b3858/aws-serverless-app-repo-reference-backend/swagger/api.yaml#L78)

## Let CloudFormation generate resource names

In CloudFormation, you can define explicit names for resources, such as the name of an Amazon DynamoDB table. However, if you choose not to fill in an explicit name for a resource, CloudFormation will generate a unique resource name for you. In general, it is better to let CloudFormation name resources for you. This ensures the template is portable and can be used to deploy multiple stacks in the same account/region without encountering a name conflict error.

CloudFormation's automatic naming algorithm also takes into account naming constraints for specific resource types. For example, S3 bucket names have many constraints such as compliance with DNS naming conventions and not allowing uppercase letters.

To learn more about CloudFormation resource names, see the [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-name.html).

## Referencing Stack Resources

When using CloudFormation to provision AWS resources for your application, you will need to reference the names and attributes of resources created by CloudFormation in your CloudFormation templates as well as within your Lambda function code, e.g., specifying the name of a DynamoDB table to read/write.

CloudFormation provides a number of tools for referencing resource attributes within templates and Lambda functions, but it can be unclear which tools to use in which situations. Here are the best practices we've learned when building a complex serverless application:

### Share resource attributes via SSM Parameter Store

In general, application resource attributes that need to be referenced elsewhere in the application should be saved in [AWS SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html). There are several advantages to using SSM Parameter Store:

1. Its default tier is free and allows up to 10,000 parameters to be stored.
1. It supports parameter hierarchies, making it easy to organize parameters and also bulk fetch all parameters for an application.
1. It supports parameter value history for easy auditing.
1. CloudFormation supports creating SSM parameters and using dynamic references to retrieve parameter values and embed them into your template.

SSM parameters allow you to share application resource attributes across stack templates and within your Lambda function code. Due to SSM Parameter Store's API throughput limits, it is important to use a caching client library. For example, [aws-ssm-java-caching-client](https://github.com/awslabs/aws-ssm-java-caching-client) is an SSM Parameter Store caching client library for Java and [ssm-cache-python](https://github.com/alexcasalboni/ssm-cache-python) is an SSM Parameter Store caching client library for Python.

**Examples in this project:**

1. [Saving the Applications DynamoDB table name to SSM](https://github.com/awslabs/realworld-serverless-application/blob/6d0e3850b3da966ff0c953e18701847efbebe4d1/backend/sam/app/database.template.yaml#L51-L57) and [referencing it in a different stack template](https://github.com/awslabs/realworld-serverless-application/blob/6d0e3850b3da966ff0c953e18701847efbebe4d1/backend/sam/app/api.template.yaml#L90) as well as [retrieving it within Lambda function code](https://github.com/awslabs/realworld-serverless-application/blob/6d0e3850b3da966ff0c953e18701847efbebe4d1/backend/src/main/java/com/amazonaws/serverless/apprepo/container/config/SsmConfigProvider.java#L23-L25).
1. [Saving the Applications DynamoDB table stream ARN to SSM](https://github.com/awslabs/realworld-serverless-application/blob/6d0e3850b3da966ff0c953e18701847efbebe4d1/backend/sam/app/database.template.yaml#L65-L71) and [referencing it in the analytics stack template](https://github.com/awslabs/realworld-serverless-application/blob/6d0e3850b3da966ff0c953e18701847efbebe4d1/analytics/sam/app/template.yaml#L19) to attach a DDB stream fanout app to it.