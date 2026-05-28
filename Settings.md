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

### Tab: Feature Switches (Systemmodule aktivieren)
Checkboxes to toggle application features globally:
*   **Kimai Integration:** Toggles Kimai time tracking API sync.
*   **Staff Tasks & Availabilities:** Enables weekly shift/role tracking for lab personnel.
*   **Usability Status (V-Status):** Enables flagging participations as scientifically usable (separate from attendance).
*   **Push Notifications:** Toggles Web Push notifications.
*   **Cash Registers (Finances):** Toggles laboratory cash boxes and accounting features.
*   **Banking & Advances:** Enables participant IBAN/BIC fields and payout cash advances tracking.
*   **Matriculation Verification:** Enables enrollment upload checks.
*   **Active Languages:** Choose which languages (e.g. English, German, Italian) are available in the public language selector.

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

## 3. Configuration File Options (`production.rb`)

Sysadmins can tweak server-level configurations in `config/environments/production.rb` (use `production.rb.example` as a template):

### External Integrations
*   **Shibboleth SSO Setup:**
    *   `config.x.shibboleth_enabled = true/false`
    *   `config.x.shibboleth_use_discovery_service = true/false`
    *   `config.x.shibboleth_cert_path = '/path/to/sp-cert.pem'`
    *   `config.x.shibboleth_key_path = '/path/to/sp-key.pem'`
*   **Kimai Connection:**
    *   `config.kimai_base_url = 'https://your-kimai.example.com'`
    *   `config.kimai_api_token = 'YOUR_API_TOKEN'`
*   **hCaptcha Spam Protection:**
    *   `config.x.hcaptcha_enabled = true/false`
    *   `config.x.hcaptcha_site_key = 'KEY'`
    *   `config.x.hcaptcha_secret_key = 'KEY'`
*   **SMS Gateway Connection:**
    *   `config.sms_feature_enabled = true/false`
    *   `config.hroot_sms_email = 'sms-gateway-email@example.com'`
    *   `config.sms_subject_prefix = 'smsjb:'`

### Email Delivery Methods
*   Configure mailing using SMTP (e.g., via Office365/Gmail), local Sendmail, or File logs:
    *   `config.action_mailer.delivery_method = :smtp | :sendmail | :file`
    *   `config.action_mailer.smtp_settings = { address: '...', port: 25, ... }`