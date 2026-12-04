# 🤖 Supports AI/ML Deployments

## 📖 Overview
In the Junior stage, you explored *what* ML workloads look like. Now, you must actively support them. Data Scientists build models, but DevOps Engineers build the infrastructure to train, host, and serve those models reliably. You are the bridge between the data science team and production.

## 🧠 Key Concepts to Master

*   **Model Serving:** Deploying a trained model as an API endpoint so applications can send data and receive predictions.
*   **Containerization for ML:** Ensuring all ML dependencies (CUDA drivers, specific Python libraries) are securely packaged.
*   **GPU Management:** Understanding how to request, schedule, and manage expensive GPU instances (e.g., using Kubernetes device plugins).
*   **Model Versioning:** Treating ML models like software artifacts. Keeping track of which model version is deployed to which environment.

## 🛠️ Tools to Explore
*   **Container Orchestration:** Kubernetes (K8s).
*   **Model Serving:** KServe, Seldon Core, Triton Inference Server.
*   **ML Platforms:** MLflow (for tracking and registry), Kubeflow.

## 🎯 Actionable Goals (How to Practice)

1.  **Deploy a Model to Kubernetes:** Take a simple pre-trained model (like a sentiment analysis model from Hugging Face), wrap it in a FastAPI Python application, containerize it, and deploy it to a local Kubernetes cluster (like Minikube).
2.  **Test Inference:** Use `curl` or Postman to send a JSON payload to your deployed API and verify that it returns the correct prediction.
3.  **Resource Limits:** Configure your Kubernetes deployment to strictly limit the CPU and RAM the ML model can use, ensuring it doesn't crash the rest of the cluster.