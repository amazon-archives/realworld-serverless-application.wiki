It is very common for applications to handle user requests, process data, and respond back with success or error. These users have to get authenticated, and require ways to communicate with APIs (usually via a web interface). 

For example, the create-application operation of the service is exposed as a [Amazon API Gateway](https://aws.amazon.com/api-gateway/) API. Customers interact with the service using the AWS SDK and the AWS console, where auth(n) and auth(z) is managed via AWS IAM. Requests made to the service get routed to AWS Lambda where the business logic is executed, and state is managed via Amazon DynamoDB. The open source project captures the request/response architecture of the production service almost identically, except that we show how to use [Amazon Cognito](https://aws.amazon.com/cognito/) for authentication and authorization. The following diagram captures the architecture for the back-end component released with this open source project.

The back-end component implements the following operations:
* CreateApplication: creates an application
* UpdateApplication: updates the application metadata
* GetApplication: gets the details of an application
* ListApplications: lists applications that you have created
* DeleteApplication: deletes an application

We used the Open API’s (Swagger) specification to define our [APIs](https://github.com/awslabs/realworld-serverless-application/blob/master/backend/swagger/api.yaml), and used the [Swagger code-gen](https://github.com/swagger-api/swagger-codegen) tool to generate server side models (for input/output), and [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services) annotations for the APIs listed above. 

A quick word about JAX-RS (and Jersey)

> _JAX-RS (Java API for RESTful Web Services) is a Java programming language API spec that provides support in creating web services according to the Representational State Transfer architectural pattern. *Jersey*, the reference implementation of JAX-RS, implements support for the annotations defined in JSR 311, making it easy for developers to build RESTful web services by using the Java programming language._

Let’s walk through a few sections of code that help show how requests get routed and then processed by the appropriate Java methods of the application. It will be helpful to see how we used existing Java frameworks to help developers stay focused on writing just the business logic of the application. 

The code snippet below shows JAX-RS annotations defined for the create-application API in the ApplicationsApi Java Interface generated from the [API spec](https://github.com/awslabs/realworld-serverless-application/blob/master/backend/swagger/api.yaml).

