
This guide details the setup and configuration of `hroot` using Docker and Docker Compose. This is the recommended approach for version 4.0+ as it isolates dependencies and simplifies updates.

## Prerequisites & Initial Configuration

1. Ensure you have Docker and Docker Compose v2 installed on your system:
   ```bash
   sudo apt update
   sudo apt install docker-compose-v2
   sudo usermod -aG docker $USER # Log out and back in to apply
   ```

2. **Initialize `.env` and Generate Secrets Automatically (Recommended)**:
   Run the included initialization script to create `.env` and automatically generate a secure `SECRET_KEY_BASE`, WebPush `VAPID` keys, and database passwords:
   ```bash
   ./bin/init-env
   ```
   *Then open `.env` to configure your `APP_DOMAIN` and `CONTACT_EMAIL` (see [[Environment Configuration]]).*

---

## Choose Your Compose Mode

Based on your infrastructure needs (identified in the [Decision Matrix](Installation.md#choosing-your-deployment-scenario)), select the appropriate Docker Compose execution mode.

### Scenario A: Standalone Docker (Standard Setup)
*Best for: A dedicated server running only a single `hroot` instance, where Docker handles SSL automatically on ports 80/443.*

Start the containers:

```bash
docker compose up -d --build
```

---

### Scenario B: Multi-Instance / Shared Proxy Setup
*Best for: Hosting multiple independent laboratories or multiple `hroot` instances (e.g. testing, staging, and production) on the same physical or virtual server.*

This setup routes multiple instances through a central reverse proxy (`nginxproxy/nginx-proxy`) with automated Let's Encrypt SSL certificates.

*   To start an instance connecting to a shared proxy:
    ```bash
    docker compose -p <project-name> -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d
    ```
*   **Full Guide & Multi-Lab Example**: For the complete architecture explanation, central proxy setup, and a step-by-step example running 3 parallel instances, see **[[Docker Multi-Instance Setup]]**.

---

### Scenario C: App-Only Setup (External Host-Nginx)
*Best for: Serving `hroot` behind an existing NGINX or Apache web server already running directly on the Linux host.*

Use this override to only start the application and database containers without the internal web server/proxy:

```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
```

---

## Running Initial Setup

After starting the containers for the first time, you must run the automated setup script to run database migrations and create the initial administrator account:

```bash
docker compose exec web bin/docker-setup
```

Follow the prompts in the terminal to set up the admin credentials.


