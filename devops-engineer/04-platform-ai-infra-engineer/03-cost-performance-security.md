# 💰 Optimizes Cost, Performance, and Security

## 📖 Overview
As a Platform Engineer, you own the cloud bill. AI/ML and Kubernetes can easily lead to massive, unexpected costs if not managed properly. Simultaneously, you must ensure the platform is highly performant and secure by default. You achieve this through **Policy as Code** and continuous optimization.

## 🧠 Key Concepts to Master

*   **FinOps (Cloud Financial Management):** Tagging all resources correctly, identifying orphaned resources (unattached disks, old IPs), and leveraging Spot Instances for non-critical workloads.
*   **Right-Sizing:** Continuously monitoring resource requests and limits in Kubernetes. If a pod requests 4GB of RAM but only uses 500MB, you are wasting money and cluster capacity.
*   **Policy as Code (PaC):** Instead of manually reviewing infrastructure, write automated policies that reject deployments that violate security rules.
*   **Cost Visibility:** Providing dashboards to teams so they can see exactly how much *their* specific application or ML model is costing the company.

## 🛠️ Tools to Explore
*   **Cost Management:** Kubecost, OpenCost, AWS Cost Explorer.
*   **Policy as Code:** Open Policy Agent (OPA) with Gatekeeper, Kyverno.
*   **Security Scanning:** Trivy, Clair, SonarQube.

## 🎯 Actionable Goals (How to Practice)

1.  **Implement Kubecost:** Deploy Kubecost to a Kubernetes cluster. Create a report that shows the cost of different namespaces (e.g., `team-a-dev` vs `team-b-prod`).
2.  **Policy Enforcement:** Write a Kyverno or OPA policy that automatically blocks any Kubernetes deployment that tries to run a container as the `root` user.
3.  **Spot Instance Strategy:** Read about AWS Spot Instances. Create a Terraform script that provisions an EKS cluster with a mix of On-Demand nodes (for critical apps) and Spot nodes (for batch ML jobs).