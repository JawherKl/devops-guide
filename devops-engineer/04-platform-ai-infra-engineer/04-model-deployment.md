# 🚀 Enables Teams to Train and Deploy Models

## 📖 Overview
Getting a model to work in a Jupyter Notebook is easy. Getting it to train automatically on new data and serve predictions to millions of users reliably is an infrastructure challenge. As a Platform Engineer, you build the MLOps pipelines and serving infrastructure that enable data scientists to deploy their models without writing Kubernetes manifests themselves.

## 🧠 Key Concepts to Master

*   **MLOps Pipelines (CI/CD/CT):** Continuous Integration, Continuous Delivery, and Continuous Training. Every time a data scientist pushes a new model version to Git, a pipeline should test, build, and deploy it.
*   **Model Serving:** Abstracting the deployment of models. Data scientists provide a model file, and the platform handles the API endpoints, autoscaling, and traffic routing.
*   **A/B Testing for Models:** Enabling the routing of 10% of user traffic to a new model while 90% stays on the old model, to compare performance.
*   **Model Registry:** A central hub to store and version trained models (e.g., "Sentiment-Model-v1.2").

## 🛠️ Tools to Explore
*   **Model Serving:** KServe, Seldon Core, BentoML, Triton Inference Server.
*   **Pipelines:** Kubeflow Pipelines, Argo Workflows, Apache Airflow.
*   **Registry:** MLflow Model Registry.

## 🎯 Actionable Goals (How to Practice)

1.  **Deploy a Model via KServe:** Install KServe on a Kubernetes cluster. Deploy a simple pre-trained model using a standard `InferenceService` YAML file. Watch KServe automatically create the deployment, service, and autoscaler.
2.  **Build an MLOps Pipeline:** Create a GitHub Action that triggers when a new `model.pkl` file is committed. The action should build a Docker image containing the model and push it to a registry.
3.  **Model A/B Testing:** Configure your model serving infrastructure (e.g., KServe) to split traffic 50/50 between two different versions of a model. Use a script to send 100 requests and verify that both models are receiving traffic.