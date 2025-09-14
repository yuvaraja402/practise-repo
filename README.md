# Infrastructure Prep

This repository is designed to quickly spin up infrastructure in **AWS** to support both **CI** (Continuous Integration) and **CD** (Continuous Delivery) phases for any web application.

---

## Prerequisites

Before using this repository, make sure you have:

- An **AWS root account** (used only to create initial resources and IAM users)
- A **developer IAM user** with appropriate permissions (ECR, Secrets Manager, EC2, EKS)
- A **GitHub repository** connected to this infrastructure

---

## CI Phase Checklist

1. **Branching Strategy**
   - Create two branches: `dev-test` and `production`
2. **Build**
   - Dockerize the application
   - Push the image to Amazon ECR
3. **Testing**
   - Run tests on the Docker image before pushing to production

---

## CD Phase Checklist

1. **EKS Setup**
   - Create and configure an EKS cluster
2. **Helm Installation**
   - Install Helm for Kubernetes package management
3. **ArgoCD Installation**
   - Deploy ArgoCD for GitOps-driven CD
4. **Deployment**
   - Pull the container from ECR and deploy it to EKS
   - Expose the service to start serving live traffic

---

This repository aims to reduce setup time and provide a repeatable, reliable infrastructure for web application delivery.
