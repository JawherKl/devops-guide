# 🔄 Builds and Maintains CI/CD

## 📖 Overview
As a Mid-Level Engineer, you are now the owner of the CI/CD pipelines. It is no longer enough to just make a pipeline "work"—it needs to be fast, secure, and reliable. You will be responsible for optimizing build times, managing artifacts, and implementing advanced deployment strategies.

## 🧠 Key Concepts to Master

*   **Pipeline Optimization:** Using caching (e.g., caching `npm` or `pip` dependencies) to drastically reduce build times.
*   **Artifact Management:** Storing build outputs (Docker images, `.jar` files) in a dedicated registry (Docker Hub, AWS ECR, Nexus) rather than just passing them between stages.
*   **Deployment Strategies:**
    *   **Blue/Green Deployments:** Switching traffic between two identical environments to reduce downtime.
    *   **Canary Releases:** Rolling out a new feature to a small percentage of users before a full rollout.
*   **GitOps:** Using Git as the single source of truth for infrastructure and application state (e.g., using ArgoCD or Flux).
*   **DevSecOps:** Integrating automated security scanning (SAST/DAST) and dependency vulnerability checks into the pipeline.

## 🛠️ Tools to Explore
*   **CI/CD Platforms:** GitHub Actions, GitLab CI, Jenkins.
*   **GitOps:** ArgoCD, Flux.
*   **Security:** SonarQube, Snyk, Trivy (container scanning).

## 🎯 Actionable Goals (How to Practice)

1.  **Pipeline Optimization:** Take a pipeline you built in the Junior stage. Add a caching step for the dependencies. Measure the build time before and after.
2.  **Docker Build & Push:** Create a multi-stage `Dockerfile` for an application (to keep the final image small). Update your CI/CD pipeline to build this image and push it to GitHub Container Registry (GHCR).
3.  **Vulnerability Scanning:** Add a step to your pipeline that scans your Docker image using Trivy. Configure the pipeline to fail if a "CRITICAL" vulnerability is found.