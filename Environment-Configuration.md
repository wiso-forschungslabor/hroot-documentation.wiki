# Environment Configuration & Variables

Starting with version 4.0, `hroot` uses a unified environment-based configuration system. All site customizations, secrets, database settings, and third-party integrations are defined in a `.env` file rather than hardcoded configuration files.

---

## 🔑 Key Secrets

### 1. Application Secret (SECRET_KEY_BASE)
This key is used to sign and encrypt session cookies. 
*   **Generate Key**:
    *   *Docker*: `docker compose run --rm web bundle exec rails secret`
    *   *Manual*: `bundle exec rails secret`
*   **Configuration**: Paste the generated 64-character hex string into your `.env` under `SECRET_KEY_BASE`.

### 2. Web Push Notifications (VAPID) Keys
To enable browser push notifications, you must generate a VAPID keypair:
*   **Generate Keys**:
    *   *Docker*: `docker compose exec web bundle exec rails runner "puts WebPush.generate_key"`
    *   *Manual*: `bundle exec rails runner "puts WebPush.generate_key"`
*   **Configuration**: Copy the generated `public_key` and `private_key` from the command output into your `.env` file under `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`.

---

## 🔄 Upgrading to v4.0 (Hamburg Development 2502)

If you are upgrading an older instance of `hroot` (v3.x or earlier), your existing settings were likely hardcoded in `config/environments/production.rb` or `config/secrets.yml`. 

You must move these settings into your new `.env` file. The modern `production.rb` uses system defaults that are overridden by your `.env` values automatically.

### Configuration Variable Mapping

| Environment Variable in `.env` | Legacy Option in `production.rb` / config files | Description |
| :----------------------------- | :---------------------------------------------- | :---------- |
| `APP_DOMAIN`                   | `domain`                                        | The domain of your instance (e.g., `hroot.example.com`). |
| `APP_PROTOCOL`                 | `protocol`                                      | Set to `https` (recommended) or `http`. |
| `CONTACT_EMAIL`                | `config.hroot_contact_email`                    | Email address shown to users for support requests. |
| `SENDER_EMAIL`                 | `config.hroot_sender_email`                     | Outbound mail sender address. |
| `LOG_EMAIL`                    | `config.hroot_log_email`                        | Destination for system exceptions and alert logs. |
| `SHIBBOLETH_IDP_ENTITY_ID`     | `config.x.shibboleth_idp_entity_id`             | Entity ID of your Shibboleth Identity Provider. |
| `SHIBBOLETH_CERT_PATH`         | `config.x.shibboleth_cert_path`                 | Path to the SP certificate file. |
| `HCAPTCHA_SITE_KEY`            | `config.x.hcaptcha_site_key`                    | hCaptcha key to prevent spam registration. |
