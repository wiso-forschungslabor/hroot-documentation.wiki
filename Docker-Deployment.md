# Docker Deployment Guide (Recommended)

This guide details the setup and configuration of `hroot` using Docker and Docker Compose. This is the recommended approach for version 4.0+ as it isolates dependencies and simplifies updates.

## 🛠 Prerequisites

Ensure you have Docker and Docker Compose v2 installed on your system:

```bash
sudo apt update
sudo apt install docker-compose-v2
sudo usermod -aG docker $USER # Log out and back in to apply
```

---

## 🏗 Choose Your Compose Mode

Based on your infrastructure needs (identified in the [Decision Matrix](Installation.md#choosing-your-deployment-scenario)), select the appropriate Docker Compose command execution.

### Scenario A: Standalone Docker (Standard Setup)
*Best for: A dedicated server running only `hroot`, where Docker handles SSL automatically.*

Make sure your `.env` file is configured (see [Environment Configuration](Environment-Configuration)), then start the containers:

```bash
docker compose up -d
```

### Scenario B: Multi-instance / Shared Proxy Setup
*Best for: Hosting multiple laboratories or instances of `hroot` on the same physical server.*

This setup allows you to run multiple instances and route traffic through a shared central proxy (e.g., NGINX with SSL management):

```bash
docker compose -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d
```

### Scenario C: App-Only Setup (External Host-Nginx)
*Best for: Serving `hroot` behind an existing NGINX web server or proxy running directly on the Linux host.*

Use this override to only start the application and database containers without the internal web server/proxy:

```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
```

---

## 🚀 Running Initial Setup

After starting the containers for the first time, you must run the automated setup script to run database migrations and create the initial administrator account:

```bash
docker compose exec web bin/docker-setup
```

Follow the prompts in the terminal to set up the admin credentials.
