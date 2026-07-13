# AWS VPC High Availability Project

## Project Overview

In this project I created a custom AWS VPC and deployed two EC2 instances in different Availability Zones. I also created a Bastion Host to connect the private EC2 instances securely. After that I configured an Application Load Balancer and Target Group. Finally I tested the application using Load Balancer DNS.

This project helped me to understand how networking works in AWS and how traffic is distributed between multiple servers.

---

## AWS Services Used

- Amazon VPC
- Public Subnets
- Private Subnets
- Internet Gateway
- Route Tables
- Security Groups
- EC2 Instances
- Bastion Host
- Launch Template
- Auto Scaling Group
- Target Group
- Application Load Balancer

---

## Steps I Followed

1. Created a custom VPC.
2. Created two public subnets and two private subnets.
3. Attached Internet Gateway to the VPC.
4. Configured Route Tables for public and private subnets.
5. Created a Bastion Host in public subnet.
6. Launched EC2 instances in private subnets.
7. Connected to private EC2 through Bastion Host.
8. Started a Python HTTP server on port 8000.
9. Created a Launch Template.
10. Created an Auto Scaling Group.
11. Created a Target Group.
12. Created an Application Load Balancer.
13. Attached the Target Group to the Load Balancer.
14. Verified the health checks.
15. Tested the application using the Load Balancer DNS.

---

## Problems I Faced

- Target Group was showing unhealthy.
- My application was not running on port 8000.
- I understood that health checks only become healthy if application is running.
- I also learnt that opening the port alone is not enough.

---

## What I Learned

- How VPC works.
- Difference between public and private subnet.
- Why Bastion Host is used.
- How Load Balancer distribute the traffic.
- How Auto Scaling Group works.
- Importance of Target Group and Health Checks.
- Basic troubleshooting in AWS.

## Author

Preetham Thyagarthy
