## Updating an existing installation

**Read this first: Before making changes or updates to a production system, always create a full backup of: a) your database (`mysqldump`) and b) your user uploads directory (`public/uploads` or `uploads/`).**

This guide covers:
1. **Routine Updates (Minor / Patch Updates, e.g. v4.0 to v4.1)**
2. **Ruby & Rails Version Upgrades**
3. **Updating Background Jobs & Cron (`whenever`)**
4. **Migrating from Manual (Bare Metal / Non-Docker) to Docker**
5. **Merging Code Updates for Custom Forks**

---

### 1. Routine Updates (e.g. from v4.0 to v4.1)

Follow these step-by-step instructions when updating an existing `hroot 4.x` installation to a newer release.

#### A. For Docker Deployments

1. **Create a quick database backup**:
   ```bash
   docker compose exec db mysqldump -u hroot -p${DATABASE_PASSWORD} ${DATABASE_NAME:-hroot_production} > backup_pre_update_$(date +%F).sql
   ```
2. **Pull the latest code**:
   ```bash
   git pull origin master  # or your target branch / tag (e.g. v4.1.0)
   ```
3. **Check for new environment variables**:
   Compare your `.env` with `.env.example` to see if new optional or required settings were introduced:
   ```bash
   diff -u .env .env.example
   ```
4. **Rebuild container images and start**:
   * *For Standard Standalone Setup*:
     ```bash
     docker compose up -d --build
     ```
   * *For Multi-Instance / Shared-Proxy Setup*:
     ```bash
     docker compose -p <project-name> -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d --build
     ```
5. **Run database migrations**:
   ```bash
   docker compose exec web bundle exec rake db:migrate RAILS_ENV=production
   ```
6. **Verify operation**:
   ```bash
   docker compose logs -f web cron
   ```

---

#### B. For Manual / Bare-Metal Deployments

1. **Create a full database backup**:
   ```bash
   mysqldump -u <db_user> -p <db_name> > backup_pre_update_$(date +%F).sql
   ```
2. **(Optional) Enable maintenance page**:
   ```bash
   RAILS_ENV=production bundle exec rake rack:turnout:down[reason="Scheduled Maintenance Update"]
   ```
3. **Pull the latest code**:
   ```bash
   git pull origin master  # or your target branch / tag
   ```
4. **Check for environment variable additions**:
   Compare your `.env` with `.env.example` and add newly introduced keys if needed:
   ```bash
   diff -u .env .env.example
   ```
5. **Check Ruby version**:
   Verify that your active Ruby version matches `.ruby-version` (e.g., `4.0.6`):
   ```bash
   ruby -v
   # If an upgrade is required: rbenv install 4.0.6 && rbenv global 4.0.6
   ```
6. **Install / Update Gems**:
   ```bash
   bundle install
   ```
7. **Run Database Migrations**:
   ```bash
   RAILS_ENV=production bundle exec rake db:migrate
   ```
8. **Recompile Web Assets**:
   ```bash
   RAILS_ENV=production bundle exec rake assets:clobber
   RAILS_ENV=production bundle exec rake assets:precompile
   ```
9. **Update Background Jobs in Crontab**:
   ```bash
   RAILS_ENV=production bundle exec whenever --update-crontab
   ```
10. **Restart Application / Web Server**:
    * *Phusion Passenger*:
      ```bash
      touch tmp/restart.txt
      ```
    * *Systemd / Apache / NGINX*:
      ```bash
      sudo systemctl restart apache2   # or nginx / puma / hroot
      ```
11. **Disable maintenance page**:
    ```bash
    RAILS_ENV=production bundle exec rake rack:turnout:up
    ```

---

### 2. Upgrading Ruby and Rails Framework

