This guide details how to migrate an existing HROOT v4.0.x Docker deployment running on a standard system-wide (rootful) Docker daemon to **Rootless Docker**.

---

## 1. Why Migrate to Rootless Docker?

In initial HROOT v4.0.x setups, administrators often added the host user to the system `docker` group (`usermod -aG docker`). While convenient, granting access to `/var/run/docker.sock` on a rootful Docker daemon is equivalent to granting passwordless host `root` access.

**Key Benefits of Rootless Docker:**
* **True Root-Free Isolation:** The Docker daemon (`dockerd`) and all containers run inside an unprivileged user namespace. If an application container or the Docker socket were compromised, the attacker cannot escalate to root on the server.
* **Safe In-App 1-Click Updates:** Restores full compatibility with HROOT's built-in 1-Click Update button in the Admin UI (`/admin/options/check`), communicating securely with the user-space socket without granting host root privileges.
* **Zero Downtime Risk / Zero Data Loss:** Since HROOT stores all persistent data (database, uploads, configuration) in directory volume mounts on the host, migrating takes less than 3 minutes and preserves all laboratory data.

---

## 2. Step-by-Step Migration Procedure

### Step 1: Create a Database Backup
Before making any changes, navigate to your HROOT directory (e.g. `~/hroot` or `/srv/hroot`) and create a fresh database dump:
```bash
cd ~/hroot
sudo docker compose exec db mysqldump -u hroot -p${DATABASE_PASSWORD} ${DATABASE_NAME:-hroot_production} > backup_pre_rootless_$(date +%F_%H%M).sql
```

### Step 2: Stop Existing Containers & Remove Docker Group Membership
1. Stop and tear down running containers:
   ```bash
   sudo docker compose down
   ```
2. Remove your service user from the `docker` group to eliminate the host security backdoor:
   ```bash
   sudo gpasswd -d $USER docker
   ```

---

### Step 3: One-Time System Preparation (Requires `sudo`)
Run these one-time commands as administrator to install rootless helper utilities, allow unprivileged binding to ports 80/443, and enable background process persistence:

```bash
# 1. Install user-namespace tools, session bus, and rootless extras (Ubuntu/Debian)
# Note: For Docker CE, install docker-ce-rootless-extras; for Ubuntu docker.io setups, see Step 4 below.
sudo apt update && sudo apt install -y uidmap slirp4netns dbus-user-session docker-ce-rootless-extras docker-compose-v2

# 2. Allow unprivileged ports for standard HTTP/HTTPS (< 1024)
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80
echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/50-rootless-docker.conf

# 3. Configure subuid and subgid (if not already present - ensure no duplicate entries!)
grep -q "^$USER:" /etc/subuid || echo "$USER:100000:65536" | sudo tee -a /etc/subuid
grep -q "^$USER:" /etc/subgid || echo "$USER:100000:65536" | sudo tee -a /etc/subgid

# 4. Load required iptables kernel modules and use legacy iptables (Debian/Ubuntu)
# Note: iptables-nft causes 'Could not fetch rule set generation id: Permission denied' in rootless mode
sudo modprobe ip_tables iptable_nat iptable_mangle iptable_raw
printf "ip_tables\niptable_nat\niptable_mangle\niptable_raw\n" | sudo tee /etc/modules-load.d/rootless-docker.conf
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

# 5. Enable linger so user services continue running after logout and on boot
sudo loginctl enable-linger $USER
```

---

### Step 4: Initialize and Start Rootless Docker (NO `sudo`)
Switch to (or remain logged in as) your unprivileged service user and start the rootless daemon:

