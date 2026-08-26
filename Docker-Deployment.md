
This guide details the setup and configuration of `hroot` using Docker and Docker Compose. This is the recommended approach for version 4.0+ as it isolates dependencies and simplifies updates.

##  Prerequisites

Ensure you have Docker and Docker Compose v2 installed on your system:

```bash
sudo apt update
sudo apt install docker-compose-v2
sudo usermod -aG docker $USER # Log out and back in to apply
```

---

## Choose Your Compose Mode

Based on your infrastructure needs (identified in the [Decision Matrix](Installation.md#choosing-your-deployment-scenario)), select the appropriate Docker Compose execution mode.

### Scenario A: Standalone Docker (Standard Setup)
*Best for: A dedicated server running only a single `hroot` instance, where Docker handles SSL automatically on ports 80/443.*

Make sure your `.env` file is configured (see [Environment Configuration](Environment-Configuration.md)), then start the containers:

```bash
docker compose up -d
```

---

### Scenario B: Multi-Instance / Shared Proxy Setup
*Best for: Hosting multiple independent laboratories or multiple `hroot` instances (e.g. testing, staging, and production) on the same physical or virtual server.*

#### Architecture Overview
In this architecture:
1. A **single central NGINX reverse proxy** and **Let's Encrypt companion** run on the host's ports `80` and `443`.
2. All containers communicate over a shared Docker bridge network named `proxy-network`.
3. Each `hroot` instance runs its own isolated application container (`web`) and scheduler (`cron`), connecting to `proxy-network`.
4. When an instance starts, the central proxy automatically detects its `VIRTUAL_HOST` and `LETSENCRYPT_HOST` from `.env`, generates NGINX routing rules, and provisions SSL certificates automatically.

---

### Scenario C: App-Only Setup (External Host-Nginx)
*Best for: Serving `hroot` behind an existing NGINX or Apache web server already running directly on the Linux host.*

Use this override to only start the application and database containers without the internal web server/proxy:

```bash
docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
```

---

## Example: Deploying 3 Parallel hroot Instances on One Server

The following walkthrough demonstrates how to run 3 completely isolated `hroot` instances side-by-side on a single server with automated SSL certificates:
- **Instance 1**: Economics Lab (`econ.lab.example.org`)
- **Instance 2**: Psychology Lab (`psych.lab.example.org`)
- **Instance 3**: Management Lab (`mgmt.lab.example.org`)

```
                          [ Internet Traffic (Port 80 / 443) ]
                                          │
                                          ▼
                       ┌─────────────────────────────────────┐
                       │ Central NGINX Proxy + ACME (SSL)    │
                       │ (Network: proxy-network)            │
                       └──────────────────┬──────────────────┘
                                          │
           ┌──────────────────────────────┼──────────────────────────────┐
           │                              │                              │
           ▼                              ▼                              ▼
┌─────────────────────┐        ┌─────────────────────┐        ┌─────────────────────┐
│ Instance 1: ECON    │        │ Instance 2: PSYCH   │        │ Instance 3: MGMT    │
│ Domain: econ.lab... │        │ Domain: psych.lab...│        │ Domain: mgmt.lab... │
│ DB: hroot_econ      │        │ DB: hroot_psych     │        │ DB: hroot_mgmt      │
│ (web + cron + db)   │        │ (web + cron + db)   │        │ (web + cron + db)   │
└─────────────────────┘        └─────────────────────┘        └─────────────────────┘
```

---

### Step 1: Create the Shared Docker Network
Create the external network once on the host:
```bash
docker network create proxy-network
```

---

### Step 2: Launch the Central Shared Proxy
1. Create a directory for the shared proxy:
   ```bash
   sudo mkdir -p /srv/hroot/shared-proxy
   cd /srv/hroot/shared-proxy
   ```
2. Place the shared proxy compose file here (from `docker/shared-proxy/docker-compose.yml`):
   ```bash
   curl -sSL https://raw.githubusercontent.com/wiso-forschungslabor/hroot/master/docker/shared-proxy/docker-compose.yml -o docker-compose.yml
   ```
3. Start the central proxy:
   ```bash
   docker compose up -d
   ```
*The proxy will now listen on ports 80 and 443 and automatically provision certificates for any container that connects to `proxy-network`.*

---

### Step 3: Set Up Directories for the 3 Instances
Organize separate directories for each instance on your server:
```bash
sudo mkdir -p /srv/hroot/instances/{econ,psych,mgmt}
```

Clone or copy the `hroot` codebase into each instance folder:
```bash
git clone https://github.com/wiso-forschungslabor/hroot.git /srv/hroot/instances/econ
git clone https://github.com/wiso-forschungslabor/hroot.git /srv/hroot/instances/psych
git clone https://github.com/wiso-forschungslabor/hroot.git /srv/hroot/instances/mgmt
```

---

### Step 4: Configure the `.env` File for Each Instance
Copy `.env.example` to `.env` in each instance directory. Make sure each instance has **unique domain, database name, and secret keys**:

| Configuration Variable | Instance 1 (`econ`) | Instance 2 (`psych`) | Instance 3 (`mgmt`) |
| :--- | :--- | :--- | :--- |
| **`APP_DOMAIN`** | `econ.lab.example.org` | `psych.lab.example.org` | `mgmt.lab.example.org` |
| **`CONTACT_EMAIL`** | `econ-support@example.org` | `psych-support@example.org`| `mgmt-support@example.org`|
| **`LETSENCRYPT_EMAIL`**| `admin@example.org` | `admin@example.org` | `admin@example.org` |
| **`DATABASE_NAME`** | `hroot_econ` | `hroot_psych` | `hroot_mgmt` |
| **`DATABASE_USERNAME`**| `hroot_econ` | `hroot_psych` | `hroot_mgmt` |
| **`DATABASE_PASSWORD`**| *(Secret Password 1)* | *(Secret Password 2)* | *(Secret Password 3)* |
| **`DB_PORT`** | `33061` *(Host port binding)*| `33062` | `33063` |
| **`APP_PORT`** | `3001` | `3002` | `3003` |
| **`SECRET_KEY_BASE`** | *(Unique 64-char Hex)* | *(Unique 64-char Hex)* | *(Unique 64-char Hex)* |

*(Tip: Generate unique secret keys for each instance with `openssl rand -hex 64` or `bundle exec rails secret`)*.

---

### Step 5: Start Each Instance
Start each instance using Docker Compose along with the `shared-proxy.yml` override:

```bash
# 1. Start Economics Lab
cd /srv/hroot/instances/econ
docker compose -p hroot-econ -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build

# 2. Start Psychology Lab
cd /srv/hroot/instances/psych
docker compose -p hroot-psych -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build

# 3. Start Management Lab
cd /srv/hroot/instances/mgmt
docker compose -p hroot-mgmt -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build
```

*Note: The `-p <project-name>` flag gives each instance a distinct namespace so that container and volume names do not collide.*

---

### Step 6: Initialize Databases and Admin Accounts
Run the automated initial setup for each instance:

```bash
# Instance 1
cd /srv/hroot/instances/econ
docker compose -p hroot-econ exec web bin/docker-setup

# Instance 2
cd /srv/hroot/instances/psych
docker compose -p hroot-psych exec web bin/docker-setup

# Instance 3
cd /srv/hroot/instances/mgmt
docker compose -p hroot-mgmt exec web bin/docker-setup
```

---

### Step 7: Managing and Updating Multi-Instance Deployments

#### View Status across Instances:
```bash
docker ps
```

#### View Logs for a Specific Instance:
```bash
cd /srv/hroot/instances/econ
docker compose -p hroot-econ logs -f web cron
```

#### Updating a Specific Instance:
```bash
cd /srv/hroot/instances/econ
git pull origin master
docker compose -p hroot-econ -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build
docker compose -p hroot-econ exec web bundle exec rake db:migrate RAILS_ENV=production
```

