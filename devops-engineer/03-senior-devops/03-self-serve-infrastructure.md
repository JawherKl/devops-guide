# 🧑‍💻 Builds Self-Serve Infrastructure

## 📖 Overview
If developers have to file a ticket with the DevOps team every time they need a database or a new environment, you are a bottleneck. At the Senior level, you must build **Internal Developer Platforms (IDPs)**. The goal is to provide a "Golden Path"—an automated, standardized way for developers to provision infrastructure and deploy code safely without needing to be infrastructure experts.

## 🧠 Key Concepts to Master

*   **Golden Paths:** Opinionated, pre-configured templates that represent the fastest and safest way to build and deploy an application at your company.
*   **Infrastructure as Code (IaC) Modularization:** Writing Terraform modules or Helm charts that developers can easily consume with a few variables, abstracting away the complex networking and security details.
*   **GitOps for Self-Service:** Allowing developers to request infrastructure via a Pull Request (PR) to a specific repository, which then automatically provisions the resources.
*   **Service Catalogs:** A centralized directory of all services, their ownership, and their dependencies.

## 🛠️ Tools to Explore
*   **Platforms:** Backstage (Spotify's IDP framework), Port.
*   **Provisioning:** Crossplane (Kubernetes-native infra provisioning), Terraform Modules.
*   **Deployment:** Helm, ArgoCD, Kustomize.

## 🎯 Actionable Goals (How to Practice)

1.  **Create a Golden Path Helm Chart:** Write a Helm chart that deploys a standard microservice (Deployment, Service, Ingress, HPA). Parameterize the image name and tag.
2.  **Developer Self-Service:** Create a GitHub repository for infrastructure requests. Create a template PR where a developer just has to fill out their app name and database type. Use GitHub Actions to trigger Terraform based on that PR.
3.  **Explore Backstage:** Install Backstage locally, create a simple custom plugin, and add your services to the catalog.