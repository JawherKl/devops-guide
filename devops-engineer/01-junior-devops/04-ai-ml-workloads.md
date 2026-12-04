# 🤖 Explores AI/ML Workloads

## 📖 Overview
AI and Machine Learning are no longer just for data scientists, they are becoming a core part of infrastructure. As a Junior DevOps Engineer, you don't need to know how to train a neural network from scratch, but you *do* need to understand how AI workloads differ from traditional web applications. They are resource-heavy and require specific environments.

## 🧠 Key Concepts to Master

*   **Compute Requirements:** Understanding why ML often requires GPUs (Graphics Processing Units) or specialized hardware (like TPUs) instead of standard CPUs.
*   **The ML Lifecycle:**
    *   *Training:* The resource-intensive phase where the model learns from data.
    *   *Inference:* The phase where the trained model makes predictions (requires less compute, but needs to be fast).
*   **Data Handling:** ML models need massive amounts of data. Understanding how to mount large storage volumes or use object storage (like S3) for datasets.
*   **Containerization for ML:** Why Docker is crucial for packaging ML models and their dependencies (Python, PyTorch, TensorFlow) so they run consistently.

## 🛠️ Tools to Explore
*   **Environment:** Jupyter Notebooks (just to see how data scientists work).
*   **Containerization:** Docker.
*   **Hardware Monitoring:** `nvidia-smi` (if you have access to a GPU machine, or read about it).

## 🎯 Actionable Goals (How to Practice)

1.  **Containerize an ML App:** Find a simple "Hello World" machine learning script on GitHub (e.g., a Python script that predicts housing prices). Write a `Dockerfile` to containerize it. Run the container locally.
2.  **Resource Monitoring:** Run a heavy script inside a Docker container and use the `docker stats` command to observe the CPU and RAM usage. Notice how much more memory it uses compared to a simple web server.
3.  **Explore Model Registries:** Read up on what a "Model Registry" is (like MLflow) and why infrastructure engineers need to support them for versioning AI models.
