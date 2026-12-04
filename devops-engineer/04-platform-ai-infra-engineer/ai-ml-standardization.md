# 🧠 Standardizes Infrastructure for AI/ML

## 📖 Overview
AI/ML workloads are messy. Data scientists often work in isolated environments, with conflicting Python dependencies, and use ad-hoc scripts to access GPUs. Your job is to bring order to this chaos by standardizing the infrastructure. This means providing them with the right tools (standardized base images, shared storage, and GPU pools) so they can focus on the science.

## 🧠 Key Concepts to Master

*   **Standardized Base Images:** Creating custom Docker images that already contain CUDA drivers, standard ML libraries (PyTorch, TensorFlow, Pandas), and internal company certificates. This prevents the "it works on my laptop" problem.
*   **Centralized Data & Model Storage:** Providing standard, high-performance storage solutions (like S3 or NFS) where data scientists can store datasets and save trained model artifacts.
*   **GPU Node Pools:** Creating dedicated, tainted node pools in Kubernetes specifically for GPU workloads to ensure expensive GPU nodes aren't wasted on standard web applications.
*   **Experiments & Notebooks:** Providing managed JupyterHub or standard environments for data scientists to run their experiments.

## 🛠️ Tools to Explore
*   **Compute:** Nvidia GPU Operator, Kubernetes Node Affinity/Taints.
*   **Storage:** AWS S3, MinIO, Ceph.
*   **Environment:** JupyterHub, Docker.
*   **Versioning:** DVC (Data Version Control) - similar to Git for datasets.

## 🎯 Actionable Goals (How to Practice)

1.  **Build an ML Base Image:** Write a `Dockerfile` based on `nvidia/cuda`. Install Python, PyTorch, and TensorFlow. Push this image to a private registry for your "data science team" to use.
2.  **Kubernetes GPU Scheduling:** Configure a local or cloud Kubernetes cluster. Apply taints to a GPU node, and write a pod manifest that requests `nvidia.com/gpu: 1` with the correct tolerations.
3.  **Setup JupyterHub:** Deploy JupyterHub to a Kubernetes cluster and configure it so when a data scientist logs in, they get a standardized container environment using your custom ML base image.