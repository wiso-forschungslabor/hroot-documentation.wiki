This guide details the setup and configuration of `hroot` using Docker and Docker Compose. This is the recommended approach for version 4.0+ as it isolates dependencies and simplifies updates.

---

## 1. Deployment Types & Options

Depending on your institutional requirements and infrastructure, you can deploy `hroot` using one of three primary deployment methods:

### 1.i. Precompiled Zero-Touch Docker Deployment (Standard & Recommended)
*Best for: Production environments, laboratories seeking fast, reliable zero-touch setup and updates without build overhead.*

In this standard mode, prebuilt and optimized container images are pulled directly from the GitHub Container Registry (`ghcr.io/wiso-forschungslabor/hroot:latest`). App secrets (`SECRET_KEY_BASE`, WebPush VAPID keypairs, and internal database passwords) are generated automatically on first container launch.

> [!NOTE]
> **Registry Authentication (`ghcr.io`):**  
> `ghcr.io` is GitHub's built-in container registry (GitHub Container Registry). For private repositories, access to the Docker image is inherited directly from your GitHub repository permissions. To allow your server to pull private images, log in once using your GitHub username and a Personal Access Token:
> 1. On GitHub, create a Personal Access Token: **Settings $\rightarrow$ Developer settings $\rightarrow$ Personal access tokens $\rightarrow$ Tokens (classic)** with the scope **`read:packages`**.
> 2. On your server, run:
>    ```bash
>    docker login ghcr.io -u <github-username>
>    ```
>    When prompted for the password, paste your GitHub Personal Access Token.

* **Key Advantages:**
  * **Instant Zero-Touch Start:** No gem/asset compilation, and no manual `.env` file editing required prior to launching containers.
  * **Full In-Browser Setup:** Database choice (internal Compose DB vs. external MySQL/MariaDB), schema migrations, SMTP/IMAP mail settings, and initial banking administrator account creation are completed directly through the Setup Wizard at `/setup`.
  * **One-Click In-App Updates:** Seamless version checks and updates directly in the Admin UI.
* **Execution:**
  1. Start the containers with your target domain and setup security token:
     ```bash
     APP_DOMAIN=hroot.example.org HROOT_SETUP_TOKEN=your-secure-setup-token docker compose up -d
     ```
     *(Or create a minimal 2-line `.env` containing `APP_DOMAIN` and `HROOT_SETUP_TOKEN`).*
  2. Open `https://hroot.example.org/setup` in your browser.
  3. Enter your `HROOT_SETUP_TOKEN` to unlock the Setup Assistant, test database connection, initialize schema, configure mail, and create your initial banking administrator account.

---

### 1.ii. Self-Compiled & Classic CLI-First Docker Deployment (Build from Source / Headless)
*Best for: Local development, active feature development, custom forks without CI/CD, or headless server provisioning (e.g. Ansible).*

In this mode, Docker compiles the application image directly on your server from the local source code and `Dockerfile`, and all environment variables are pre-configured in `.env` before container launch.

* **Key Advantages:**
  * Complete control over source code changes and build options.
  * Runs independently of any remote container registry.
* **Execution:**
  1. Clone the repository and navigate into the folder:
     ```bash
     git clone https://github.com/wiso-forschungslabor/hroot.git
     cd hroot
     ```
  2. Initialize the environment template and generate secure keys automatically:
     ```bash
     ./bin/init-env
     ```
  3. Open `.env` in an editor (e.g. `nano .env`) to pre-configure `APP_DOMAIN`, `DATABASE_*`, `SMTP_*`, and application features.
  4. Build and start containers:
     ```bash
     docker compose up -d --build
     ```
  5. Initialize the database schema and create the superuser via CLI:
     ```bash
     docker compose exec web bin/docker-setup
     ```

---

### 1.iii. Manual Bare-Metal Deployment (Legacy)
*Best for: Legacy servers or setups where Docker cannot be installed due to institutional constraints.*

If Docker is not available in your environment, `hroot` can be installed directly on the host operating system with Ruby, MySQL, and Phusion Passenger or Puma.

* For complete instructions on host package installation, Ruby configuration, and server setups, please see **[[Manual Deployment]]** and **[[Production server with Phusion Passenger]]**.

---

## 2. Prerequisites & Docker Installation

1. **Install Docker and Docker Compose v2:**
   ```bash
   sudo apt update
   sudo apt install docker-compose-v2
   sudo usermod -aG docker $USER # Log out and back in to apply
   ```

---

## 3. Choose Your Compose Mode

Based on your infrastructure needs (identified in the [Decision Matrix](Installation.md#choosing-your-deployment-scenario)), select the appropriate Docker Compose execution mode:

### Scenario A: Standalone Docker (Standard Setup)
*Best for: A dedicated server running only a single `hroot` instance, where Docker handles SSL automatically on ports 80/443.*

Start the containers:

```bash
docker compose up -d
```
*(Or add `--build` if using deployment type 1.ii).*

---

### Scenario B: Multi-Instance / Shared Proxy Setup
*Best for: Hosting multiple independent laboratories or multiple `hroot` instances (e.g. testing, staging, and production) on the same physical or virtual server.*

This setup routes multiple instances through a central reverse proxy (`nginxproxy/nginx-proxy`) with automated Let's Encrypt SSL certificates.

* To start an instance connecting to a shared proxy:
  ```bash
  docker compose -p <project-name> -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d
  ```
* **Full Guide & Multi-Lab Example**: For the complete architecture explanation, central proxy setup, and a step-by-step example running 3 parallel instances, see **[[Docker Multi-Instance Setup]]**.

---

### Scenario C: App-Only Setup (External Host-Nginx)
*Best for: Serving `hroot` behind an existing NGINX or Apache web server already running directly on the Linux host.*

Use this override to only start the application and database containers without the internal web server/proxy:

```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
```

---

### Scenario D: External Database
*Best for: Connecting `hroot` to an existing, centralized university MySQL/MariaDB server.*

```bash
docker compose -f docker-compose.yml -f docker/overrides/ext-db.yml up -d
```

---

## 4. Running Initial Setup & Automated Updates

### Initial Setup
After starting the containers for the first time, run the automated setup script to execute database migrations and create the initial administrator account:

```bash
docker compose exec web bin/docker-setup
```

### In-App Updates (One-Click)
Administrators can check for updates and trigger system upgrades directly in the web application:
1. Navigate to **Admin $\rightarrow$ Options $\rightarrow$ System Check & Updates** (`/admin/options/check`).
2. Compare the installed Git commit with the latest release available on GitHub.
3. Click **Update System Now** to trigger an automated, fail-safe update cycle:
   * **1. Database Snapshot:** A safety dump of MySQL is saved prior to any changes.
   * **2. Fast Image Download:** The new Docker layer is downloaded.
   * **3. Schema Migrations:** `rake db:migrate` runs in isolation.
   * **4. Health Check:** The container starts and readiness is polled for up to 180 seconds.
   * **5. Automated Rollback:** If any error occurs, the previous image and database state are restored.
