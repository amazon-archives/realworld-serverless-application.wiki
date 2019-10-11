**Note:** If you are new to [AWS CloudFormation](https://aws.amazon.com/cloudformation/), you may want to read [this introduction page](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) from the AWS CloudFormation User Guide before continuing with this section.

Each key component of the application (static-website, backend, ops, analytics) is organized into a separate top-level CloudFormation stack.

Although the Quick Start provides a single template that deploys all of the components together, in a real production setting, each component stack should be managed and deployed via separate deployment pipelines. This keeps the component stacks loosely coupled from one another, allowing different deployment strategies to be used for each. For example, you should configure the backend pipeline to deploy changes slowly and gradually to production stages in order to minimize blast radius of any potential bad changes. However, you would likely want to configure the ops pipeline to deploy faster so alarm or dashboard updates can be applied quickly.

## Nested Stacks

More complex component stacks use [nested stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html) to organize the resources within that component. For example, the backend stack has a nested stack for API resources and another one for database resources. Similarly, the ops stack has a nested stack for alarms and another one for dashboards.

In addition to general organization of resources, nested stacks are also useful for

1. helping you to avoid hitting the CloudFormation [stack resource limit](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html). This is very important since CloudFormation does not support refactoring resources between stacks, so fixing this after hitting the limit can be painful.
1. tagging a group of related resources with the same AWS tags. When you tag a nested stack, the same tags are applied to all resources within the nested stack that support tagging.