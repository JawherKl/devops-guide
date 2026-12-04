# ☁️ Gets Hands-on with Cloud

## 📖 Overview
The cloud is someone else's computer, but managing it requires a specific set of skills. As a Junior, you will move away from local virtual machines (like VirtualBox) and start provisioning resources in a cloud provider like AWS, Azure, or GCP. You need to understand the basic building blocks of cloud infrastructure.

## 🧠 Key Concepts to Master

*   **Compute:** Virtual Machines (EC2 in AWS, Compute Engine in GCP).
*   **Storage:** Object Storage (S3, Blob Storage) vs. Block Storage (Hard drives attached to VMs).
*   **Networking:** VPCs (Virtual Private Clouds), Subnets, Route Tables, and Security Groups (Firewalls).
*   **Identity and Access Management (IAM):** Users, Groups, Roles, and Policies. **Always follow the Principle of Least Privilege.**
*   **The Shared Responsibility Model:** Understanding what the cloud provider secures vs. what *you* are responsible for securing.

## 🛠️ Tools to Explore
*   **Providers:** AWS (Recommended, has a great Free Tier), Google Cloud (GCP), Microsoft Azure.
*   **CLI Tools:** `aws-cli` (or `gcloud`, `az`).
*   **Infrastructure as Code (IaC):** Just *look* at Terraform at this stage. Don't try to master it yet.

## 🎯 Actionable Goals (How to Practice)

1.  **Provision a Web Server:** Spin up an Ubuntu EC2 instance (t2.micro is usually free). SSH into it using a key pair. Install Nginx (`sudo apt install nginx`), and access the default Nginx page via the public IP.
2.  **Network Security:** Create a Security Group that allows inbound traffic *only* on port 22 (SSH from your IP) and port 80 (HTTP from anywhere). Verify you cannot access port 443 (HTTPS).
3.  **Host a Static Website:** Create an S3 bucket, upload an `index.html` file, and enable "Static Website Hosting" on the bucket.