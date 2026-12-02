# AWS E-commerce Architecture – ECS Fargate

## Project Overview
Designed a scalable, highly available, and cost-efficient containerized e-commerce application using AWS ECS and Fargate.

The application supports product browsing, customer orders, and payment processing.

## AWS Services
- **Amazon ECS + Fargate:** Run containers without managing servers.
- **Amazon ECR:** Store Docker images.
- **Application Load Balancer:** Distribute incoming traffic.
- **Amazon RDS:** Managed relational database.
- **Amazon VPC:** Private networking across two Availability Zones.
- **IAM & Secrets Manager:** Secure permissions and credentials.
- **CloudWatch:** Monitoring, logs, and alarms.

## Architecture & Data Flow
Customer → HTTPS → ALB → ECS Fargate → RDS

Docker images are stored in ECR and deployed to ECS. Fargate tasks run in private subnets across two Availability Zones. The ALB routes requests to healthy containers.

## Security & Reliability
- HTTPS, security groups, and least-privilege IAM.
- Private ECS tasks and RDS database.
- ECS Service Auto Scaling based on CPU and memory.
- Multi-AZ deployment, health checks, and automatic task replacement.
- CloudWatch alarms and logs for troubleshooting.

## Cost Optimization
Fargate eliminates EC2 server management. Right-sized containers, autoscaling, and appropriate RDS capacity help control costs.

## Failure Handling
If a container fails, ECS replaces it automatically. The ALB routes traffic only to healthy tasks. RDS Multi-AZ supports database failover.

## Conclusion
This architecture provides a secure, resilient, and scalable foundation for a containerized e-commerce application.


<img width="2115" height="1152" alt="AWS E-COMMERCE" src="https://github.com/user-attachments/assets/70946d37-0e88-4b50-9930-cdc09a6307cd" />

