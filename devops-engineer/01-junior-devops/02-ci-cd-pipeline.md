# 🔄 Writes First CI/CD Pipeline

## 📖 Overview
CI/CD (Continuous Integration / Continuous Deployment) is the heartbeat of modern software development. It replaces the manual process of copying files to a server with an automated, reliable, and repeatable process. As a Junior, you will be tasked with writing your first pipelines for smaller applications or assisting in maintaining existing ones.

## 🧠 Key Concepts to Master

*   **The CI/CD Lifecycle:**
    *   **CI (Continuous Integration):** Automatically building and testing code every time a developer pushes to the repository.
    *   **CD (Continuous Delivery/Deployment):** Automatically deploying the tested code to a staging or production environment.
*   **Pipeline Stages:** Source -> Build -> Test -> Deploy.
*   **Git Workflows:** Understanding Feature branching, Pull Requests, and the `main` branch.
*   **YAML Syntax:** Most CI/CD tools use YAML configuration files. Master the indentation!

## 🛠️ Tools to Explore
*   **CI/CD Platforms:** GitHub Actions (highly recommended for beginners), GitLab CI, Jenkins.
*   **Build Tools:** `npm` (Node.js), `pip` (Python), `Maven` (Java).

## 🎯 Actionable Goals (How to Practice)

1.  **The "Hello World" Pipeline:** Create a simple Node.js or Python app. Push it to GitHub. Create a `.github/workflows/main.yml` file that triggers on every push to `main`, installs the dependencies, and runs a linting check.
2.  **Docker Integration:** Modify your pipeline to build a Docker image of your application and push it to a free registry (like Docker Hub or GitHub Container Registry).
3.  **Secret Management:** Learn how to store sensitive data (like Docker Hub passwords) in GitHub Secrets and use them in your pipeline without hardcoding them in the YAML file.