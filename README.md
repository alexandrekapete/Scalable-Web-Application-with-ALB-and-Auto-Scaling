# 🚀 Scalable Web Application with ALB and Auto Scaling

**AWS EC2-based web application with CloudFront, WAF, ALB, Auto Scaling, and Multi-AZ RDS**

This project designs a production-grade, highly available web application architecture using Amazon EC2 inside a properly architected VPC, spread across two Availability Zones, with all application compute isolated in private subnets.

The design achieves high availability and scalability through an Application Load Balancer and Auto Scaling Group, caches static content globally with CloudFront, protects the edge with AWS WAF, and runs a Multi-AZ RDS database with automatic failover. Systems Manager Session Manager provides administrative access with no bastion host, and Amazon CloudWatch + SNS give full observability into every layer.

![Architecture Diagram](Scalable%20Web%20Application%20with%20ALB%20and%20Auto%20Scaling.png)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Monitoring](#monitoring)
- [Security](#security)
- [Evidence](#evidence)

## Overview

This repository is a **design and documentation deliverable**: the architecture is fully specified and diagrammed. It has not been deployed to a live AWS account — every component below maps to a decision that would be made when actually standing this application up in production.

## Architecture

**Traffic flow:** User → Route 53 → CloudFront (with WAF) → Internet Gateway → ALB → Auto Scaling Group → EC2 (private subnets, both AZs) → RDS (Multi-AZ)

**Admin flow:** Admin → Systems Manager Session Manager → EC2. No bastion host, no open SSH port.

Components:

- **Amazon Route 53**: routes DNS to the ALB and checks its health.
- **Amazon CloudFront**: caches static content at the edge for low latency.
- **AWS WAF**: sits on CloudFront and blocks common attacks (OWASP Top 10).
- **Internet Gateway**: gives the public subnets a way out to the internet. Public subnet route table points here.
- **Application Load Balancer**: spreads traffic across the EC2 instances. Checks instance health every 30 seconds and stops routing to any instance that fails.
- **Auto Scaling Group**: scales between 2 and 6 instances based on CPU (target tracking); a step scaling policy kicks in for sudden traffic spikes.
- **VPC across two Availability Zones**:
   - **Public subnets**: just the NAT Gateway, no compute.
   - **Private subnets**: EC2 instances (Auto Scaling, Launch Template), each wrapped in its own Security Group, plus RDS Multi-AZ with automatic failover. Route table points to the NAT Gateway for outbound traffic.
- **Systems Manager Session Manager**: how admins connect to EC2, no bastion needed.
- **CloudWatch**: watches the ALB, ASG, EC2, RDS, and WAF.
- **SNS**: sends the alerts when something trips an alarm.

## Features

- **High availability** — runs across two Availability Zones, so losing one doesn't take the app down.
- **Auto scaling** — EC2 capacity adjusts automatically based on CPU load.
- **Fast content delivery** — CloudFront + Route 53 keep latency low for users anywhere.
- **Layered security** — WAF, Security Groups, and NACLs each add their own layer of protection.
- **No bastion host** — admins connect through Session Manager, not SSH.
- **Full monitoring** — CloudWatch + SNS alert the team when something needs attention.
- **Private compute** — the app and database aren't exposed to the internet directly.

## Technologies Used

- **Amazon Web Services (AWS)**
  - Route 53
  - CloudFront
  - AWS WAF
  - VPC (public & private subnets, route tables, NACLs)
  - Internet Gateway
  - NAT Gateway
  - Application Load Balancer (ALB) + Target Group
  - EC2 (Launch Template + Auto Scaling Group)
  - RDS (Multi-AZ, MySQL/PostgreSQL)
  - Systems Manager (Session Manager)
  - CloudWatch
  - SNS

## Monitoring

Amazon CloudWatch collects metrics from five sources across the architecture:

| Source | What CloudWatch tracks |
|---|---|
| **Application Load Balancer** | Request count, target response time (latency), 5xx error rate, healthy/unhealthy host count |
| **Auto Scaling Group** | Scaling activity (launches/terminations), instances in service vs. desired capacity |
| **EC2 instances** | CPU utilization, network in/out, status check failures |
| **RDS (Multi-AZ)** | Active connections, free storage space, replica lag, failover events |
| **AWS WAF** | Blocked request count — an early signal of an attack in progress, before it shows up anywhere else |

**CloudWatch Alarms** trigger on:
- Any unhealthy host
- High CPU (above 80% for 5 minutes)
- Low RDS storage (below 10%)
- A spike in WAF-blocked requests

**Amazon SNS** sends an alert to the team as soon as any alarm fires.

## Security

- **Private subnets**: All application compute and the database are isolated from the internet.
- **Security Groups**: Each EC2 instance only accepts traffic from the ALB. RDS only accepts traffic from EC2.
- **NACLs**: Extra rule layer at the subnet level.
- **WAF**: Blocks common web attacks (OWASP Top 10) at the CloudFront edge.
- **No bastion host**: Admin access goes through Systems Manager Session Manager instead of SSH.
- **Encryption**: Data encrypted at rest (RDS, EBS) and in transit (TLS).

## Evidence

AWS lab evidence screenshots are available in the [`evidences/`](evidences/) directory:

- [Screenshot 2026-11-27 195456](evidences/Captura%20de%20tela%202026-11-27%20195456.png)
- [Screenshot 2026-11-27 200129](evidences/Captura%20de%20tela%202026-11-27%20200129.png)
- [Screenshot 2026-11-27 200206](evidences/Captura%20de%20tela%202026-11-27%20200206.png)
- [CloudFront error](evidences/The%20erro%20of%20Cloudfront.png)
- [CloudFront domain](evidences/The%20cloudFront%20domani.png)
- [EC2 instance](evidences/Instance.png)
- [Instance session connection](evidences/Instance%20sessetion%20conect.png)
- [NAT Gateway](evidences/NAT.png)
- [Subnets](evidences/subnets.png)
- [Target](evidences/the%20target.png)
- [Target group error](evidences/the%20error%20of%20target%20group.png)
- [Load balancer](evidences/the%20load%20Balance.png)
- [Route tables](evidences/table%20routes.png)
