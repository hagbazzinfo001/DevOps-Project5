# Project: RetroGames' Super Mario EKS Deployment
![Super Mario](https://imgur.com/Njqsei9.gif)  

**Company:** RetroGames Inc.  
**Role:** Cloud/DevOps Engineer  
**Mission:** "Project Mushroom" - High-Availability Gaming on AWS EKS  
**Duration:** Week 23-24 (2 weeks)  

## 1. Technical Standards & Constraints (CRITICAL)

**WARNING:** To support automated grading, you MUST adhere to the following naming conventions and configuration standards. Failure to follow these constraints will result in script failure and a grade of zero for the automated portion.

| Resource | Constraint Value / Requirement |
| :--- | :--- |
| **AWS Region** | us-east-1 (N. Virginia) |
| **EKS Cluster Name** | project-mario-cluster |
| **VPC Name Tag** | project-mario-vpc |
| **Application Namespace** | mario-app |
| **IAM User (Developer)** | mario-dev-view |
| **S3 Bucket (Assets)** | mario-assets-[your-student-id] |
| **Lambda Function** | mario-asset-processor |
| **Resource Tagging** | All resources must have the tag `Project: mario-2025-capstone` |
| **Terraform Outputs** | Root module must output: `cluster_endpoint`, `cluster_name`, `region`, `vpc_id`, `assets_bucket_name` |

## 2. Introduction & Company Background

Welcome to RetroGames Inc.! We are a gaming startup reviving classiqc arcade titles for the modern web. Our engineering team wants to decouple our classic Super Mario application from legacy servers and host it natively on the cloud using a modern orchestration platform to ensure high availability and auto-scaling.

As our new Cloud DevOps Engineer, you are entrusted with "Project Mushroom." Your mission is to provision our production-grade Kubernetes environment on AWS and deploy the Super Mario application. This foundational environment will dictate our ability to handle sudden spikes in player traffic worldwide.

## 3. Your Mission

Your objective is to provision a secure Amazon EKS cluster and deploy the Super Mario application. You must automate the infrastructure, secure developer access, implement observability, and extend the architecture with event-driven serverless components.

**Success looks like:** A fully automated infrastructure pipeline, the Super Mario application running reliably, centralized logging, and a secured cluster ready for developer hand-off.

## 4. Required Files to Create

This repository is currently an **empty slate**. To achieve full marks, your repository must contain the following files organized logically from scratch:

### Infrastructure as Code (Terraform)
* `main.tf`: Core networking, EKS cluster, node groups, and IAM roles.
* `variables.tf`: Variable definitions.
* `backend.tf`: Configuration for remote state locking.
* `outputs.tf`: Required Terraform outputs.

### Kubernetes Manifests
* `deployment.yaml`: Deployment scaling the Super Mario application.
* `service.yaml`: Exposure of the application via a load balancer.
* `horizontal-pod-autoscaler.yaml`: Auto-scaling logic.
* `namespace.yaml` & `network-policy.yaml`: Logical isolation and security policies.

### Serverless & CI/CD
* `lambda_function.py` or `.js`: Code for the S3 bucket processor.
* `.github/workflows/deploy.yml`: GitHub Actions CI/CD Pipeline configuration.

---

## 5. Core Requirements (Mandatory)

You must complete all sections below to pass.

### 5.1. Infrastructure as Code (IaC)
Provision all AWS infrastructure using Terraform.
- **VPC:** Create a new VPC (`project-mario-vpc`) with public and private subnets across at least two Availability Zones (AZs) in `us-east-1`.
- **EKS Cluster:** Provision a functional EKS cluster (>= v1.29.0) named `project-mario-cluster`. Include an OIDC provider for IRSA.
- **Node Group Details**: Use instance type `t3.medium`, disk size `30 GiB`, SSH Key `eks-key`. Desired size: `2`, Min: `1`, Max: `4`.
- **IAM:** Create necessary roles for the Cluster and Node Groups adhering to least-privilege principles.
- **State Management:** **Crucial:** You must configure a secure remote state management (e.g., S3 + DynamoDB for state locking) to ensure your CI/CD pipeline functions correctly. Local state files are not accepted.

### 5.2. Application Deployment
Deploy the `super-mario` application to your EKS cluster in the `mario-app` namespace.
- **Docker Image:** You must use the public image **`sevenajay/mario:latest`**.
- **Ports:** The container listens on port `80` (TCP).
- **Topology:** Ensure a baseline of `3` replicas.
- **Resource Constraints:** CPU Request `100m`, Limit `500m`. Memory Request `128Mi`, Limit `512Mi`.
- **Probes:** Configure Liveness, Readiness, and Startup probes to ping `path: /` on HTTP.

### 5.3. High Availability and Autoscaling
- Ensure your `horizontal-pod-autoscaler.yaml` is configured to scale from `3` to `10` replicas.
- Autoscaling must trigger at `70%` average CPU utilization and `80%` average Memory utilization.

### 5.4. Secure Developer Access
Enable the development team to troubleshoot the application and infrastructure without administrative privileges. You must create an IAM user (`mario-dev-view`) with two layers of access:
- **AWS Console Access:** Attach the AWS managed policy `ReadOnlyAccess` to this user. This allows them to log in to the AWS Console and view resources (EC2, EKS, CloudWatch) but not modify them.
- **Kubernetes Cluster Access:** Map this IAM user to a Kubernetes RBAC role that grants read-only access (e.g., the `view` ClusterRole).
- **Verification:** This user must be able to run `kubectl get pods -n mario-app` but fail to run `kubectl delete pod`.
- **Deliverable:** You must submit the Access Key ID and Secret Access Key for this specific user.

### 5.5. Observability (Logging & Monitoring)
A production cluster is a black box without logs. You must configure the cluster to ship logs to Amazon CloudWatch and enable basic monitoring.
- **Control Plane Logging:** Enable EKS Control Plane logging (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`) so they appear in CloudWatch Log Groups.
- **Retention**: Set CloudWatch log retention strictly to `14` days.
- **Application Logging:** Configure container logs to ship to CloudWatch.
- **Goal:** We should be able to see the Super Mario app logs in the CloudWatch console.

### 5.6. Event-Driven Extension (Serverless)
RetroGames' community team needs a place to upload user-generated content and screenshots that are automatically processed.
- **S3 Bucket:** Create a private S3 Bucket named `mario-assets-[your-student-id]` (replace suffix with your ID/Name to ensure uniqueness).
- **Lambda Function:** Create a Lambda function named `mario-asset-processor` (Python or Node.js).
- **Trigger:** Configure an S3 Event Notification such that when a file is uploaded to the bucket, the Lambda function is triggered.
- **Logic:** The Lambda function code can be simple; it should print/log the name of the uploaded file to CloudWatch Logs. `"Asset received: [filename]"`.

*Note: the user you create for grading, must have permission to put into the created bucket.*

### 5.7. CI/CD Automation
Implement a CI/CD pipeline (e.g., GitHub Actions) to automate infrastructure changes.
- **Workflow:**
  - Pull Request: Triggers `terraform plan`.
  - Merge to Main: Triggers `terraform apply`.
- **Security:** AWS credentials must be stored as repository secrets (OIDC or Access Keys), never hardcoded.

## 6. Bonus Objectives (Extra Marks)

Completing these objectives demonstrates Senior-level capability.

### 6.1. Advanced Container Monitoring (Prometheus)
Enhance visibility into application performance.
- **Integration:** Install Prometheus in the cluster and establish a `ServiceMonitor` to scrape metrics from the deployed Super Mario application.

### 6.2. Advanced Networking & Ingress
Expose the application securely to the public internet using application routing rather than a generic Classic Load Balancer.
- **Ingress Controller:** Install the AWS Load Balancer Controller.
- **Ingress Resource:** Create an Ingress resource to expose the `mario-service` via an Application Load Balancer (ALB).
- **DNS & TLS:**
  - Configure a custom domain (or use a magic DNS like nip.io if you do not own a domain).
  - Terminate TLS (HTTPS) at the ALB using a certificate from AWS Certificate Manager (ACM).

**WARNING:** Be careful with all resources created. Ensure you review and understand the benefits and cost implications of all resources and configurations. Only create and configure minimally with respect to the task required.

## 7. Deliverables

Submit a single Google Document, uploaded to google drive and Viewer privilege shared, containing the following links and details:
- **Tagging:** Make sure all infrastructure resources on AWS are tagged with the tag `Project: mario-2025-capstone`.
- **Git Repository Link:** Source code for Terraform, Pipeline YAML, Lambda Code, and Application manifests/values. Ensure the repo is public or access is granted.
- **Architecture Diagram:** A high-level visual of your VPC, EKS, Application Layer, and the S3-Lambda flow.
- **Deployment Guide:**
  - How to trigger the pipeline.
  - The URL to access the running Super Mario game.
- **Grading Credentials:** Access Key and Secret Key for the `mario-dev-view` user.
- **Grading Data:**
  - You must generate a JSON output file of your infrastructure to assist the grading script.
  - Run the following command in your Terraform root and commit the resulting file to the root of your repo: `terraform output -json > grading.json`

## 8. Grading Rubric

| Category | Requirement | Weight |
| :--- | :--- | :--- |
| **Core: Standards** | Adherence to naming conventions and Region. | 5% |
| **Core: Infra** | VPC, EKS, and Remote State configured correctly via IaC. | 20% |
| **Core: App** | Super Mario App running in `mario-app` namespace; HPA configured; pods healthy. | 15% |
| **Core: Security** | Developer IAM User (Console ReadOnly + PutObject for specified S3 bucket + K8s RBAC View) configured correctly. | 15% |
| **Core: Observability** | CloudWatch Logs enabled for Control Plane and Containers. | 10% |
| **Core: Serverless** | S3 Bucket triggers Lambda; Lambda logs successfully to CloudWatch. | 10% |
| **Core: CI/CD** | Pipeline successfully Plans on PR and Applies on Merge. | 10% |
| **Bonus** | Advanced Monitoring (Prometheus) and/or Advanced Networking (ALB/HTTPS). | 15% |

*Author: Owolabi Agbabiaka (Cloud & DevOps Engineer)*