When upgrading across major milestone releases (e.g. upgrading to `hroot` v4.0+), you must upgrade Ruby to **`4.0.6`** (or the version specified in [`.ruby-version`](file:///.ruby-version)).

#### Option A: Docker
Docker manages the Ruby and Rails runtime automatically inside `docker/Dockerfile`. Rebuilding your containers (`docker compose up -d --build`) applies the updated runtime without host changes.

#### Option B: Manual Installation (using rbenv)
> [!NOTE]
> **Migrating from Legacy RVM:**  
> `hroot 4.0+` uses `rbenv` instead of RVM to avoid shell overrides and environment variable collisions (`GEM_HOME`/`GEM_PATH`). If your server still uses RVM, see the migration checklist in [[Ruby and rbenv]].

```bash
rbenv install 4.0.6
rbenv global 4.0.6
gem install bundler
bundle install
```


---

### 2. Updating Background Jobs & Cronjobs (`whenever`)

Starting with version 4.0, `hroot` includes several automated background jobs configured via `config/schedule.rb`:
- **Invitation Queue & Digests**: Processes scheduled email and SMS invitations every 5 minutes.
- **Survey Timeouts**: Automatically closes expired survey participations every 5 minutes.
- **Incoming Emails**: Checks IMAP inbox for replies from participants every 2 minutes.
- **Kimai Project & Time Sync**: Twice daily (4:00 and 16:00).
- **Staff Shift Notifications**: Daily at 18:00.
- **One-Year Inactivity Reminders**: Daily cleanup and warnings.

#### For Manual / Bare Metal Deployments:
You **must** update the server's crontab using the `whenever` gem so the new background jobs are registered:
```bash
RAILS_ENV=production bundle exec whenever --update-crontab
```
*To inspect the scheduled jobs without writing to crontab, run `whenever`.*

#### For Docker Deployments:
In Docker, background jobs are automatically executed by the dedicated `cron` container (`docker-compose.yml`). Rebuilding or restarting your containers applies the latest schedule automatically—no manual crontab edits are required on the host system.

---

### 3. Migrating from a Manual (Non-Docker) Installation to Docker

If your previous `hroot` version was installed directly on bare metal (e.g. Apache with Phusion Passenger, Nginx, or systemd) and you want to switch to the Docker-based deployment of hroot 4.0, follow this migration path:

#### Step 1: Create Full Backups
1. **Export your existing database**:
   ```bash
   mysqldump -u <db_user> -p <db_name> > ~/hroot_backup_$(date +%Y%m%d).sql
   ```
2. **Backup your uploads directory**:
   ```bash
   cp -r /path/to/old/hroot/public/uploads ~/hroot_uploads_backup
   ```

#### Step 2: Disable Old Host Services & Clear Host Crontab
To avoid conflicts (such as port collisions or duplicate cronjobs executing concurrently on the database):
1. **Clear old cronjobs**:
   ```bash
   cd /path/to/old/hroot
   RAILS_ENV=production bundle exec whenever --clear-crontab
   ```
2. **Stop & disable old web services** (Apache / Passenger / Nginx):
   ```bash
   sudo systemctl stop apache2   # or nginx / puma
   sudo systemctl disable apache2
   ```

#### Step 3: Install Docker & Docker Compose v2
Follow the [Prerequisites in Docker Deployment](Docker-Deployment.md):
```bash
sudo apt update
sudo apt install docker-compose-v2
sudo usermod -aG docker $USER
```

#### Step 4: Set Up the New Codebase & `.env`
1. Clone the repository into your target directory:
   ```bash
   git clone https://github.com/wiso-forschungslabor/hroot.git /srv/hroot
   cd /srv/hroot
   ```
2. Create your `.env` file from the template:
   ```bash
   cp .env.example .env
   ```
3. Transfer your settings from the old `config/environments/production.rb` and `config/database.yml` into `.env` (see [Environment Configuration](Environment-Configuration.md)):
   - Domain & Protocol (`APP_DOMAIN`, `APP_PROTOCOL`)
   - Mail settings (`CONTACT_EMAIL`, `SENDER_EMAIL`, `MAIL_DELIVERY_METHOD`, `SMTP_*`)
   - Secret key base (`SECRET_KEY_BASE` – you can generate a new one via `openssl rand -hex 64`)
   - Database credentials (`DATABASE_HOST`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `DATABASE_NAME`)

#### Step 5: Restore Database & Uploads
* **If using Docker's internal MySQL container (`DATABASE_HOST=db`):**
  1. Start the database container:
     ```bash
     docker compose up -d db
     ```
  2. Import your database backup:
     ```bash
     docker compose exec -T db mysql -u root -p${MYSQL_ROOT_PASSWORD} ${DATABASE_NAME} < ~/hroot_backup_*.sql
     ```
* **If keeping an external MySQL database server:**
  Ensure the database credentials and `DATABASE_HOST` in `.env` point to your database server.

* **Restore Uploads**:
  Copy the backed-up files into the `uploads/` directory of the new installation:
  ```bash
  cp -r ~/hroot_uploads_backup/* /srv/hroot/uploads/
  ```

#### Step 6: Build & Start Containers
```bash
docker compose up -d --build
```

#### Step 7: Run Database Migrations
Run pending migrations inside the running Rails container:
```bash
docker compose exec web bundle exec rake db:migrate RAILS_ENV=production
```

#### Step 8: Verify Operation
- Inspect the web logs: `docker compose logs -f web`
- Inspect background cron logs: `docker compose logs -f cron`
- Open your browser at `https://<APP_DOMAIN>` and test logging in as an administrator.

---

### 4. Merging Code Updates (For Custom Forks)

If you have made custom changes in your repository fork:
1. Ensure all local changes are committed:
   ```bash
   git status
   ```
2. Add upstream repository as a remote:
   ```bash
   git remote add upstream https://github.com/wiso-forschungslabor/hroot.git
   ```
3. Fetch and merge latest upstream updates:
   ```bash
   git fetch upstream
   git merge upstream/master
   ```
4. Resolve any merge conflicts, run tests, and execute `bundle install` followed by `RAILS_ENV=production bundle exec rake db:migrate`.




