# ⚙️ Automates Workflows

## 📖 Overview
"Automate, Deploy, Repeat" isn't just a slogan; it's your daily reality. Beyond CI/CD pipelines, you will be tasked with automating the daily operational toil that plagues engineering teams. This involves writing custom scripts, connecting APIs, and creating self-healing systems.

## 🧠 Key Concepts to Master

*   **Scripting for Operations:** Advanced Python or Bash for interacting with cloud APIs (using SDKs like `boto3`).
*   **Event-Driven Automation:** Triggering scripts based on alerts. For example, if a server's CPU hits 90%, automatically trigger a script to scale up.
*   **ChatOps:** Integrating operational tools into chat platforms (like Slack or Microsoft Teams). E.g., typing `/deploy-staging` in Slack to trigger a pipeline.
*   **Scheduled Tasks:** Using Cron, AWS EventBridge, or systemd timers to run routine maintenance tasks (backups, log rotation, cleanups).

## 🛠️ Tools to Explore
*   **Languages:** Python (highly recommended), Bash, Go (for advanced tooling).
*   **Serverless:** AWS Lambda, Google Cloud Functions (perfect for lightweight automation).
*   **Automation Platforms:** Ansible, N8n (for workflow automation).

## 🎯 Actionable Goals (How to Practice)

1.  **Auto-Remediation Script:** Write a Python script using `boto3` that checks for EC2 instances with high CPU usage. If an instance is stuck, have the script reboot it.
2.  **Slack Integration:** Create a simple AWS Lambda function connected to an API Gateway. Use a Slack webhook to trigger the Lambda function, which then sends a message back to Slack with the status of your AWS resources.
3.  **Automated Cleanup:** Write a script that runs weekly to find and delete unattached EBS volumes in your AWS account to save costs.