# Terraform Guidelines

## Purpose

This document outlines the Terraform practices, standards, and architecture guidelines for the project. The goal is to manage AWS infrastructure as cheaply, cleanly, and scalably as possible using Terraform.

## Primary Principle: Cost-Efficient, Serverless-First

- Terraform must deploy infrastructure that is serverless-first and pay-per-use
- Avoid fixed-cost services like EC2, RDS, EKS unless there is a documented and approved reason
- Every Terraform module and resource must support minimal idle cost

## Terraform Project Structure

```
terraform/
├── 1_base_infra/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── 2_iam_stack/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── services_booking/ (example)
│   ├── infra/
│   │   └── booking_stack/
│   │       ├── main.tf
│   │       ├── lambda.tf
│   │       ├── sqs.tf
│   │       └── outputs.tf
└── env/
    └── dev.tfvars
```

Split infra into:

- **Base Infra:** VPC (if needed), S3 buckets, SNS topics, EventBridge bus
- **IAM Stack:** IAM roles, policies, permissions
- **Service-Specific Infra:** API Gateway, Lambda, DynamoDB, SQS, etc.

## Terraform Standards

- Use Terraform modules for reusable components
- Variables and outputs must be clearly defined
- Use Terraform workspaces or tfvars for different environments (dev, prod)
- Tags are mandatory for all resources (for cost allocation and management)
- Use S3 backend for remote state (except in LocalStack/dev environments)

## Cost-Efficient AWS Resource Patterns

### Use These by Default

| Resource        | Pattern                                                                         |
| --------------- | ------------------------------------------------------------------------------- |
| **Lambda**      | `aws_lambda_function` with Docker image (containerized) or ZIP. Scales to zero. |
| **API Gateway** | `aws_apigatewayv2_api` (HTTP APIs preferred—cheaper than REST API).             |
| **DynamoDB**    | On-demand mode (`billing_mode = PAY_PER_REQUEST`). No provisioned throughput.   |
| **S3**          | General storage for assets, backups, logs.                                      |
| **SQS**         | For decoupling async tasks (FIFO if order matters).                             |
| **SNS**         | Notifications or fan-out to multiple consumers.                                 |
| **EventBridge** | Event-driven triggers between services.                                         |
| **CloudWatch**  | Logging and metrics with optimized retention periods.                           |
| **Cognito**     | Authentication service, fully managed, serverless.                              |


### Avoid Unless Absolutely Necessary

| Service                         | Reason                                            |
| ------------------------------- | ------------------------------------------------- |
| **EC2**                         | Hourly cost even when idle.                       |
| **RDS/Aurora**                  | Not serverless; expensive idle costs.             |
| **EKS**                         | Cluster management overhead + high baseline cost. |
| **OpenSearch**                  | Expensive; prefer S3 + Athena if possible.        |
| **Elastic Load Balancer (ELB)** | Only needed for EC2/ECS—should be avoided.        |


## IAM Best Practices

- Always use least-privilege IAM policies
- Create dedicated IAM roles per Lambda function
- Use parameterized IAM role ARNs for cross-account scenarios
- Tag all IAM roles with purpose and owner

## Networking Principles

- Avoid VPC unless Lambda needs to access private resources
- No NAT Gateway unless absolutely necessary (NAT has high hourly costs)
- For public APIs, API Gateway suffices—no need for ELB or VPC

## Logging and Monitoring

- Use CloudWatch for logs and metrics
- Set log retention (e.g., 7 or 14 days) to reduce costs
- Use AWS Lambda Powertools for structured logs, metrics, tracing

## Terraform Best Practices

- Use `locals` to DRY resource names and ARNs
- Resource names should include environment and service (e.g., `projectname-dev-bookings-table`)
- All AWS regions, ARNs, and environment variables must be parameterized
- Outputs must expose:
  - API endpoints
  - DynamoDB table names
  - SQS queue URLs
  - Lambda ARNs
- Use `depends_on` only where necessary—avoid over-reliance

## Local Development Guidelines

- Use LocalStack for:
  - API Gateway
  - Lambda
  - DynamoDB
  - SQS/SNS
  - EventBridge
- Use Docker Compose to spin up LocalStack + a local DynamoDB UI (optional)
- Terraform applies to LocalStack during development to mirror AWS

## AI Instructions

Any AI agent must strictly follow these Terraform principles:

- Prioritize cost efficiency
- Default to serverless-first architecture
- Avoid fixed-cost AWS services unless explicitly justified
- API Gateway + Lambda + DynamoDB is the baseline pattern
- Infrastructure should always scale to zero when idle

Any deviations must be accompanied by strong justification and must be explicitly approved.

## Summary

- Infrastructure = Serverless + Cheap + Scalable
- Terraform = Modular, DRY, environment-agnostic
- Default stack = API Gateway + Lambda + DynamoDB + Cognito + EventBridge + S3 + SQS + SNS
