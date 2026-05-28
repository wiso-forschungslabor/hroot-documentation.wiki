# Backup, Maintenance & Updates

This page covers routine administrative tasks, maintenance routines, and update procedures for `hroot`.

---

## 💾 Database Backup & Restoration (Docker)

### Backup Database
Execute this command on the host server to export a compressed SQL dump of the database:

```bash
docker compose exec db mysqldump -u hroot -p hroot_production > backup_$(date +%F).sql
```

### Restore Database
To restore a backup file to the database container:

```bash
cat backup.sql | docker compose exec -T db mysql -u hroot -p hroot_production
```

---

## 🔄 Update Procedures

Follow these steps to update an existing `hroot` installation to the latest version:

### Docker-based Instances
1.  **Pull code**:
    ```bash
    git pull
    ```
2.  **Rebuild & restart containers**:
    ```bash
    docker compose up -d --build
    ```
3.  **Run database migrations**:
    ```bash
    docker compose exec web bin/rails db:migrate
    ```

### Manual Installations
1.  **Pull code**:
    ```bash
    git pull
    ```
2.  **Install any new gems**:
    ```bash
    bundle install
    ```
3.  **Run migrations**:
    ```bash
    bin/rails db:migrate
    ```
4.  **Recompile Assets**:
    ```bash
    bin/rails assets:precompile
    ```
5.  **Restart server daemon** (e.g. Passenger or systemd service).

---

## 🛡️ IT Administration Checklist

If `hroot` is configured to send emails using a university address space (e.g., `@uni-hamburg.de`), the university IT department must configure:

1.  **Outbound Firewall Permission**: Ensure outbound traffic on port **25** (or alternative SMTP ports like 465/587) is allowed for the server's IP address.
2.  **SPF Record**: The server's public IP address must be added to the university domain's SPF record as an authorized mail sender to prevent messages from ending up in spam folders.
3.  **SMTP Relay Server (Recommended)**: Request a dedicated SMTP relay from your IT department to handle message signing and delivery centrally.
