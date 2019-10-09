**Note:** If you are new to [AWS CloudFormation](https://aws.amazon.com/cloudformation/), you may want to read [this introduction page](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) from the AWS CloudFormation User Guide before continuing with this section.

Each key component of the application is organized into a separate CloudFormation stack.

TODO: diagram showing the components as stacks

Although the Quick Start provides a single template that deploys all of the components together, in a real production setting, each component stack should be managed and deployed via separate AWS CodePipeline pipelines. This keeps the component stacks loosely coupled from one another, allowing different deployment strategies to be used for each. For example, you should configure the backend pipeline to deploy changes slowly and gradually to production stages in order to minimize blast radius of any potential bad changes. However, you would likely want to configure the ops pipeline to deploy faster so alarm or dashboard updates can be applied quickly.

## Nested Stacks

Each component stack uses [nested stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html) to organize the resources within that component. In addition to general organization of resources, nested stacks are also useful for

1. helping you to avoid hitting the CloudFormation [stack resource limit](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html). This is very important since CloudFormation does not support refactoring resources between stacks, so fixing this after hitting the limit can be painful.
1. tagging a group of related resources with the same AWS tags. When you tag a nested stack, the same tags are applied to all resources within the nested stack that support tagging.

The following diagram illustrates how component stacks organize their resources into nested stacks:

TODO: diagram showing nested stacks of component stacks