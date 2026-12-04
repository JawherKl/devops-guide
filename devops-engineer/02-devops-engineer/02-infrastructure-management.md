# 🏗️ Deploys and Manages Infrastructure

## 📖 Overview
Clicking around in the AWS or Azure console does not scale. As a DevOps Engineer, you must transition to **Infrastructure as Code (IaC)**. This means writing code to provision servers, networks, and databases, allowing you to version control, review, and replicate your infrastructure flawlessly.

## 🧠 Key Concepts to Master

*   **Terraform State Management:** Understanding how Terraform keeps track of resources and why storing the `terraform.tfstate` file remotely (e.g., in an S3 bucket with DynamoDB locking) is critical for teams.
*   **Terraform Modules:** Writing reusable chunks of Terraform code so you don't repeat yourself (DRY) across different environments (Dev, Staging, Prod).
*   **Configuration Management:** Using tools like Ansible to configure the software *inside* the provisioned servers (e.g., installing Nginx, configuring firewall rules).
*   **Environment Parity:** Ensuring your Development, Staging, and Production environments look identical, reducing "it works on my machine" bugs.

## 🛠️ Tools to Explore
*   **Provisioning:** Terraform, AWS CloudFormation, Pulumi.
*   **Configuration Management:** Ansible, Chef, Puppet.
*   **Cloud Providers:** AWS (VPC, EC2, RDS), GCP.

## 🎯 Actionable Goals (How to Practice)

1.  **Build a VPC from Scratch:** Using Terraform, write code to provision a custom VPC with 2 public subnets and 2 private subnets across different Availability Zones.
2.  **Remote State:** Configure your Terraform project to store its state file in an AWS S3 bucket.
3.  **Server Provisioning & Configuration:** Use Terraform to provision an EC2 instance, and then use Ansible to install and start Docker on that instance.