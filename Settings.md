# Settings & System Configuration

This page describes all available settings and configurations in `hroot` for both administrators (via the web interface under the **Site Settings / Website-Einstellungen** menu) and developers/sysadmins (via configuration files).

---

## 1. Where to Configure: UI vs. Config Files

`hroot` splits settings into two categories:
*   **System/Infrastructure Configs:** Located in environment configuration files (e.g., `config/environments/production.rb` or `.env` file). These require a server restart to take effect.
*   **Operational & Site Settings:** Configured directly via the web UI under **Site Settings (Website-Einstellungen)** in the admin menu. These take effect immediately.

---

## 2. UI-Based Configuration Pages

Administrators with `admin` or `banking_admin` roles can access the settings tabs at `/options` (or via the **Site Settings** link in the side navigation menu).

### Tab: General / Options (Optionen)
Located at the root of the site settings:
*   **Status of Cron Jobs:** Shows visual health indicators (Green/Red) for:
    *   *Invitation Mailing:* Sends queued experiment invitations.
    *   *Mail Queue:* Sends outbound messages from user lists.
    *   *Session Reminders:* Sends upcoming session notifications.
    *   *Status logic:* Status is green if the job executed in the last 10 minutes, regardless of whether mails were actually sent.
*   **Default Privileges (Standardrechte für Experimentatoren):**
    *   Set checkbox privileges (e.g., edit experiments, view participant list, download reports, contact participants) that are automatically assigned to any new experimenter added to an experiment. Can be overridden on a per-experimenter basis.

### Tab: Locations & Buildings (Räume & Gebäude)
*   **Buildings (Gebäude):** Add and group rooms under physical addresses.
    *   *Settings:* Name and Street/ZIP/City. Used in email templates via the `#location_building` placeholder.
*   **Locations (Räume/Standorte):**
    *   *Settings:* Short Name, Building Association (dropdown), Description (directions/instructions), and Active/Inactive checkbox.
    *   *Note:* Inactive locations cannot be selected for new sessions but remain in the database for historical logs.

### Tab: Subject of Study / Courses (Studienfächer)
*   Manage the list of study subjects/courses (e.g., Economics, Psychology, Medicine) available for participants to select from during registration. These help in filtering target audiences for experiments.

### Tab: Custom Field Definitions (Eigene Profilfelder)
*   Define custom fields to collect additional details from participants during registration (e.g., handedness, native language, vision requirements).
*   Supports different field types like text inputs, text areas, checkboxes, and select lists.

### Tab: Participant Pools (Teilnehmerpools)
*   Create and manage separate participant pools and cohort rules. For details, see the [[Pools Management]] page.

### Tab: Payment Types (Auszahlungsarten)
*   Define custom payment categories (e.g., Cash, Bank Transfer, Voucher, PayPal) and their specific properties (e.g., units like `€` or `$`).

### Tab: Payout Requests (Auszahlungsanträge)
*   Review and process payment requests submitted by participants if bank transfer or online payouts are enabled.

### Tab: Blacklist (Schwarze Liste)
*   Manage system-wide blacklisting rules. You can automatically ban or flag registrations originating from specific IP ranges, email domains, or block individual spam accounts.

### Tab: Default Email Texts (E-Mail-Vorlagen)
Define pre-filled template texts for newly created experiments. Modifying these templates does not affect already active experiments. Supported templates:
*   **Invitation Email (Einladungsvorlage):** Pre-fills the experiment invitations.
*   **Confirmation Email (Bestätigungsvorlage):** Sent automatically upon signup.
*   **Reminder Email (Erinnerungsvorlage):** Sent a configured number of days/hours before the session.
*   **Lab Report / Documentation Reminder:** Sent to experimenters if they forget to input participation metrics.
*   **Waiting List Notification:** Notifies waitlist signups when a slot opens.

### Tab: Public Texts & Agreements (Texte)
Localized (German/English) markdown/HTML templates for user-facing pages:
*   **Terms and Conditions (Teilnahmebedingungen):** Displayed during registration; must be accepted to create an account.
*   **Welcome Text (Willkommenstext):** Shown on the user dashboard upon logging in.
*   **Site Credits & Contact (Impressum):** Custom text shown above the system credits page.
*   **Start Page Text (Startseitentext):** Main text displayed in the landing page container. Use HTML buttons like:
    `<a class="btn btn-primary btn-large" href="/register">Register now</a>`

### Tab: Privacy Policy (Datenschutzerklärung)
*   Configure the localized text for the site's privacy policy, linked in the registration form and site footer.

### Tab: Translations & Languages (Sprachen & Übersetzungen)
Manage user-interface languages and edit translation keys dynamically.

