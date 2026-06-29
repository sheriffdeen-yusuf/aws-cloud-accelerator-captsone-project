# OluPay Cloud Infrastructure Capstone

## Overview

This repository contains the AWS Cloud Infrastructure Capstone project for **OluPay**, a Nigerian fintech company that has grown from **400,000** to over **2 million users**. The objective was to design and implement a secure, scalable, highly available, and cost-effective AWS architecture capable of supporting salary-day traffic spikes while maintaining a steady-state infrastructure cost below **$200 per month**.

---

# Section 0 – Declaration

This project is my original work and was completed as part of the Cloud Infrastructure Capstone assessment. All AWS resources, configurations, and documentation were created for educational purposes.

---

# Section 1 – Foundation & Identity

## Services Used

- AWS Organizations
- Organizational Unit (OU)
- Service Control Policies (SCP)
- IAM Users
- IAM Groups
- IAM Roles
- Multi-Factor Authentication (MFA)

## Objectives

- Implement least privilege access
- Secure administrative accounts
- Restrict AWS regions using SCP
- Organize accounts using AWS Organizations

---

# Section 2 – Compute & Scaling

## Services Used

- Amazon VPC
- EC2
- Bastion Host
- Application Load Balancer
- Launch Template
- Auto Scaling Group

## VPC Design

| Subnet                  | CIDR         |
| ----------------------- | ------------ |
| Public Subnet A         | 10.0.1.0/24  |
| Public Subnet B         | 10.0.2.0/24  |
| Private App Subnet      | 10.0.10.0/24 |
| Private Database Subnet | 10.0.20.0/24 |

## EC2 Choice

- Instance Type: **t3.micro**
- Cost-effective
- Auto Scaling handles traffic spikes
- Suitable for steady-state workload

---

# Section 3 – Storage

## Amazon S3

Implemented:

- Versioning
- Lifecycle Policies
- Secure Bucket Configuration
- Financial Report Storage
- Pre-signed URLs

Benefits:

- Durable storage
- Low cost
- Secure object access
- Automated storage optimization

---

# Section 4 – Databases

## Amazon Aurora MySQL

**Purpose**

Payment transaction database

**Reason**

- High throughput
- Low latency
- Automatic failover
- Highly available

---

## Amazon RDS MySQL

**Purpose**

KYC database

**Reason**

- Lower operating cost
- Relational storage
- Multi-AZ support
- Suitable for moderate workloads

---

## Amazon DynamoDB

Merchant catalogue database.

### Access Patterns

1. Retrieve product using Product ID.
2. List products within a category.
3. Retrieve products belonging to a seller.

Example attributes:

- ProductCategory
- ProductID
- ProductName
- Price
- SellerID

---

# Section 5 – Serverless & Events

## Services Used

- AWS Lambda
- Amazon SQS
- Amazon SNS
- API Gateway

## Workflow

1. Client submits payment request.
2. Lambda validates and processes payment.
3. Message is sent to SQS.
4. Notification Lambda reads from SQS.
5. SNS sends notification to the customer.

### Why SQS?

SQS decouples payment processing from notification delivery, ensuring payment transactions are never delayed because of notification failures.

---

# Section 6 – Observability

## Monitoring

- Amazon CloudWatch
- CloudWatch Alarms
- CloudWatch Logs
- AWS CloudTrail

Metrics monitored include:

- CPU Utilization
- Auto Scaling events
- Lambda logs
- API activity
- Root account usage

SNS is configured to send alerts when alarm thresholds are exceeded.

---

# Section 7 – Architecture & Documentation

## AWS Services Used

- Amazon VPC
- EC2
- Auto Scaling Group
- Application Load Balancer
- Amazon S3
- Amazon Aurora
- Amazon RDS
- Amazon DynamoDB
- Amazon ElastiCache Redis
- AWS Lambda
- Amazon SQS
- Amazon SNS
- API Gateway
- Amazon CloudWatch
- AWS CloudTrail
- IAM

---

## High-Level Architecture

```text
Users
   │
   ▼
Application Load Balancer
   │
   ▼
Auto Scaling Group
   │
   ▼
EC2 Web Servers
   │
   ├── Aurora MySQL (Payments)
   ├── RDS MySQL (KYC)
   ├── DynamoDB (Merchant Catalogue)
   ├── ElastiCache Redis (OTP Cache)
   └── Amazon S3 (Financial Reports)

Payment Success
      │
      ▼
    Lambda
      │
      ▼
     Amazon SQS
      │
      ▼
 Notification Lambda
      │
      ▼
     Amazon SNS
      │
      ▼
 Customer Notification
```

---

# Cost Optimization

The architecture stays within the target budget by:

- Using t3.micro EC2 instances
- Scaling automatically only when required
- Applying S3 lifecycle policies
- Using Amazon RDS for lower-demand workloads
- Reserving Aurora for mission-critical payment processing
- Leveraging serverless services for event-driven workloads

---

# Author

**Sheriffdeen Yusuf**
[LinkedIn](https://www.linkedin.com/in/yusuf-sheriffdeen-203199185)

Cloud Infrastructure Capstone Project
2026
