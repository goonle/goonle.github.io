---
title: "AWS Cloud Practitioner-2"
date: 2027-01-01T00:00:00+13:00
categories:
  - blog
tags:
  - aws
  - aws-practitioner
---

This post covers CAF, EC2, Lambda, and containers.

**Summary:** CAF guides the move from on-premises to the cloud, and EC2, Lambda, and containers are three different ways to run code on AWS.
{: .notice--info}

## Main topic

### Point 1: CAF
CAF is the Cloud Adoption Framework. It has six perspectives for moving a system from on-premises to the cloud.
They are:
- Business    : Does this investment in the cloud actually help the business outcome?
- People      : Cloud training and management.
- Governance  : Risk, budget, and project arrangement for cloud services.
- Platform    : Cloud environment and architecture.
- Security    : Data and system security.
- Operations  : Management, monitoring, and incident response.

Keywords:
- New skill training, trying small quick changes                : People
- VPC setup, DB to RDS, CI/CD (mostly by developers)            : Platform
- IAM permissions, threat detection, incident response          : Security
- CloudWatch monitoring, incident response, backup and recovery : Operations
- ROI, business outcome                                         : Business
- Budget risk, compliance                                       : Governance

#### Migration strategy
There are four strategies for the Platform part.
- Rehost      : Simple. Just move files from on-premises to the cloud.
- Replatform  : Change the original parts to AWS services, such as a relational DBMS to RDS.
- Refactor    : Monolith to microservices.
- Repurchase  : Use SaaS.

### Point 2: EC2
EC2 stands for Elastic Compute Cloud. It's like a VM instance. Users can choose these four:
- AMI (Amazon Machine Image)
- Instance Type : CPU and memory size
- Security Group: Virtual firewall
- Storage       : Disk for the server

Instance types are:
- General Purpose
- Compute Optimized : High-performance processors, batch processing
- Memory Optimized  : Large datasets in memory
- Storage Optimized : High sequential read, cache, local storage

### Point 3: Lambda
Lambda is an event-driven, serverless service, so you don't have to run a server while you're not using it.
It costs money only while it runs, so the code can't run for more than 15 minutes.

This is an example flow for making a thumbnail for a post.
1. Write a post with an image.
2. The backend saves the post to the DB, completes the upload, and saves the image to S3.
3. An S3 event triggers Lambda.
4. Lambda runs code that makes a thumbnail image and saves it to another S3 bucket.
5. While it is being saved, show the original image or a loading spinner.

### Point 4: Container
A container is the same as a Docker container. A VM runs its own OS, but a container uses the host OS's kernel.
AWS container terms are:
- ECR (Elastic Container Registry) : Managed Docker container registry
- ECS (Elastic Container Service)  : Container management, the AWS way
- EKS (Elastic Kubernetes Service) : Container management, the Kubernetes way
- Fargate                          : Where the containers run

Keywords:
- Kubernetes                             : EKS
- Store container images                 : ECR
- Run containers without managing servers: Fargate
