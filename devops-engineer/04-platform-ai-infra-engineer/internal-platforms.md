# 🏢 Designs and Builds Internal Platforms

## 📖 Overview
An Internal Developer Platform (IDP) is a layer on top of your infrastructure that provides self-service capabilities to developers. Instead of waiting for the DevOps team to provision a database or set up a CI/CD pipeline, the developer uses your platform to spin up exactly what they need in minutes.

## 🧠 Key Concepts to Master

*   **The "Golden Path":** An opinionated, well-supported workflow. For example, you provide a template that instantly sets up a new microservice with logging, monitoring, CI/CD, and Kubernetes manifests pre-configured.
*   **Abstraction (The API of the Platform):** Hiding the complex YAML and Terraform from the developers. They shouldn't need to know how an AWS VPC works; they just need to request "an environment."
*   **Control Plane vs. Data Plane:** Understanding how the platform (control plane) manages the actual infrastructure (data plane) without becoming a bottleneck.
*   **Backstage & Service Catalogs:** Creating a single pane of glass where developers can find all the services, documentation, and tools their team owns.

## 🛠️ Tools to Explore
*   **Developer Portals:** Spotify Backstage, Port, Cortex.
*   **Control Planes:** Crossplane, AWS Controllers for Kubernetes (ACK).
*   **Templates:** Cookiecutter, GitHub Template Repositories.

## 🎯 Actionable Goals (How to Practice)

1.  **Build a Golden Path:** Create a GitHub template repository for a standard Python or Node.js app. Include a pre-written `Dockerfile`, a CI/CD pipeline, and basic Kubernetes manifests.
2.  **Crossplane 101:** Install Crossplane on a local Kubernetes cluster (like Kind). Define a Composite Resource (XRD) that allows a developer to request an S3 bucket by simply applying a 5-line YAML file.
3.  **Backstage Catalog:** Install Backstage locally and register 3 of your personal projects into the software catalog. 