This guide details the **Self-Compiled & Classic CLI-First Docker Deployment** for `hroot`. This method is recommended when you want to modify the source code, add custom features/styling, build from custom Git forks, or perform automated headless server provisioning (e.g. via Ansible or scripts).

---

## 1. Overview & When to Choose Self-Compiled

In this mode, Docker compiles the application image directly on your server from the local source code and `Dockerfile`. All environment variables are pre-configured in `.env` before container launch.

* **When to Choose This Method:**
  * **Custom Code & Feature Modifications:** If your laboratory needs custom modifications in Rails controllers, views, or business logic, building from source compiles your local code directly into the container.
  * **Custom Corporate Design / Assets:** If you are adding institutional logos, custom CSS overrides, or localized templates directly into the source tree.
  * **Local Development & Testing:** Immediate local compilation of new branches or uncommitted changes without waiting for CI/CD pipelines.
  * **Headless / Automated Deployments:** If your IT infrastructure uses Ansible, Terraform, or Puppet to pre-populate `.env` files and provision containers automatically.

---

## 2. Prerequisites

1. **Install Docker and Docker Compose v2:**
   * **Option A: Rootless Docker (Recommended for maximum security):**
     Rootless Docker runs Docker Engine and containers entirely unprivileged inside a user namespace without root privileges.
     
     *1. One-time server preparation (requires `sudo` / system administrator):*
     ```bash
     sudo apt update && sudo apt install -y uidmap slirp4netns dbus-user-session docker.io docker-compose-v2
     sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80
     echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/50-rootless-docker.conf
     
     # Dedicated service user & linger (e.g. 'hroot')
     sudo adduser --disabled-password --gecos "" hroot
     sudo loginctl enable-linger hroot
     
     # Switch to service user (never compile or run containers as root!)
     sudo -u hroot -i
     ```
     
     *2. Start Docker daemon in user space (NO `sudo` / service user):*
     ```bash
     dockerd-rootless-setuptool.sh install
     systemctl --user enable --now docker
     ```
   * **Option B: Standard Docker Engine (Managed via sudo):**
     ```bash
     sudo apt update && sudo apt install -y docker.io docker-compose-v2
     ```
     > [!IMPORTANT]
     > **Security Best Practice:** Do **not** add your Linux user to the `docker` group (`sudo usermod -aG docker $USER`), as access to the Docker socket on a rootful daemon grants de-facto root privilege escalation on the host. Instead, run Docker deployment commands with `sudo docker compose` or use **Rootless Docker**.

2. **Clone the `hroot` Repository:**
   ```bash
   git clone https://github.com/wiso-forschungslabor/hroot.git
   cd hroot
   ```

---

## 3. Step-by-Step CLI Setup

### Step 1: Initialize `.env` and Generate Secrets
Run the included helper script to copy `.env.example` to `.env` and automatically generate cryptographic keys:
```bash
./bin/init-env
```
*This generates a secure `SECRET_KEY_BASE`, WebPush `VAPID` keypair, and randomized MySQL database passwords.*

### Step 2: Configure Environment Variables
Open `.env` in your preferred editor (e.g. `nano .env`) to customize your configuration:
* `APP_DOMAIN`: Your server hostname (e.g. `hroot.example.org` or `localhost`).
* `CONTACT_EMAIL`: Laboratory support/contact email address.
* `DATABASE_*`: Database credentials (if connecting to an external database).
* `SMTP_*`: Outgoing mail server configuration.
* *(See [[Environment Configuration]] for the complete variable catalog).*

### Step 3: Build & Start Containers
Compile the Docker image locally and start the services in background:
```bash
docker compose up -d --build
```
*(The `--build` flag ensures that your local source code, gems, and assets are freshly compiled into the image).*

### Step 4: Run Initial Database Setup & Create Administrator
Initialize the MySQL schema, load lookup tables, and create the initial banking administrator account via CLI:
```bash
docker compose exec web bin/docker-setup
```

---

## 4. Choose Your Compose Mode

Depending on your server architecture, you can apply Compose override files:

### Scenario A: Standalone Docker (Standard Setup)
```bash
docker compose up -d --build
```

### Scenario B: Multi-Instance / Shared Proxy Setup
```bash
docker compose -p <project-name> -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build
```
*(See **[[Docker Multi-Instance Setup]]** for central reverse proxy configuration).*

### Scenario C: App-Only Setup (External Host-Nginx)
```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d --build
```

### Scenario D: External Database
```bash
docker compose -f docker-compose.yml -f docker/overrides/ext-db.yml up -d --build
```

---

## 5. Recompiling After Code Changes

When you update or customize the code in your repository, recompile the container image:
```bash
# 1. Pull or edit your code changes
git pull

# 2. Rebuild and restart containers
docker compose up -d --build

# 3. Run any new database migrations if applicable
docker compose exec web bin/rails db:migrate
```

---

## 6. Server Reboot & Autostart Behavior

All services in `docker-compose.yml` are configured with `restart: unless-stopped`. 

* **Behavior on Host Reboot:**
  * When the Linux host reboots, systemd starts the Docker daemon (`docker.service`), which immediately restores all containers that were running prior to reboot.
  * If containers were manually stopped with `docker compose down` or `docker compose stop`, Docker keeps them stopped across reboots.
* **Service Management via systemd:**
  * To integrate the Compose stack into host-level service management, see the systemd unit setup detailed in **[[Docker (precompiled)]]** (`hroot.service`).

---

## 7. Next Steps

After initial launch and administrator creation, follow the **[[First steps after installation]]** checklist to configure participant pools, custom fields, notification templates, and finance settings in the Site Settings web UI.
