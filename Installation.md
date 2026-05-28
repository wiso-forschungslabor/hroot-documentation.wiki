# Installation and Deployment Overview

To install `hroot`, you will need a copy of the source code (typically a fork of the main repository, allowing you to track upstream updates). This page helps you choose the correct deployment path for your laboratory and redirects you to the detailed configuration steps.

---

## 🏗️ Choosing Your Deployment Scenario

Use the comparative matrix below to decide which deployment path fits your infrastructure, security requirements, and technical expertise.

### 1. Docker vs. Manual Deployment

| Feature | 🐳 Docker Deployment (Recommended) | ⚙️ Manual Deployment (Legacy) |
| :--- | :--- | :--- |
| **Setup Speed** | **Fast (minutes)**: Pre-packaged dependencies. | **Medium**: Requires manual installation of Ruby/MySQL. |
| **Isolation** | **High**: Runs in secure, separate containers. | **None**: Runs directly on host OS libraries. |
| **System Maintenance** | **Low**: Container images are updated automatically. | **High**: Manual OS package & Ruby updates required. |
| **Host Support** | Any Linux OS with Docker Engine. | Certified mostly on Ubuntu Server LTS editions. |

### 2. Selecting Your Docker Compose Setup Mode

If you choose the Docker deployment method, select one of the following scenarios based on your server architecture:

| Scenario | Mode | Purpose | Routing & SSL Management |
| :--- | :--- | :--- | :--- |
| **A. Standard Setup** | Standalone Compose | A dedicated server hosting only one `hroot` instance. | Handled automatically by the built-in web container. |
| **B. Shared Proxy** | Multi-Instance Compose | Hosting multiple instances/labs on a single server. | Routed through a central reverse proxy with shared SSL certificates. |
| **C. App-Only** | External Host Proxy | Integrating with existing web servers on your Linux host. | Traffic is passed directly to the app container via NGINX/Apache on the host. |

---

## 🛠️ Installation Paths

Once you have determined your target scenario, follow the step-by-step instructions:

### Path A: Docker Deployment (Recommended)
1. Proceed to **[[Docker Deployment]]** to install Docker and start the containers in your chosen mode.
2. Configure your environment keys in **[[Environment Configuration]]**.

### Path B: Manual Setup (No Docker)
1. Read the software prerequisites in **[[Ruby and the RVM]]**, **[[MySQL]]**, and **[[Git]]**.
2. Run code checkout and server provisioning steps in **[[Manual Deployment]]**.

---

## ⚙️ Initial Configuration & Maintenance
*   **[[Environment Configuration]]**: Secrets, security keys, Web Push keys, and migrating old `production.rb` settings to `.env`.
*   **[[Backup and Maintenance]]**: Backup workflows, updating the code, and mail relay setup checklists.