*   **Live-Edit Mode:** 
    *   When activated via the **Activate Live-Edit** button, `hroot` places a small edit icon (pencil) next to translatable text blocks throughout the UI.
    *   Clicking the pencil opens an interactive modal to edit the translation string in real-time.
    *   You can choose to save changes as a **Database Override** (which takes immediate precedence and requires no files to be modified) or write them directly into the underlying **YAML file** (which persists the changes directly in the codebase's `config/locales/` directory).
*   **Managing Active Languages:**
    *   A list of all detected languages with checkboxes to activate or deactivate them. Only active languages are visible in the public language selector.
    *   *System defaults:* Core languages (`de` and `en`) are protected and cannot be deleted.
    *   *Custom languages:* Can be renamed or deleted. Deleting a language removes its corresponding `.yml` file from the disk.
*   **Adding a New Language:**
    *   Enables creating new locale packages directly from the UI.
    *   Provide a new locale code (e.g., `fr`), a native name (e.g., `Français`), and select an existing template locale (e.g., `en`) to copy all translation keys from.
    *   The system creates the new `config/locales/<code>.yml` file and reloads the translation backend automatically.

### Tab: Duplicate Accounts (Doubletten-Prüfung)
*   Identify and manage potential duplicate user accounts using criteria like name similarity and birthdate. For details, see the [[Finding duplicate users]] page.

### Tab: System Check & Audit Logs (Systemüberprüfung)
*   Provides a system health check and structural validations.
*   **Global Audit Logs**: Shows system-wide history logs powered by `paper_trail`. It tracks changes made to settings, experiments, assignments, sessions, payout requests, pool memberships, and user details.
*   **Filters**: Allows filtering version history by **Actor (Whodunnit)** and **Change Type (Item Type)**.
*   **Collapsible Views**: Allows collapsing/expanding individual version modifications for easier readability.

### Tab: Feature Switches (Systemmodule aktivieren)
Checkboxes to toggle application features globally:
*   **Two-Factor Authentication (2FA):** Enables admin two-factor authentication with 90-day device trust.
*   **Kimai Integration:** Toggles Kimai time tracking API sync.
*   **Staff Tasks & Availabilities:** Enables weekly shift/role tracking for lab personnel.
*   **Usability Status (V-Status):** Enables flagging participations as scientifically usable (separate from attendance).
*   **Push Notifications:** Toggles Web Push notifications.
*   **Cash Registers (Finances):** Toggles laboratory cash boxes and accounting features.
*   **Banking & Advances:** Enables participant IBAN/BIC fields and payout cash advances tracking.
*   **Matriculation Verification:** Enables enrollment upload checks.
*   **Active Languages:** Choose which languages (e.g. English, German, Italian) are available in the public language selector.

---

## Two-Factor Authentication (2FA) for Admins

When administrative 2FA is enabled under the **Feature Switches**:
*   Administrators are required to configure two-factor authentication (using a TOTP authenticator app like Google Authenticator or Bitwarden) before they can access any administrative or settings pages.
*   **Device Trust**: When logging in, admins can check a box to trust their current device/browser for **90 days**, during which they will not be prompted for 2FA codes on that browser.
*   **2FA Reset**: If an admin is locked out, another administrator can reset their 2FA credentials directly from the user administration form (under user details edit view), clearing the setup and allowing them to pair a new device.

---

### Tab: Kimai Connection (Kimai-Synchronisation)
*   Configure project mapping and user linking between `hroot` and Kimai. See [[Kimai Integration]] for details.

### Tab: Finance Settings (Finanzen-Optionen)
*   Configure the cash registers currency symbol, cash denominations (bills, coins, and rolls), and set the transaction start dates for advance checks and payout verification.

### Tab: Procedure Templates (Ablaufvorlagen)
*   Create reusable templates for experiment session workflows, detailing durations and sequence stages.

### Tab: Export Profiles (Exportprofile)
*   Define custom profiles specifying which database fields (e.g., ID, matriculation number, study course) should be exported when running participant reports.

### Tab: Calendar ICS Templates (Kalendervorlagen)
*   Define ICS template placeholders to configure how calendar subscription feeds generate event descriptions, titles, and locations.

### Tab: Project Templates (Projektschablonen)
*   Configure templates containing predefined task lists and milestones to quickly instantiate staff schedules for new experiments.

### Tab: Shift Plan (Schichtplan-Optionen)
*   Define templates and default email text for weekly shift schedules sent to laboratory staff.

---

## 3. Server Configuration: `.env` vs. `production.rb`

`hroot` uses the `dotenv` pattern. Almost all deployment-specific and sensitive variables are configured in a local `.env` file (copied from `.env.example` during installation). These values are then parsed and mapped inside `config/environments/production.rb`.

### A. Environment Variables (`.env` file)

Always store secrets, paths, domains, and specific connection configurations in `.env`. The file is split into the following categories:

#### 1. Infrastructure & Domain Settings
*   `RAILS_ENV`: Set to `production` for production environments.
*   `APP_PORT`: The internal port the application listens on (default: `3000`).
*   `APP_DOMAIN`: The domain name without protocol (e.g. `hroot.example.com`).
*   `APP_SUBPATH`: Optional, if running hroot under a sub-path (e.g., `/hroot`).
*   `APP_PROTOCOL`: Protocol used, usually `https`.
*   `PROXY_HTTP_PORT` / `PROXY_HTTPS_PORT`: Ports exposed by the Nginx proxy container.

#### 2. E-Mail & SMTP Configuration
*   `CONTACT_EMAIL`: The support address shown to participants.
*   `SENDER_EMAIL`: The outbound sender address (From header).
*   `LOG_EMAIL` / `EXCEPTION_RECIPIENTS`: Addresses where admin logs and system error reports are sent.
*   `MAIL_DELIVERY_METHOD`: Delivery protocol (`smtp`, `sendmail`, or `test`).
*   `MAIL_PERFORM_DELIVERIES`: Set to `true` to enable outbound email delivery.
*   `SMTP_ADDRESS` / `SMTP_PORT` / `SMTP_DOMAIN` / `SMTP_USER_NAME` / `SMTP_PASSWORD`: Standard SMTP credentials if `MAIL_DELIVERY_METHOD=smtp` is selected.
*   `SMTP_AUTHENTICATION` / `SMTP_ENABLE_STARTTLS_AUTO`: Security policies for the SMTP server.
*   `INTERCEPTOR_EMAIL`: In non-production environments, all emails are redirected to this address to avoid sending real messages to users during testing.

#### 3. Secrets & Encryption Keys
*   `RAILS_MASTER_KEY`: Decrypts `config/credentials.yml.enc`.
*   `SECRET_KEY_BASE`: Used for signing and encrypting session cookies.
*   `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY`: Keys used to sign Web Push notifications (generate via `bundle exec rails runner "puts WebPush.generate_key"`).

#### 4. Database Connection
*   `DATABASE_HOST`: Set to `db` when using Docker, or `localhost` / remote IP for bare-metal servers.
*   `DATABASE_USERNAME` / `DATABASE_PASSWORD`: Credentials for the MySQL database.
*   `DATABASE_NAME` / `PRODUCTION_DATABASE_NAME`: Database names (defaults to `hroot_production`).

#### 5. hCaptcha Spam Protection
*   `HCAPTCHA_ENABLED`: Set to `true` to enable captcha checks on registration.
*   `HCAPTCHA_SITE_KEY` / `HCAPTCHA_SECRET_KEY`: Keys retrieved from hcaptcha.com.

#### 6. Shibboleth SSO Integration
*   `SHIBBOLETH_ENABLED`: Enable Single Sign-On.
*   `SHIBBOLETH_USE_DISCOVERY_SERVICE`: Toggle discovery service usage.
*   `SHIBBOLETH_SP_ENTITY_ID` / `SHIBBOLETH_IDP_ENTITY_ID` / `SHIBBOLETH_IDP_SSO_TARGET_URL`: SAML Entity IDs and endpoint URLs.
*   `SHIBBOLETH_CERT_PATH` / `SHIBBOLETH_KEY_PATH`: Absolute paths to the Service Provider SSL certificates.
*   `OMNIAUTH_FULL_HOST`: OmniAuth callback target URL.

#### 7. Kimai Time-Tracking Integration
*   `KIMAI_BASE_URL`: URL to your Kimai instance.
*   `KIMAI_API_TOKEN`: The API access token for authentication.

#### 8. SMS Gateway Configuration
*   `SMS_FEATURE_ENABLED`: Enable SMS notifications for sessions.
*   `SMS_SEND_MODE`: Mode of delivery (`api` for direct gateway requests, or `email` for email-to-SMS).
*   `SMS_GATEWAY_API_URL` / `SMS_GATEWAY_API_USERNAME` / `SMS_GATEWAY_API_PASSWORD`: Direct API settings (usually for `sms-gate.app`).
*   `SMS_GATEWAY_EMAIL` / `SMS_EMAIL_SUBJECT_PREFIX`: Gateway email target and prefix settings.

---

### B. Ruby Environment Configuration (`config/environments/production.rb`)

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