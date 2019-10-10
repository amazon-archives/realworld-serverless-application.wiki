## Let CloudFormation generate resource names

In CloudFormation, you can define explicit names for resources, such as the name of an Amazon DynamoDB table. However, if you choose not to fill in an explicit name for a resource, CloudFormation will generate a unique resource name for you. In general, it is best practice to let CloudFormation name resources for you. This ensures the template is portable and can be used to deploy multiple stacks in the same account/region without encountering a name conflict error.

CloudFormation's automatic naming algorithm also takes into account naming constraints for specific resource types. For example, S3 bucket names have many constraints such as compliance with DNS naming conventions and not allowing uppercase letters.

To learn more about CloudFormation resource names, see the [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-name.html).

## Use pseudo parameters for increased portability

Pseudo parameters are parameters that are predefined by AWS CloudFormation. You do not declare them in your template. Use them the same way as you would a parameter, as the argument for the `Ref` function. Pseudo parameters are useful for making your template portable so you can use it to deploy stacks in different accounts, regions, and even AWS partitions, e.g., AWS GovCloud regions. Pseudo parameters like `AWS::AccountId`, `AWS::Region`, and `AWS::Partition` should be used in place of hardcoded values whenever possible. To learn more about CloudFormation pseudo parameters, see the [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html).

**Examples in this project:**

1. [Setting the access log destination log group ARN](https://github.com/awslabs/aws-serverless-app-repo-reference-implementation/blob/0d97eaf56b2320ce961c1e033733fc06a32b3858/aws-serverless-app-repo-reference-backend/sam/app/api.template.yaml#L49)
1. [Mapping an API Gateway resource method to a Lambda function](https://github.com/awslabs/aws-serverless-app-repo-reference-implementation/blob/0d97eaf56b2320ce961c1e033733fc06a32b3858/aws-serverless-app-repo-reference-backend/swagger/api.yaml#L78)

## Cross-stack References

TODO