This guide details the complete migration path for upgrading an existing, older `hroot` installation (v2.x / v3.x installed directly on bare-metal with Apache/Nginx, Phusion Passenger/Puma, RVM, and legacy settings in `config/environments/production.rb`) to the modern, containerized **hroot v4.0+ Docker architecture**.

---

## 1. Overview: What Changed in hroot v4.0?

| Area | Legacy hroot (v2.x / v3.x) | Modern hroot (v4.0+) |
| :--- | :--- | :--- |
| **Runtime & Hosting** | Direct on Linux host (Apache + Passenger, Puma, RVM) | **Docker & Docker Compose** (isolated containers) |
| **Configuration** | Hardcoded in `config/environments/production.rb` & `database.yml` | **Central `.env` environment variables** |
| **Secrets & Keys** | Hardcoded in files or `secrets.yml` | **Auto-generated `SECRET_KEY_BASE` & `VAPID` keys** |
| **Background Tasks** | Host crontab via manual `whenever --update-crontab` | **Automated `cron` container** in Docker Compose |
| **Ruby Version** | Legacy Ruby 2.7 / 3.0 / 3.2 via RVM | **Ruby 3.3 / 4.0** managed automatically inside container |
| **Update Process** | Manual 10-step CLI procedure on host OS | **1-Click Auto-Update** or `docker compose pull` |

---

## 2. Pre-Migration Checklist

Before starting the migration, ensure you have:
1. Root or `sudo` access to your server.
2. Sufficient disk space for database dumps and Docker images (~5–10 GB recommended).
3. Maintenance window scheduled for your research laboratory.

---

## 3. Step-by-Step Migration Procedure

### Step 1: Create Full Backups of Existing Data

1. **Export the MySQL Database:**
   ```bash
   mysqldump -u <db_user> -p --single-transaction --routines --triggers <db_name> > ~/hroot_legacy_backup_$(date +%Y%m%d_%H%M).sql
   ```
2. **Back Up Uploaded Files (Participant Documents, Attachments):**
   ```bash
   cp -r /path/to/old/hroot/public/uploads ~/hroot_uploads_backup
   ```

---

### Step 2: Deactivate Old Host Services & Clear Host Crontab

To prevent background tasks from executing twice or ports (80/443/3000) colliding with Docker:

1. **Clear Legacy Host Crontab:**
   ```bash
   cd /path/to/old/hroot
   RAILS_ENV=production bundle exec whenever --clear-crontab
   ```
2. **Stop and Disable Old Web Services:**
   * *If using Apache / Passenger:*
     ```bash
     sudo systemctl stop apache2
     sudo systemctl disable apache2
     ```
   * *If using NGINX / Puma / Systemd service:*
     ```bash
     sudo systemctl stop hroot nginx
     sudo systemctl disable hroot nginx
     ```

---

### Step 3: Install Docker and Docker Compose v2

On your Ubuntu/Debian server:
```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
sudo usermod -aG docker $USER
# Log out and back in to apply group changes
```

---

### Step 4: Set Up New hroot 4.0 Directory & Extract Configuration to `.env`

1. **Clone the modern hroot repository:**
   ```bash
   git clone https://github.com/wiso-forschungslabor/hroot.git /srv/hroot
   cd /srv/hroot
   ```

2. **Initialize the `.env` configuration file:**
   ```bash
   ./bin/init-env
   ```
   *This automatically generates secure keys for `SECRET_KEY_BASE`, WebPush `VAPID` keypairs, and database passwords.*

3. **Migrate Settings from Old `production.rb` into `.env`:**  
   Open `/path/to/old/hroot/config/environments/production.rb` and copy your laboratory settings into `/srv/hroot/.env`:

   | Old Setting in `production.rb` | New Variable in `.env` | Example |
   | :--- | :--- | :--- |
   | `config.action_mailer.default_url_options = { host: '...' }` | `APP_DOMAIN` | `APP_DOMAIN=hroot.uni-hamburg.de` |
   | `config.action_mailer.smtp_settings = { address: '...' }` | `SMTP_ADDRESS` | `SMTP_ADDRESS=mail.uni-hamburg.de` |
   | `config.action_mailer.smtp_settings = { port: ... }` | `SMTP_PORT` | `SMTP_PORT=587` |
   | `config.action_mailer.smtp_settings = { user_name: '...' }` | `SMTP_USER_NAME` | `SMTP_USER_NAME=hroot-mailer` |
   | `config.action_mailer.smtp_settings = { password: '...' }` | `SMTP_PASSWORD` | `SMTP_PASSWORD=secret` |
   | `HROOT_SETTINGS[:contact_email]` | `CONTACT_EMAIL` | `CONTACT_EMAIL=labor@uni-hamburg.de` |
   | `HROOT_SETTINGS[:sender_email]` | `SENDER_EMAIL` | `SENDER_EMAIL=noreply@uni-hamburg.de` |
   | `HROOT_SETTINGS[:log_email]` | `LOG_EMAIL` | `LOG_EMAIL=admin@uni-hamburg.de` |

4. **Migrate Database Configuration from Old `config/database.yml`:**
   * If keeping an **external database server**: set `DATABASE_HOST`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, and `DATABASE_NAME` in `.env` to match your external database server.
   * If switching to **Docker's internal MySQL container**: keep `DATABASE_HOST=db` (default).

---

### Step 5: Restore Database & User Uploads

#### A. If Using Docker's Internal MySQL Container (`DATABASE_HOST=db`):
1. Start only the database container:
   ```bash
   docker compose up -d db
   ```
2. Wait 10 seconds, then import your legacy database dump:
   ```bash
   docker compose exec -T db mysql -u root -p${MYSQL_ROOT_PASSWORD} ${DATABASE_NAME:-hroot_production} < ~/hroot_legacy_backup_*.sql
   ```

#### B. If Using an External Database Server:
Ensure the database user has rights to execute migrations (`ALTER TABLE`, `CREATE TABLE`, `ADD COLUMN`).

#### C. Restore User Uploads:
Copy the legacy uploads folder into the new Docker storage volume directory:
```bash
cp -r ~/hroot_uploads_backup/* /srv/hroot/uploads/
```

---

### Step 6: Start Containers & Run Database Migrations to v4.0

1. **Launch the Docker containers:**
   * *For Standard Precompiled Image (Recommended):*
     ```bash
     docker compose up -d
     ```
   * *For Self-Compiled Build from Source:*
     ```bash
     docker compose up -d --build
     ```

2. **Execute Database Migrations to apply v4.0 Schema Updates:**
   ```bash
   docker compose exec web bin/rails db:migrate
   ```
   *This updates table structures, creates survey completion links, web push subscriptions, staff roles, and new custom field types.*

3. **Verify Background Task Container:**
   ```bash
   docker compose logs -f cron
   ```
   *Verify that cron jobs (queue processing, digest emails, IMAP checks) are running.*

---

### Step 7: Post-Migration Verification

1. **Open your browser at `https://<APP_DOMAIN>`** and verify that SSL is working.
2. Sign in with an existing administrator account.
3. Check **Admin $\rightarrow$ Options $\rightarrow$ System Check & Updates** (`/admin/options/check`) to verify environment status and version alignment.
4. Send a test email from the admin options page.
5. Create a test experiment session to verify calendar integration and participant workflows.
