# DevOps Project - AWS Infrastructure (Terraform)

Terraform configuration for deploying a production-ready EKS cluster infrastructure to support microservices architecture on AWS.

## Infrastructure Overview

This repository provisions the following AWS resources:

### 1. **Backend State Management**
- **S3 Bucket**: `terraform-eks-state-bucket-otel` (versioned, encrypted)
- **DynamoDB Table**: `terraform-eks-state-locks` (state locking)

### 2. **Networking (VPC Module)**
- **VPC**: 10.0.0.0/16 CIDR block with DNS support
- **Subnets**: 
  - 3 Private Subnets (10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24)
  - 3 Public Subnets (10.0.4.0/24, 10.0.5.0/24, 10.0.6.0/24)
- **Availability Zones**: ap-south-1a, ap-south-1b, ap-south-1c
- **NAT Gateways**: 3 (one per AZ for high availability)
- **Internet Gateway**: 1
- **Route Tables**: Public and private routing

### 3. **EKS Cluster (EKS Module)**
- **Cluster Name**: demo-eks-cluster
- **Kubernetes Version**: 1.30
- **Node Groups**:
  - Instance Type: t3.medium
  - Capacity Type: ON_DEMAND
  - Scaling: Min 1, Desired 2, Max 4 nodes
- **IAM Roles**: Cluster and node roles with required policies

## Prerequisites

- Terraform >= 1.0
- AWS CLI configured
- AWS credentials with appropriate permissions

## Deployment Steps

### 1. Initialize Backend
```bash
cd backend
terraform init
terraform apply
```

### 2. Deploy Infrastructure
```bash
cd ..
terraform init
terraform apply
```

### 3. Configure kubectl
```bash
aws eks update-kubeconfig --region ap-south-1 --name demo-eks-cluster
```

## Outputs

- `cluster_endpoint`: EKS cluster API endpoint
- `cluster_name`: EKS cluster name
- `vpc_id`: VPC identifier

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      AWS Region (ap-south-1)            │
│  ┌───────────────────────────────────────────────────┐  │
│  │  VPC (10.0.0.0/16)                                │  │
│  │  ┌─────────────┬─────────────┬─────────────┐     │  │
│  │  │   AZ-1a     │   AZ-1b     │   AZ-1c     │     │  │
│  │  ├─────────────┼─────────────┼─────────────┤     │  │
│  │  │ Public      │ Public      │ Public      │     │  │
│  │  │ Subnet      │ Subnet      │ Subnet      │     │  │
│  │  │ NAT GW      │ NAT GW      │ NAT GW      │     │  │
│  │  ├─────────────┼─────────────┼─────────────┤     │  │
│  │  │ Private     │ Private     │ Private     │     │  │
│  │  │ Subnet      │ Subnet      │ Subnet      │     │  │
│  │  │ EKS Nodes   │ EKS Nodes   │ EKS Nodes   │     │  │
│  │  └─────────────┴─────────────┴─────────────┘     │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Customization

Modify `variables.tf` to adjust:
- Region and availability zones
- VPC and subnet CIDR blocks
- EKS cluster version
- Node group instance types and scaling

## Clean Up

```bash
terraform destroy
```