```bash
# If dockerd-rootless-setuptool.sh is not found (command not found), install the rootless binaries in user space:
# curl -fsSL https://get.docker.com/rootless | sh
# export PATH=$HOME/bin:$PATH

# Initialize Docker in user space (~/.local/share/docker)
dockerd-rootless-setuptool.sh install

# Note: If the service fails to start with "iptables failed: ... Permission denied (you must be root)",
# configure RootlessKit to execute in the isolated network namespace:
mkdir -p ~/.config/systemd/user/docker.service.d
cat << 'EOF' > ~/.config/systemd/user/docker.service.d/override.conf
[Service]
Environment="DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS=false"
EOF
systemctl --user daemon-reload

# Enable and start user systemd service
systemctl --user enable --now docker

# Ensure your shell automatically connects to the Rootless Docker socket:
grep -q "DOCKER_HOST" ~/.bashrc || echo 'export DOCKER_HOST=unix:///run/user/$UID/docker.sock' >> ~/.bashrc
export DOCKER_HOST=unix:///run/user/$UID/docker.sock
```

Verify that Rootless Docker is active:
```bash
docker info --format '{{.SecurityOptions}}'
# Output should include: rootless
```

---

### Step 5: Fix Volume Permissions & Update `.env`
Because the previous installation was managed via rootful Docker, ensure your unprivileged user owns the data directories and configure the user-space socket:

1. **Adjust ownership of HROOT files:**
   ```bash
   sudo chown -R $USER:$USER ~/hroot
   ```
2. **Update `.env` configuration:**
   Open `.env` (e.g. `nano .env`) or append the user socket configuration:
   ```bash
   # Set the Docker socket to your user runtime directory:
   echo "DOCKER_SOCKET=/run/user/$(id -u)/docker.sock" >> .env
   
   # Ensure updater webhook URL is configured:
   echo "UPDATE_WEBHOOK_URL=http://updater:8080/v1/update" >> .env
   ```

---

### Step 6: Start HROOT Unprivileged
From this point forward, **never run `sudo docker` again**. Simply launch HROOT with your regular user account.

#### Option A: Using Pre-built GHCR Images (Standard)
```bash
# 1. Authenticate Rootless Docker with GitHub Container Registry (GHCR)
# Because the rootless daemon runs under your unprivileged user account, credentials
# previously stored for root (/root/.docker/config.json) are not shared. Re-authenticate here:
source .env 2>/dev/null || true
echo "$UPDATE_GITHUB_TOKEN" | docker login ghcr.io -u "$UPDATE_GITHUB_USER" --password-stdin
# (Alternatively: echo "<YOUR_PAT>" | docker login ghcr.io -u <YOUR_GITHUB_USER> --password-stdin)

# 2. Pull the latest image layers (or use ./bin/update)
docker compose pull

# 3. Start all services
docker compose up -d

# Verify startup logs
docker compose logs -f web
```

#### Option B: Building Images Locally (Self-Compiled / Custom Fork)
If you build container images directly from source (e.g. `docker-compose.build.yml` or local Dockerfile):
```bash
# 1. Build images in user space (no GHCR token required)
docker compose build

# 2. Start all services
docker compose up -d

# Verify startup logs
docker compose logs -f web
```

> [!TIP]
> **Troubleshooting `not found: not found` during `docker compose pull`:**  
> If pulling fails with `failed to copy: httpReadSeeker ... not found: not found`, GitHub Container Registry rejected access. This happens if the PAT in `.env` has expired or lacks the `read:packages` scope.  
> You can simply run HROOT's built-in update tool:
> ```bash
> ./bin/update
> # Or via one-liner:
> curl -fsSL https://raw.githubusercontent.com/wiso-forschungslabor/hroot-documentation/master/update.sh | bash
> ```
> It automatically tests your GitHub token, prompts for a new Classic PAT if expired, saves it in `.env`, and executes the pull safely.

---

## 3. Post-Migration Verification

1. **Verify Unprivileged Execution:**
   Check running processes on the host:
   ```bash
   ps aux | grep dockerd
   ```
   Notice that `dockerd` is now owned by your user (e.g. `hroot`), not `root`!
2. **Verify In-App 1-Click Update:**
   Log into your HROOT instance as an Administrator $\rightarrow$ Navigate to **Options** $\rightarrow$ **Check for Updates** (`/admin/options/check`).  
   The update button will now safely connect to the updater service via your user-space Docker socket!
