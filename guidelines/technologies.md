# Technologies

This document outlines the technologies used in this project. 

## Programming Languages

- **Python**: The primary language for backend development, including AWS Lambda functions and data processing tasks.
- **TypeScript**: Used for frontend development, particularly with React and react-native for building user interface.
- **Terraform**: Used for infrastructure as code (IaC) to manage AWS resources.
- **Localstack**: A tool for running AWS Lambda functions locally, useful for testing and development.
- **Docker**: Used for containerization of applications and services.
- **Docker Compose**: Used for defining and running multi-container Docker applications, especially for local development.
- **Bash**: Used for scripting and automation tasks in the development environment.
- **Makefile**: Used for defining and running tasks in a consistent manner across different environments.

## Tools and Utilities

- **uv**: A package manager for Python projects, used to manage dependencies and run scripts

## Frameworks and Libraries

- **AWSPowertools**: A collection of utilities for AWS Lambda functions to handle API Gateway events, logging, metrics, and more.
- **React**: use for building the frontend user interface (web app).
- **React Native**: Used for building the mobile app (cross-platform).

## AWS Services

Use low cost AWS Services such as API gateway, Lambda, S3, and DynamoDB to build scalable and cost-effective applications.

- **API Gateway**: Used for creating RESTful APIs to interact with backend services.
- **AWS Lambda**: Used for serverless compute, running backend logic without managing servers.
- **S3**: Used for object storage, such as storing static assets, user uploads, and backups.
- **DynamoDB**: Used for NoSQL database storage, providing fast and scalable data access.
- **SQS**: Used for message queuing, enabling decoupling of services and asynchronous processing.
- **SNS**: Used for pub/sub messaging, allowing services to communicate via notifications.
- **EventBridge**: Used for event-driven architectures, allowing services to react to events in real-time.
- **CloudWatch**: Used for monitoring and logging AWS resources and applications.
- **IAM**: Used for managing access and permissions to AWS resources.