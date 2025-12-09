
# devops-ecs-demo-nginx-manual

Manual deployment of an Nginx application on Amazon ECS (Fargate).  
This project demonstrates step-by-step containerization, ECR image push, ECS task/service creation, networking setup, and ALB integration — all performed manually using AWS Console and AWS CLI for learning core ECS concepts.

## Project Overview

This repository provides a beginner-friendly, end-to-end guide to deploy a simple Nginx Docker container on AWS ECS using Fargate without automation tools like Terraform, CloudFormation, or CI/CD.

You will learn:
- Containerizing an application  
- Pushing Docker images to Amazon ECR  
- ECS Task Definitions  
- ECS Services on Fargate  
- ALB routing  
- IAM roles and Security Groups  
- Debugging ECS deployments  

## Architecture Diagram

Local Machine → Docker Build → ECR Repository  
ECR → ECS Cluster (Fargate) → Task Definition → Service → ALB → Internet

## Repository Structure

devops-ecs-demo-nginx-manual/  
├── docker/  
│   └── Dockerfile  
├── app/  
│   └── index.html  
├── docs/  
│   └── ecs-manual-steps.md  
└── README.md  

## 1. Build Docker Image

```
docker build -t nginx-demo .
```

## 2. Create ECR Repository

In AWS Console → ECR → Create Repository → Name: nginx-demo

## 3. Authenticate Docker to ECR

```
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
```

## 4. Push Image

```
docker tag nginx-demo:latest <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/nginx-demo:latest
docker push <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/nginx-demo:latest
```

## 5. Create ECS Cluster (Fargate)

ECS Console → Create Cluster → Networking Only → nginx-demo-cluster

## 6. Create Task Definition

- Launch type: FARGATE  
- Container: nginx-demo  
- Port 80  

## 7. Create ECS Service

- Desired tasks: 1  
- Subnets: Public  
- SG: Allow port 80  

## 8. Create ALB (Optional)

Create ALB → HTTP:80 → Target group (IP) → Attach ECS service.

## Access App

```
http://<ALB-DNS-Name>
```

## Cleanup

Delete service, cluster, ECR images, ALB, target group, log groups.

