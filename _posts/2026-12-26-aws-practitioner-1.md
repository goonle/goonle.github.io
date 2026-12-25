---
title: "AWS Cloud Practitioner-1"
date: 2026-12-26T00:00:00+13:00
categories:
  - blog
tags:
  - aws
  - aws-practitioner
---

These are my concept notes for the AWS Certified Cloud Practitioner exam, written during the Christmas holiday.

**Summary:** This is a note about AWS Cloud Practitioner. This post covers the six pillars of the Well-Architected Framework, Regions, and the benefits of cloud services.
{: .notice--info}

## Background
In my work experience, I didn't have a chance to use cloud services such as AWS, Azure, and GCP.
I had only deployed my personal projects. To get a wider understanding of cloud services, especially AWS, I decided to start learning the concepts through the AWS Cloud Practitioner certificate.

## Main topic
First, I note the six pillars of the Well-Architected Framework.
Second, I note what a Region is.
Lastly, I talk about the good reasons for using cloud services.

### Point 1: The six pillars of the Well-Architected Framework
There are six points for analyzing an architecture.

#### Operational Excellence
It's about how to make the architecture work well.
To make it better, we need to:
- make frequent, small, and reversible changes.
- manage infrastructure as code to avoid human error when running servers.
- learn from operational failures.

Related terms:
- CloudFormation: automation.
- CloudWatch: monitoring.
- CloudTrail: tracking users who use keys from KMS.

#### Security
The best ways to make a secure architecture are:
- give least privilege to IAM users.
- add security at all layers.
- traceability.
- secure data at rest and in transit. "At rest" means the data is stored encrypted, and "in transit" means the data is sent encrypted. Typically, KMS is used for "at rest" and Transport Layer Security (TLS) is used for "in transit".

Related terms:
- KMS: Key Management Service, which stores keys for encrypted data.
- TLS: Transport Layer Security, which secures data while it is sent.
- CloudTrail: traces the key history.
- ACM: AWS Certificate Manager. This service generates certificates for TLS.

#### Reliability
Reliability means:
- automatically recover from failure.
- scale horizontally so that a server failure has less effect on the entire service.
- stop guessing capacity by using auto scaling. Even if the traffic becomes bigger than the capacity, it automatically increases the number of server instances.
- test recovery procedures.

Related terms:
- Multi-AZ: multiple Availability Zones. When a physical failure occurs in one AZ, the service avoids the impact by using another AZ.
- Auto Scaling: if the traffic is a steady baseline, use Reserved. Otherwise, use On-Demand.
- ELB: Elastic Load Balancing.

#### Performance Efficiency
To get better performance efficiency:
- use a "compute optimized instance" when the server needs a lot of computing power.
- use a "memory optimized instance" when the server needs a lot of memory.
- use "Lambda" when the server is a serverless architecture.
- experiment more often by using different services.

Related terms:
- Go global in minutes: you can deploy your services in many Regions in a short time.

#### Cost Optimization
- Pay only for what you use.
- Right sizing.
- Analyze the cost.
- Choose a pricing option by scale, such as Reserved, Savings Plans, or Spot.

Related terms:
- Cost Explorer
- Reserved Instance: a commitment to a server.
- Savings Plans
- Spot: the cheapest instance, but it can be taken away at any time.

#### Sustainability
This is the newest pillar. It is about sustainability for the earth.
- Maximize utilization: reduce idle servers.
- Use more efficient hardware, such as Graviton chips.

Related terms:
- Environmental impact
- Carbon footprint

### Point 2: Why do we choose a Region?
A Region is a place such as the US, Singapore, Sydney, etc. If you use a physically close Region, the latency becomes lower. So when you choose a Region, you need to consider these four things:
- Compliance: if the service has data sovereignty requirements, it must use only a specific Region.
- Proximity: physical distance.
- Feature availability.
- Pricing.

Related terms:
- AZ: Availability Zone. A Region has several AZs, and an AZ is a group of data centers.
- Edge Location: a place for caching.

### Point 3: Why do we need to use cloud services?
1. You can change fixed costs into variable costs.
2. Economies of scale. Cloud services have huge data centers, so they cost less than running individual servers.
3. Stop guessing scale. You don't need physical servers for the maximum traffic, because cloud services provide auto scaling.
4. Agility, such as "Go global in minutes".
5. No maintenance cost for data centers.
