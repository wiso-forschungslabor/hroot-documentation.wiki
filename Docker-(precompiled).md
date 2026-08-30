This guide details the **Precompiled Zero-Touch Docker Deployment** for `hroot`. This is the recommended deployment method for standard production environments, academic laboratories, and universities that want a fast, reliable, and maintenance-free setup.

---

## 1. Overview & Key Advantages

In this mode, container images are pulled directly from the GitHub Container Registry (`ghcr.io/wiso-forschungslabor/hroot:latest`). App secrets (`SECRET_KEY_BASE`, WebPush VAPID keypairs, and internal database credentials) are generated automatically on the first container launch.

* **Key Advantages:**
  * **Instant Zero-Touch Start:** No time-consuming gem/asset compilation on your server, and no manual `.env` file editing required prior to launching containers.
  * **Full In-Browser Setup:** Database choice (internal Compose DB vs. external MySQL/MariaDB), schema migrations, SMTP/IMAP mail settings, and initial banking administrator account creation are completed directly through the Setup Wizard at `/setup`.
  * **One-Click In-App Updates:** Seamless version checks and automated updates directly in the Admin UI (`/admin/options/check`).

---

## 2. Prerequisites & Registry Authentication

1. **Install Docker and Docker Compose v2:**
   ```bash
   sudo apt update
   sudo apt install docker-compose-v2
   sudo usermod -aG docker $USER # Log out and back in to apply
   ```

2. **Registry Authentication (`ghcr.io`):**  
   `ghcr.io` is GitHub's built-in container registry (GitHub Container Registry). For private repositories, access to the Docker image is inherited directly from your GitHub repository permissions. To allow your server to pull private images, log in once using your GitHub username and a Personal Access Token:
   * On GitHub, create a Personal Access Token: **Settings $\rightarrow$ Developer settings $\rightarrow$ Personal access tokens $\rightarrow$ Tokens (classic)** with the scope **`read:packages`**.
   * On your server, run:
     ```bash
     docker login ghcr.io -u <github-username>
     ```
     When prompted for the password, paste your GitHub Personal Access Token.

---

## 3. Quickstart: Launch & In-Browser Setup

1. **Start the containers with your target domain and setup security token:**
   ```bash
   APP_DOMAIN=hroot.example.org HROOT_SETUP_TOKEN=your-secure-setup-token docker compose up -d
   ```
   *(Alternatively, create a minimal 2-line `.env` file containing `APP_DOMAIN` and `HROOT_SETUP_TOKEN`).*

2. **Open the Setup Wizard in your browser:**  
   Navigate to `https://hroot.example.org/setup` (or `http://localhost:3000/setup` for local test servers).

3. **Complete Configuration:**
   * Enter your `HROOT_SETUP_TOKEN` to unlock the assistant.
   * **Database:** Select internal Docker DB or external MySQL/MariaDB server, click *„Test Connection“*, and then *„Initialize DB“*.
   * **E-Mail & IMAP:** Enter `CONTACT_EMAIL` and SMTP server credentials, then verify using *„Send Test E-Mail“*.
   * **First Superuser:** Enter name, email, and password for your initial banking administrator.
   * Click **Finish initial setup** to save settings and sign in to `hroot`.

---

## 4. Choose Your Compose Mode

Based on your infrastructure needs (identified in the [[Installation]] Decision Matrix), choose the appropriate execution scenario:

### Scenario A: Standalone Docker (Standard Setup)
*Best for: A dedicated server running only a single `hroot` instance, where Docker handles SSL automatically on ports 80/443.*

```bash
docker compose up -d
```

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

## 5. In-App Updates (One-Click)

Administrators can check for updates and trigger system upgrades directly in the web application:
1. Navigate to **Admin $\rightarrow$ Options $\rightarrow$ System Check & Updates** (`/admin/options/check`).
2. Compare the installed Git commit with the latest release available on GitHub.
3. Click **Update System Now** to trigger an automated, fail-safe update cycle:
   * **1. Database Snapshot:** A safety dump of MySQL is saved prior to any changes.
   * **2. Fast Image Download:** The new Docker layer is downloaded from `ghcr.io`.
   * **3. Schema Migrations:** `rake db:migrate` runs in isolation.
   * **4. Health Check:** The container starts and readiness is polled for up to 180 seconds.
   * **5. Automated Rollback:** If any error occurs, the previous image and database state are restored.

*For a detailed comparison of all update methods (including CLI and source-build updates), see **[[Updating an existing installation]]**.*
