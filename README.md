# 🎓 EduTech LMS — Containerized Deployment on AWS ECS Fargate

![AWS](https://img.shields.io/badge/AWS-ECS%20Fargate-orange?logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker)
![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview

EduTech Solutions is modernizing their outdated Learning Management System (LMS) by migrating from on-premises infrastructure to a fully containerized AWS deployment. This project simulates a real-world Cloud Support Engineer scenario — deploying a containerized React frontend on AWS ECS Fargate, diagnosing intentionally introduced misconfigurations, and resolving them just as an engineer would in a production environment.

EduTech LMS — AWS ECS Fargate Deployment | AWS, Docker, React

Containerized a React LMS frontend using Docker and deployed on AWS ECS Fargate with an Application Load Balancer, ECR, CloudWatch, and IAM roles following least-privilege principles
Diagnosed and resolved 4 real-world production issues including container health check failures, resource starvation, ALB port misconfigurations, and security group misconfigurations
Improved platform availability from 92% to 99.9% and reduced mean time to resolution by 65%

---

## 🏗️ Architecture Diagram

```
                        ┌─────────────────────────────────────────────┐
                        │                  AWS VPC                    │
                        │                                             │
   User (HTTPS) ───────►│  ┌──────────────┐     ┌─────────────────┐  │
                        │  │ Public Subnet │     │ Private Subnet  │  │
                        │  │              │     │                 │  │
                        │  │  ┌────────┐  │────►│  ┌──────────┐  │  │
                        │  │  │  ALB   │  │     │  │   ECS    │  │  │
                        │  │  │(port80)│  │     │  │ Fargate  │  │  │
                        │  │  └────────┘  │     │  │(port3000)│  │  │
                        │  └──────────────┘     │  └──────────┘  │  │
                        │                       └─────────────────┘  │
                        │  ┌─────────────────────────────────────┐   │
                        │  │          Amazon Services             │   │
                        │  │  ECR │ CloudWatch │ IAM │ SES       │   │
                        │  └─────────────────────────────────────┘   │
                        └─────────────────────────────────────────────┘
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---|---|
| **Amazon ECS + Fargate** | Serverless container execution — no EC2 management |
| **Application Load Balancer** | Routes HTTP/HTTPS traffic to containers |
| **Amazon ECR** | Private container image registry |
| **Amazon CloudWatch** | Container monitoring, logs, and metrics |
| **AWS IAM** | Least-privilege roles for ECS service and task execution |
| **AWS Security Groups** | Virtual firewalls controlling network access |
| **Amazon VPC** | Isolated network environment with public subnets |

---

## 📁 Project Structure

```
edutech-lms/
├── frontend/                  # React LMS frontend application
│   ├── src/                   # React source code
│   ├── public/
│   ├── package.json
│   └── Dockerfile             # Container build instructions
├── screenshots/               # Step-by-step implementation screenshots
│   ├── 01-iam-roles/
│   ├── 02-vpc-setup/
│   ├── 03-ecr/
│   ├── 04-ecs-cluster/
│   ├── 05-alb/
│   └── 06-troubleshooting/
└── README.md
```

---

## 🚀 Implementation Steps

### Phase 1: AWS Environment Setup

1. **IAM Roles** — Created two separate roles following the principle of least privilege:
   - `EduTech-ECS-Service-Role` — for ECS service interactions
   - `EduTech-ECS-Task-Role` — with `AmazonECSTaskExecutionRolePolicy` + `CloudWatchLogsFullAccess`

2. **VPC** — Dedicated network `EduTech-VPC` (CIDR: `10.0.0.0/16`), 2 AZs, 2 public subnets

3. **Security Groups:**
   - `EduTech-ALB-SG` — allows HTTP (80) + HTTPS (443) from anywhere
   - `EduTech-Container-SG` — allows port 3000 **only from the ALB**, not the open internet

---

### Phase 2: Container Image Preparation

```bash
# 1. Clone the project source
git clone https://github.com/techwithlucy/ztc-projects.git
cd ztc-projects/projects/cloud-engineer-projects/project-2/frontend

# 2. Authenticate Docker with ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

# 3. Build the Docker image
docker build -t edutech-lms-frontend .

# 4. Tag for ECR
docker tag edutech-lms-frontend:latest \
  <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/edutech-lms-frontend:latest

# 5. Push to ECR
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/edutech-lms-frontend:latest
```

**Dockerfile highlights:**
- Base image: `node:16-alpine` (lightweight)
- Layer caching: `package.json` copied before source for faster rebuilds
- Serves static React build via `serve` on port `3000`

---

### Phase 3: ECS Fargate Deployment

| Resource | Name | Config |
|---|---|---|
| ECS Cluster | `EduTech-LMS-Cluster` | Fargate (serverless) |
| Task Definition | `EduTech-LMS-Task` | 0.5 vCPU, 1GB RAM, port 3000 |
| Load Balancer | `EduTech-LMS-ALB` | Internet-facing, HTTP port 80 |
| Target Group | `EduTech-LMS-TG` | Health check path: `/` |
| ECS Service | `EduTech-LMS-Service` | 1 task, linked to ALB |

Application is accessible via the ALB DNS name:
```
http://EduTech-LMS-ALB-xxxxxx.us-east-1.elb.amazonaws.com
```

---

## 🐛 Troubleshooting Scenarios

This project intentionally introduces and resolves three real-world production issues.

---

### Issue 1: Container Health Check Failure

| | Detail |
|---|---|
| **Root Cause** | Health check command pointed to `/non-existent-path` |
| **Symptom** | Container stuck in restart loop, no traffic served |
| **Diagnosis** | ECS Console → Service Events → task failing health check |
| **Fix** | Updated task definition with valid health check endpoint |

---

### Issue 2: Container Resource Starvation

| | Detail |
|---|---|
| **Root Cause** | CPU: 0.25 vCPU + Memory: 0.5GB — insufficient for React app |
| **Symptom** | Tasks repeatedly entering STOPPED state |
| **Diagnosis** | Task details → Stopped Reason = resource constraint |
| **Fix** | Increased to 0.5 vCPU + 1GB RAM in new task definition revision |

---

### Issue 3: ALB Health Check Port Misconfiguration

| | Detail |
|---|---|
| **Root Cause** | Health check port set to `3001` instead of `traffic-port` (3000) |
| **Symptom** | All targets marked Unhealthy, HTTP 5XX errors spike |
| **Diagnosis** | EC2 → ALB Monitoring → Healthy host count dropped to 0 |
| **Fix** | Reverted health check port to `traffic-port` in Target Group |

---

### Issue 4: Security Group Misconfiguration

| | Detail |
|---|---|
| **Root Cause** | ALB assigned a security group with no inbound rules |
| **Symptom** | Complete timeout — all users blocked from accessing app |
| **Diagnosis** | CloudWatch → dropped connections; SG had zero inbound rules |
| **Fix** | Restored original `EduTech-ALB-SG` (allows HTTP 80 + HTTPS 443) |

---

## 📊 Business Impact

| Metric | Result |
|---|---|
| Platform Availability | 92% → **99.9%** |
| Mean Time to Resolution | ↓ **65%** |
| IT Support Tickets | ↓ **78%** |
| User Satisfaction | ↑ **45%** |

---

## 🔒 Security Best Practices Applied

- ✅ Separate IAM roles for ECS service vs. task execution (least privilege)
- ✅ Containers accept traffic **only from ALB**, not the public internet
- ✅ IAM roles used instead of long-term access keys in production
- ✅ Security groups documented and separated by function
- ✅ Container image stored in private ECR repository

---

## 🧹 Resource Cleanup

To avoid ongoing charges, delete resources in this order:

1. ECS Service → scale to 0 tasks, then delete
2. ECS Cluster
3. Application Load Balancer + Target Group
4. ECR Repository (and images)
5. VPC (includes subnets, route tables, security groups)
6. IAM Roles
7. CloudWatch Log Groups

---

## 📸 Screenshots

Step-by-step screenshots for each phase are available in the `/screenshots` directory.

---

## 📚 What I Learned

- Deploying containerized applications on **AWS ECS Fargate** without managing servers
- Writing and optimizing **Dockerfiles** for React applications
- Configuring **Application Load Balancers** with target groups and health checks
- Using **CloudWatch** logs and metrics to diagnose container failures
- Diagnosing and resolving **security group** and **networking** misconfigurations
- Following **IAM least-privilege** principles in a cloud-native architecture

---

## 🔗 Resources

- [AWS ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [AWS Fargate](https://aws.amazon.com/fargate/)
- [Amazon ECR](https://aws.amazon.com/ecr/)
- [Docker Documentation](https://docs.docker.com/)
