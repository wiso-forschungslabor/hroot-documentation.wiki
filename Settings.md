This page describes all available settings and configurations in `hroot` for both administrators (via the web interface under the **Site Settings / Website-Einstellungen** menu) and developers/sysadmins (via configuration files).

*   [1. Where to Configure: UI vs. Config Files](#1-where-to-configure-ui-vs-config-files)
*   [2. UI-Based Configuration Pages](#2-ui-based-configuration-pages)
    *   [2.1. General / Options (Optionen)](#21-general--options-optionen)
    *   [2.2. Locations & Buildings (Räume & Gebäude)](#22-locations--buildings-raeume--gebaeude)
    *   [2.3. Subject of Study / Courses (Studienfächer)](#23-subject-of-study--courses-studienfaecher)
    *   [2.4. Custom Field Definitions (Eigene Profilfelder)](#24-custom-field-definitions-eigene-profilfelder)
    *   [2.5. Participant Pools (Teilnehmerpools)](#25-participant-pools-teilnehmerpools)
    *   [2.6. Payment Types (Auszahlungsarten)](#26-payment-types-auszahlungsarten)
    *   [2.7. Payout Requests (Auszahlungsanträge)](#27-payout-requests-auszahlungsantraege)
    *   [2.8. Blacklist (Schwarze Liste)](#28-blacklist-schwarze-liste)
    *   [2.9. Default Email Texts (E-Mail-Vorlagen)](#29-default-email-texts-e-mail-vorlagen)
    *   [2.10. Public Texts & Agreements (Texte)](#210-public-texts--agreements-texte)
    *   [2.11. Privacy Policy (Datenschutzerklärung)](#211-privacy-policy-datenschutzerklaerung)
    *   [2.12. Translations & Languages (Sprachen & Übersetzungen)](#212-translations--languages-sprachen--uebersetzungen)
    *   [2.13. Duplicate Accounts (Doubletten-Prüfung)](#213-duplicate-accounts-doubletten-pruefung)
    *   [2.14. System Check & Audit Logs (Systemüberprüfung)](#214-system-check--audit-logs-systemueberpruefung)
    *   [2.15. Feature Switches (Systemmodule aktivieren)](#215-feature-switches-systemmodule-aktivieren)
    *   [2.16. Two-Factor Authentication (2FA) for Admins](#216-two-factor-authentication-2fa-for-admins)
    *   [2.17. Kimai Connection (Kimai-Synchronisation)](#217-kimai-connection-kimai-synchronisation)
    *   [2.18. Finance Settings (Finanzen-Optionen)](#218-finance-settings-finanzen-optionen)
    *   [2.19. Procedure Templates (Ablaufvorlagen)](#219-procedure-templates-ablaufvorlagen)
    *   [2.20. Export Profiles (Exportprofile)](#220-export-profiles-exportprofile)
    *   [2.21. Calendar ICS Templates (Kalendervorlagen)](#221-calendar-ics-templates-kalendervorlagen)
    *   [2.22. Project Templates (Projektschablonen)](#222-project-templates-projektschablonen)
    *   [2.23. Shift Plan (Schichtplan-Optionen)](#223-shift-plan-schichtplan-optionen)
*   [3. Server Configuration: .env vs. production.rb](#3-server-configuration-env-vs-productionrb)
    *   [3.1. Environment Variables (.env file)](#31-environment-variables-env-file)
    *   [3.2. Ruby Environment Configuration (production.rb)](#32-ruby-environment-configuration-productionrb)

---

## 1. Where to Configure: UI vs. Config Files

`hroot` splits settings into two categories:
*   **System/Infrastructure Configs:** Located in environment configuration files (e.g., `config/environments/production.rb` or `.env` file). These require a server restart to take effect.
*   **Operational & Site Settings:** Configured directly via the web UI under **Site Settings (Website-Einstellungen)** in the admin menu. These take effect immediately.

---

## 2. UI-Based Configuration Pages

Administrators with `admin` or `banking_admin` roles can access the settings tabs at `/options` (or via the **Site Settings** link in the side navigation menu).

### 2.1. General / Options (Optionen)
This is the root tab of the configuration interface. It houses essential operational indicators and default rules:
- **Status of Cron Jobs**: Displays the health status of system background runners.
  - *Invitation Mailing*: Sends queued experiment invitations to participants.
  - *Mail Queue*: Dispatches outbound newsletter/bulk messages.
  - *Session Reminders*: Dispatches automatic reminders before sessions start.
  - *Health Logic*: If a job has run within the last 10 minutes, its indicator lights up green. If not, it turns red, signaling a failure in the server's crontab scheduling.
- **Default Privileges (Standardrechte für Experimentatoren)**: Allows setting default access levels for newly created experimenter accounts. Whenever a new researcher is added to an experiment, they are automatically granted the selected checkbox rights (such as editing experiments, viewing participant lists, downloading reports, or contacting participants). These defaults can be overridden individually per experiment.

### 2.2. Locations & Buildings (Räume & Gebäude)
Manages the physical laboratories and buildings where sessions are conducted:
- **Buildings (Gebäude)**: Group rooms under physical addresses. Fields include *Name* and full address (*Street, ZIP, City*). This data is injected into email placeholders like `#location_building`.
- **Locations (Räume/Standorte)**: Represents specific rooms. Configuration fields:
  - *Short Name*: Displayed in calendar views and session summaries.
  - *Building Association*: Links the room to a address.
  - *Description*: Directions or laboratory rules (shown to participants during registration).
  - *Active checkbox*: Inactive rooms cannot be chosen for new sessions but remain in the database for historical statistics.

### 2.3. Subject of Study / Courses (Studienfächer)
Maintains the database list of eligible academic majors and study subjects:
- **Management**: Admins can add, rename, or delete entries (e.g., Economics, Psychology, Medicine).
- **Behavior**: These entries appear in a dropdown during the participant self-registration. They are critical for filtering target demographics during experiment recruitment (e.g., selecting only students studying business administration).

### 2.4. Custom Field Definitions (Eigene Profilfelder)
Extends the participant profile database with custom, lab-specific questions:
- **Fields**: Define handwritten parameters such as handedness, native language, vision impairments, or smoking habits.
- **Types**: Supports text inputs, checkboxes, text areas, and select/dropdown lists.
- **Rules**: You can mark fields as mandatory (required to register) or optional. Custom fields are automatically integrated into the participant filter dashboard.

### 2.5. Participant Pools (Teilnehmerpools)
Manages separate databases (subject pools) within the same hroot installation:
- **Management**: Allows segmenting cohorts (e.g., student pool, general public pool, online survey pool).
- **Verification Modes**: Determines if a pool requires automated matriculation checks, manual document verification, or Shibboleth authentication. Detailed settings can be found in the [[Pools Management]] documentation page.

### 2.6. Payment Types (Auszahlungsarten)
Configures compensation methods for study participation:
- **Currencies**: Map symbols (e.g. €, $, £, or VP-credits) to compensation workflows.
- **Properties**: Set rounding parameters, tax identifiers, and determine if bank account information is required for the payment type.
- **Voucher Pools**: Connects payment types to automated codes (like Amazon vouchers) that are auto-assigned to participants.

### 2.7. Payout Requests (Auszahlungsanträge)
Manages cashless transactions:
- **Overview**: A ledger listing all participant payout requests submitted from their dashboards.
- **Actions**: Admins can approve, reject, or mark requests as paid, and export bulk files for execution.

### 2.8. Blacklist (Schwarze Liste)
Defines spam prevention and security rules:
- **IP Filters**: Block registrations originating from specific IP subnets.
- **Email Domain Bans**: Ban temporary or trash email providers.
- **Direct Block**: Block specific user accounts manually from registering.

### 2.9. Default Email Texts (E-Mail-Vorlagen)
Maintains system-wide boilerplate templates. Newly created experiments copy these templates on startup:
- **Available Templates**:
  - *Invitation Email*: Standard template for inviting pool members.
  - *Confirmation Email*: Sent immediately after session registration.
  - *Reminder Email*: Dispatched prior to session start.
  - *Documentation Reminder*: Alerts researchers if session participation is not logged.
  - *Waiting List Promotion*: Notifies waitlist users when they receive a regular seat.

### 2.10. Public Texts & Agreements (Texte)
Stores markdown and HTML templates for public and user-facing landing pages:
- **Terms and Conditions**: Legal agreement displayed during signup.
- **Welcome Text**: Message shown on the participant's dashboard home.
- **Start Page Text**: The main landing page description. You can embed call-to-action buttons like:
  `<a class="btn btn-primary btn-large" href="/register">Register now</a>`

### 2.11. Privacy Policy (Datenschutzerklärung)
Configures the legal privacy statements. Must be localized in German and English, and is linked in both the registration form and the public footer.

### 2.12. Translations & Languages (Sprachen & Übersetzungen)
Manages interface localization dynamically:
- **Live-Edit Mode**: Turning this on displays edit icons (pencils) throughout the UI. Clicking a pencil opens a modal where you can edit the translation key. Saves can be stored as *Database Overrides* (instant effect, no file change) or written directly to the codebase's `.yml` files.
- **Languages List**: Toggle which languages are active in the language switcher.
- **Add Language**: Define a new locale code (e.g., `it`) and select a base language to copy all keys from.

### 2.13. Duplicate Accounts (Doubletten-Prüfung)
Runs scanning algorithms to identify potential multi-accounting users. See [[Finding duplicate users]] for detail.

### 2.14. System Check & Audit Logs (Systemüberprüfung)
System health and security audit tab:
- **Health Check**: Validates directory permissions, database migrations, and mail delivery status.
- **Audit Logs**: A global revision tracker (powered by `paper_trail`). Tracks changes made to experiments, user profiles, payments, settings, and sessions. Logs include the timestamp, the actor (who made the change), the action type (create, update, destroy), and a detailed diff of changes.

### 2.15. Feature Switches (Systemmodule aktivieren)
Global switches to toggle features on or off system-wide:
- *Two-Factor Authentication (2FA)*: Enables administrative multi-factor login.
- *Kimai Integration*: Enables syncing timesheets and expenses.
- *Staff Tasks & Availabilities*: Activates internal scheduling.
- *Usability Status (V-Status)*: Enables marking participant data scientific usability.
- *Cash Registers*: Enables petty cash modules.
- *Banking & Advances*: Activates SEPA exports and cash advance logs.
- *Matriculation Verification*: Enables student enrollment document uploads.

### 2.16. Two-Factor Authentication (2FA) for Admins
When administrative 2FA is active:
- All users with admin/staff roles must set up a TOTP authenticator (Google Authenticator, Bitwarden) before accessing settings.
- **Device Trust**: Admins can check "Trust this device" during login to bypass 2FA prompts on that specific browser for **90 days**.
- **Reset**: Administrators can clear the 2FA secret of locked-out users via the user details form.

### 2.17. Kimai Connection (Kimai-Synchronisation)
Configures host credentials and connection variables for the Kimai time-tracking system. Detailed routing can be found in the [[Kimai Integration]] page.

### 2.18. Finance Settings (Finanzen-Optionen)
Defines variables for financial calculations:
- Configure default cash register currency symbols.
- Define petty cash denominations (counts for specific bills, coins, and rolls).
- Set transaction baseline dates.

### 2.19. Procedure Templates (Ablaufvorlagen)
Create and manage workflow templates. These templates contain step-by-step checklists for experimental procedures that can be attached to experiments.

### 2.20. Export Profiles (Exportprofile)
Allows creating customized participant data export structures. Administrators choose which columns (e.g. Email, IBAN, Custom Fields) should be included when downloading CSV/Excel lists.

### 2.21. Calendar ICS Templates (Kalendervorlagen)
Define templates for the ICS calendar feeds. You can customize the title, location, and description formats using placeholders like `#experiment_name`, `#session_time`, or `#assigned_helpers`.

### 2.22. Project Templates (Projektschablonen)
Configure templates grouping task buckets and milestones together. When starting a new experiment project, selecting a template automatically instantiates its timeline checklists.

### 2.23. Shift Plan (Schichtplan-Optionen)
Draft templates and default mail subjects for dispatching shift schedules to the lab staff.

---

## 3. Server Configuration: .env vs. production.rb

`hroot` uses the `dotenv` pattern. Almost all deployment-specific and sensitive variables are configured in a local `.env` file (copied from `.env.example` during installation). These values are then parsed and mapped inside `config/environments/production.rb`.

### 3.1. Environment Variables (.env file)

Always store secrets, paths, domains, and specific connection configurations in `.env`. The file is split into the following categories:

#### 3.1.1. Infrastructure & Domain Settings
*   `RAILS_ENV`: Set to `production` for production environments.
*   `APP_PORT`: The internal port the application listens on (default: `3000`).
*   `APP_DOMAIN`: The domain name without protocol (e.g. `hroot.example.com`).
*   `APP_SUBPATH`: Optional, if running hroot under a sub-path (e.g., `/hroot`).
*   `APP_PROTOCOL`: Protocol used, usually `https`.
*   `PROXY_HTTP_PORT` / `PROXY_HTTPS_PORT`: Ports exposed by the Nginx proxy container.

#### 3.1.2. E-Mail & SMTP Configuration
*   `CONTACT_EMAIL`: The support address shown to participants.
*   `SENDER_EMAIL`: The outbound sender address (From header).
*   `LOG_EMAIL` / `EXCEPTION_RECIPIENTS`: Addresses where admin logs and system error reports are sent.
*   `MAIL_DELIVERY_METHOD`: Delivery protocol (`smtp`, `sendmail`, or `test`).
*   `MAIL_PERFORM_DELIVERIES`: Set to `true` to enable outbound email delivery.
*   `SMTP_ADDRESS` / `SMTP_PORT` / `SMTP_DOMAIN` / `SMTP_USER_NAME` / `SMTP_PASSWORD`: Standard SMTP credentials if `MAIL_DELIVERY_METHOD=smtp` is selected.
*   `SMTP_AUTHENTICATION` / `SMTP_ENABLE_STARTTLS_AUTO`: Security policies for the SMTP server.
*   `INTERCEPTOR_EMAIL`: In non-production environments, all emails are redirected to this address to avoid sending real messages to users during testing.

#### 3.1.3. Secrets & Encryption Keys
*   `RAILS_MASTER_KEY`: Decrypts `config/credentials.yml.enc`.
*   `SECRET_KEY_BASE`: Used for signing and encrypting session cookies.
*   `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY`: Keys used to sign Web Push notifications (generate via `bundle exec rails runner "puts WebPush.generate_key"`).

#### 3.1.4. Database Connection
*   `DATABASE_HOST`: Set to `db` when using Docker, or `localhost` / remote IP for bare-metal servers.
*   `DATABASE_USERNAME` / `DATABASE_PASSWORD`: Credentials for the MySQL database.
*   `DATABASE_NAME` / `PRODUCTION_DATABASE_NAME`: Database names (defaults to `hroot_production`).

#### 3.1.5. hCaptcha Spam Protection
*   `HCAPTCHA_ENABLED`: Set to `true` to enable captcha checks on registration.
*   `HCAPTCHA_SITE_KEY` / `HCAPTCHA_SECRET_KEY`: Keys retrieved from hcaptcha.com.

#### 3.1.6. Shibboleth SSO Integration
*   `SHIBBOLETH_ENABLED`: Enable Single Sign-On.
*   `SHIBBOLETH_USE_DISCOVERY_SERVICE`: Toggle discovery service usage.
*   `SHIBBOLETH_SP_ENTITY_ID` / `SHIBBOLETH_IDP_ENTITY_ID` / `SHIBBOLETH_IDP_SSO_TARGET_URL`: SAML Entity IDs and endpoint URLs.
*   `SHIBBOLETH_CERT_PATH` / `SHIBBOLETH_KEY_PATH`: Absolute paths to the Service Provider SSL certificates.
*   `OMNIAUTH_FULL_HOST`: OmniAuth callback target URL.

#### 3.1.7. Kimai Time-Tracking Integration
*   `KIMAI_BASE_URL`: URL to your Kimai instance.
*   `KIMAI_API_TOKEN`: The API access token for authentication.

#### 3.1.8. SMS Gateway Configuration
*   `SMS_FEATURE_ENABLED`: Enable SMS notifications for sessions.
*   `SMS_SEND_MODE`: Mode of delivery (`api` for direct gateway requests, or `email` for email-to-SMS).
*   `SMS_GATEWAY_API_URL` / `SMS_GATEWAY_API_USERNAME` / `SMS_GATEWAY_API_PASSWORD`: Direct API settings (usually for `sms-gate.app`).
*   `SMS_GATEWAY_EMAIL` / `SMS_EMAIL_SUBJECT_PREFIX`: Gateway email target and prefix settings.

---

### 3.2. Ruby Environment Configuration (`config/environments/production.rb`)

While the `.env` file provides the variables, the Ruby configuration file defines *how* Rails loads them, handles asset compilation, caching, and sets server-wide rules that do not change between server restarts.

The following configurations remain in `production.rb`:

1.  **I18n Locales List & Default Locale:**
    *   Specifies which languages are compiled and loaded, and sets the system default language (e.g., German):
        ```ruby
        config.locales = [:en, :de, :es]
        config.locale_names = { en: 'English (en)', de: 'Deutsch (de)', es: 'Español (es)' }
        config.i18n.default_locale = :de
        ```
2.  **Custom Field Definitions (`config.customfields`):**
    *   Defines the structure of participant registration forms (e.g., gender selections, birthdate dates, matriculation number, study fields, hand preference, native languages) and maps options to indices in the database.
3.  **Active Record & Caching Controls:**
    *   Standard Rails behavior optimizations for production (e.g., `config.cache_classes = true`, `config.eager_load = true`, `config.assets.js_compressor = :terser`).
4.  **Middleware Registrations:**
    *   Sets up system exception monitoring frameworks (e.g., `ExceptionNotification::Rack` wrapping error reporting recipients).
5.  **Default URL Options:**
    *   Directs how Rails constructs full URL helpers dynamically in background processes (like links in emails). Code maps the `.env` settings into:
        ```ruby
        Rails.application.routes.default_url_options[:host] = domain
        ```
