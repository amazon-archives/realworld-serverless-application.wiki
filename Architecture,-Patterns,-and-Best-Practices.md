The following pages go into detail about the architecture, patterns, and best practices used in this serverless application.

## Application Architecture

In order to understand the patterns and best practices used in the application, it's helpful to understand the high level application architecture. The following diagram illustrates the key components of the application:

TODO: diagram

1. Static Website - User interface for managing applications. Makes calls to the backend REST API for reads/writes.
1. Backend - REST API for processing application requests.
1. DevOps - Maintains monitoring and alarming resources for the application.
1. Analytics - Asynchronously collects application data for use in business reporting and ad hoc queries.

Now that we understand the high-level system, the following pages go into detail about how this system is implemented as a serverless application on AWS.