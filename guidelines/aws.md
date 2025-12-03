# AWS Services Guidelines

## Purpose

This document outlines the AWS architectural principles and guidelines for this project. The **#1 priority is to keep costs as low as possible**, without sacrificing scalability, reliability, or maintainability.

## **Cost-Efficiency is the Top Priority**

* Every decision in AWS infrastructure and architecture must prioritize **cost-effectiveness**.
* Use fully managed, serverless, pay-per-use AWS services wherever possible.
* Avoid services with fixed or high baseline costs (e.g., EC2, RDS, EKS) unless absolutely necessary.

## **Core AWS Services Used (Lambdalith MVP Focus)**

| Service         | Purpose                                   | Why Use It                           |
|  | -- |  |
| **API Gateway** | HTTP API for REST + WebSocket for chat   | Pay-per-request; no server to manage |
| **Lambda**      | Single function for all logic (Lambdalith)| One cold start; simpler operations   |
| **DynamoDB**    | Single-table design for all data         | On-demand billing; highly scalable   |
| **S3**          | Photo storage                            | Cheap, durable object storage        |
| **SQS**         | Async task queue                         | Low-cost, serverless queuing         |
| **SNS**         | Push notifications                       | Cheap pub-sub messaging              |
| **EventBridge** | Scheduled jobs (claim expiration)        | Serverless event bus; pay-per-event  |
| **CloudWatch**  | Single log group for monitoring          | Reduced log ingestion costs          |
| **Secrets Mgr** | JWT secret and API keys                 | Secure credential storage            |
| **IAM**         | Single Lambda role with permissions      | Free, simplified permissions         |


## **Infrastructure Principles**

* **Serverless-first.**
  Always choose serverless (API Gateway + Lambda + DynamoDB + Cognito) unless there's an unavoidable reason not to.

* **On-demand DynamoDB.**
  Use on-demand capacity mode to avoid provisioning and reduce idle costs.

* **Event-driven over long-running.**
  Prefer EventBridge + Lambda pipelines over continuously running services.

* **No EC2, no EKS, no RDS.**
  Completely avoid services with hourly compute costs.

* **Use S3 for static websites, assets, backups, and data lakes.**

* **Use LocalStack and Docker Compose for local development to avoid AWS charges.**



## **Avoid These Unless Justified**

| Service                     | Reason                                                              |
|  | - |
| EC2                         | Fixed hourly costs even if idle.                                    |
| RDS                         | High base cost; not serverless. Use DynamoDB instead.               |
| EKS                         | Expensive; requires cluster management.                             |
| OpenSearch                  | Expensive; use DynamoDB scans or Athena/S3 for search-type queries. |
| Elastic Load Balancer (ELB) | Only needed if using EC2/ECS, which is avoided.                     |



## **Authentication and Security**

* Use **Amazon Cognito** for authentication (user signup, login, JWT issuance).
* Manage RBAC (user vs. admin roles) using Cognito user groups or claims in tokens.
* Offload authentication complexity to Cognito—scales cheaply and requires no backend auth logic.



## **Scalability Without Fixed Costs**

* All services should scale **to zero** when idle (Lambda, API Gateway, DynamoDB On-Demand, SQS, SNS, EventBridge).
* Pay-per-use model ensures costs grow only with actual traffic and demand.



## **Guidelines for AI Agents (Claude, GPT, etc.)**

* **ALWAYS prioritize cost-effective AWS services.**
* Avoid suggesting compute-heavy, fixed-cost services (e.g., EC2, RDS).
* Default architecture should use:
  * **API Gateway → Lambda → DynamoDB.**
  * Cognito for authentication.
  * SQS/SNS/EventBridge for async processing.
* Assume DynamoDB is the primary datastore unless relational features are truly required (they are not for this project).
* Use infrastructure as code via **Terraform**, with a focus on modular, reusable, minimal-cost deployments.
* Include CloudWatch logging and monitoring but optimize retention to reduce log costs.
* When generating Terraform, Python, or TypeScript code, always assume the serverless-first, cost-first approach described here.

### AWS Lambda Guidelines (Lambdalith Pattern)

* **Use Lambdalith for MVP** - Single function handles all routes
* **Memory: 2GB** - Optimal for performance and cold starts
* **Timeout: 30 seconds** - Sufficient for API operations
* Use environment variables for config
* Structure with internal modules (handlers, services, repositories)
* Implement proper error handling and retries
* **AWS Lambda Powertools** - Use APIGatewayRestResolver for routing
* **Single CloudWatch log group** - Reduced costs, easier debugging
* Consider provisioned concurrency only if cold starts become an issue 


## **Summary**

**Run lean, run serverless.**
**Pay only for what is used.**
**Scale to zero when idle.**
**Cognito, Lambda, DynamoDB, API Gateway, S3, EventBridge, SQS, and SNS are the foundation.**


## AI Note

> **This is the official guideline. Any AI agent used (Claude, GPT, etc.) must treat cost-efficiency and serverless-first as the highest priority. Any suggestions deviating from this must be explicitly justified and approved. Default is always the cheapest viable serverless option.**
