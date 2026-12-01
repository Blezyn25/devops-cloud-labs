# AWS Application Load Balancer & Auto Scaling Lab 

## Overview
Built and verified an internet-facing Application Load Balancer (ALB) routing HTTP traffic across EC2 instances managed by an Auto Scaling Group (ASG) inside a multi-Availability Zone VPC.

## Architecture Highlights
- **Multi-AZ VPC (ble-vpc-vpc)**: Configured subnets across two Availability Zones with route table rules directing outbound internet traffic (0.0.0.0/0) to an Internet Gateway (igw-00296a15fda4145c1).
- Security Groups: Separated traffic access between the ALB and backend instances, allowing HTTP (port 80) and controlled administrative access.
- Launch Template & Auto Scaling Group: Defined instance configuration via a launch template (ble-alb-template) and attached an Auto Scaling Group to a Target Group (ble-dev-tg).
- **Application Load Balancer (ble-lb)**: Configured an HTTP listener on port 80 forwarding traffic to healthy targets in ble-dev-tg and verified browser access over http://.

## Verification & Console Proof
- **Target Group (ble-dev-tg)**: Confirmed 2/2 healthy targets registered across availability zones.
  ![Target Group Healthy Targets](images/target.png)
- **Application Load Balancer (ble-lb)**: Verified active load balancer routing traffic to the target group.
  ![Application Load Balancer Details](images/alb.png)

## Troubleshooting Takeaway
- Confirmed target health (2/2 healthy in ble-dev-tg) and route table connectivity first when troubleshooting initial browser connection failures, then verified access using explicit http:// rather than defaulting to https://.



