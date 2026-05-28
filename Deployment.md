# HROOT Deployment & Management Guide

This guide describes the installation, management, and update procedures for `hroot`.

## 🛠 Prerequisites

### Hardware Requirements
*   **Memory**: At least 2GB RAM for Docker installations. More resources are required for larger instances with many users.
*   **Storage**: 
    *   Base installation: ~8GB (Docker) / ~3GB (Manual).
    *   Data storage: If you store verification documents or experiment data, plan for more space (e.g., 40GB+).

### Network Requirements
Ensure the following DNS entries and firewall rules are active:

*   **Inbound**:
    *   Ports **80 / 443** (HTTP/HTTPS) must be open to the public.
*   **Outbound**:
    *   Port **25** (SMTP): Required for sending emails via university servers (alternatively ports 465/587).
    *   Ports **80 / 443**: Required for updates (`apt update`, `bundle install`) and SSL certificate retrieval (Let's Encrypt).
*   **DNS Management**:
    *   **A-Record**: The domain (e.g., `hroot.example.com`) must point to the server's IP.
    *   **SPF-Record**: The server's IP must be listed in the domain's SPF record as an authorized sender to prevent emails from being marked as spam.
    *   **DKIM-Record**: (Optional) Recommended to further improve email deliverability.

---

## 🏗 Choosing Your Deployment Scenario

| Scenario                    | Method                                                                   | Main Advantage                                         |
| :-------------------------- | :----------------------------------------------------------------------- | :----------------------------------------------------- |
| **Standard Setup**          | [Docker Standalone](#1-option-a-docker-deployment-recommended)           | Fastest setup, everything isolated and pre-configured. |
| **Multiple Labs/Instances** | [Docker Shared Proxy](#multi-instance-setup-multiple-labs-on-one-server) | Central SSL management for all instances.              |
| **External Database**       | [Docker App-only + Ext-DB](#external-database-server-with-docker)        | Integration with managed database clusters.            |
| **Existing Webserver**      | [Docker App-only + Host-Nginx](#operation-via-external-host-nginx)       | Best integration into existing IT infrastructure.      |
| **No Docker available**     | [Manual Installation](#2-option-b-manual-deployment-without-docker)      | Full control over OS packages and services.            |

---

## 1. Option A: Docker Deployment (Recommended)

### 1.1 Install Docker
```bash
sudo apt update
sudo apt install docker-compose-v2
sudo usermod -aG docker $USER # Log out and back in to apply
```

### 1.2 Configure Environment
Copy the template: `cp .env.example .env` and adjust the values. See [Initial Configuration](#3-initial-configuration) for details.

### 1.3 Start Containers
Choose the command based on your scenario. Execute from the directory containing the `.env` file.

**A: Single Instance (Standard)**
```bash
docker compose up -d
```

**B: Multi-Instance (Shared Proxy)**
*Use this if you want to connect hroot to a central SSL-Proxy.*
```bash
docker compose -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d
```

**C: App & DB only (External Proxy)**
*Use this if you serve hroot via an existing Nginx on your Linux host.*
```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
```

### 1.4 Run Setup
After starting the containers, run the automatic setup (migrations + admin creation):
```bash
docker compose exec web bin/docker-setup
```

---

## 2. Option B: Manual Deployment (Without Docker)

### System Requirements
Install dependencies (example for Ubuntu/Debian):
```bash
sudo apt install build-essential pkg-config libmysqlclient-dev libvips42 git curl
```
*   **Ruby**: Version 3.3.6 (Installation via RVM recommended).
*   **Database**: MySQL 8.0 or MariaDB.

### Setup
1. **Ruby & Gems**:
   ```bash
   rvm install 3.3.6 --with-jemalloc
   bundle install
   ```
2. **Database & Secrets**:
   - Copy `.env.example` to `.env` and fill in the values.
   - **Important**: If you are using a local MySQL/MariaDB instance (not within Docker), you must manually create the database user first. Log in to your MySQL/MariaDB console and run:
     ```sql
     CREATE DATABASE hroot_production;
     CREATE USER 'hroot'@'localhost' IDENTIFIED BY 'your_password';
     GRANT ALL PRIVILEGES ON hroot_production.* TO 'hroot'@'localhost';
     FLUSH PRIVILEGES;
     ```
   - Ensure `RAILS_MASTER_KEY` is set in `.env`.
   ```bash
   bin/rails db:migrate
   ```
3. **Assets & Cron**:
   ```bash
   bin/rails assets:precompile
   whenever -w
   ```
4. **Permissions**:
   ```bash
   chmod -R 755 storage log tmp uploads
   ```

---

## 3. Initial Configuration

### Secrets & Keys
Starting with version 4.0, hroot has simplified secret management by moving away from encrypted credentials to a pure environment-based approach.

1.  **SECRET_KEY_BASE**: This is the most important key. It is used to sign and encrypt session cookies. 
    - **How to get it**: Generate a new one by running `bundle exec rails secret` (or `docker compose run --rm web bundle exec rails secret`).
    - **Where to put it**: Copy the resulting string into your `.env` file under `SECRET_KEY_BASE`.
    - **Why?**: Previously, this was stored in `config/secrets.yml` or `config/credentials.yml.enc`. By moving it to `.env`, you avoid managing separate master keys and keep your deployment configuration centralized.

### Web Push Notifications (VAPID)
To enable browser notifications, generate keys:
```bash
docker compose exec web bundle exec rails runner "puts WebPush.generate_key"
```
Copy `public_key` and `private_key` to your `.env`.

---

## 4. Update to v4.0: Migration to Environment Variables

Starting with version 4.0 (Hamburg Development 2502), hroot configuration has moved from hardcoded values in `production.rb` to the `.env` file.

### Why this change?
*   **Clean Updates**: No more merge conflicts in `production.rb` after a `git pull`.
*   **Portability**: The codebase remains neutral and can be used across different labs without modification.

### What you need to do:
Check your current `production.rb` and move your custom settings to `.env`. The `production.rb` now uses defaults that are overridden by your `.env` values.

| Variable in `.env`         | Corresponding value in `production.rb` |
| :------------------------- | :------------------------------------- |
| `APP_DOMAIN`               | `domain` (e.g., hroot.example.com)     |
| `APP_PROTOCOL`             | `protocol` (e.g., https)               |
| `CONTACT_EMAIL`            | `config.hroot_contact_email`           |
| `SENDER_EMAIL`             | `config.hroot_sender_email`            |
| `LOG_EMAIL`                | `config.hroot_log_email`               |
| `SHIBBOLETH_IDP_ENTITY_ID` | `config.x.shibboleth_idp_entity_id`    |
| `SHIBBOLETH_CERT_PATH`     | `config.x.shibboleth_cert_path`        |
| `HCAPTCHA_SITE_KEY`        | `config.x.hcaptcha_site_key`           |

---

## 5. SMS Gateway Setup (sms-gate.app)

Optional: Install a local gateway to send SMS via Android devices using the direct API integration.

### Docker Installation (Recommended)
The gateway is included as an optional service in the main `docker-compose.yml`.
1. **Configure**: Edit `docker/sms-gateway/config.yml`.
2. **Start**: `docker compose up -d sms-gateway sms-gateway-worker`

### Manual Installation
1. **Download**: Get the latest binary from [sms-gate.app GitHub](https://github.com/android-sms-gateway/server/releases).
2. **Setup**: Create a `config.yml` and a systemd service (see `docs/sms-gateway.md` for templates).

---

## 6. Backup, Restore & Maintenance

### Database Backup (Docker)
```bash
docker compose exec db mysqldump -u hroot -p hroot_production > backup_$(date +%F).sql
```

### Database Restore (Docker)
```bash
cat backup.sql | docker compose exec -T db mysql -u hroot -p hroot_production
```

### Updates
1.  **Pull code**: `git pull`
2.  **Build & Restart**: `docker compose up -d --build`
3.  **Migrate**: `docker compose exec web bin/rails db:migrate`

---

## 🛡️ IT Administration Checklist
If hroot sends emails using a university address (e.g., `@uni-hamburg.de`), the IT department must:
1.  **Open Port 25 (outbound)** for the server's IP.
2.  **Add SPF Record**: List the server's IP as an authorized sender for the domain.
3.  **Recommended**: Request a central **SMTP Relay** from your IT and configure hroot to use it.
