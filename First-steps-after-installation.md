Once the initial installation and Web Setup Wizard (`/setup`) are complete, `hroot` is connected to your database and outgoing mail server with baseline settings.

Before opening the laboratory portal to experimental subjects and researchers, laboratory administrators should configure essential operational policies, participant registration mechanics, verification workflows, and profile questionnaires.

This guide walks you through the recommended **Post-Installation sequence**, explaining the key administrative decisions and practical settings.

---

## Quick Reference: Post-Installation Roadmap

| Step | Area | Location in UI | Core Administrative Decisions |
| :--- | :--- | :--- | :--- |
| **1** | **Participant Pools & Onboarding** | `/options/pools` | Single vs. multi-pool setup, self-selection vs. admin assignment, student verification mode. |
| **2** | **Contact & Payout Requirements** | `/options/pools`<br>`/options/features` | Is IBAN mandatory, optional, or hidden? Is a mobile phone number required? |
| **3** | **Custom Profile Fields & Majors** | `/options/custom_fields`<br>`/options/study_programs` | Demographic & screening questions (e.g. handedness, vision, smoking) and pool linkage. |
| **4** | **Bot Protection & Captcha** | `/options/security`<br>`.env` | Choose between Cloudflare Turnstile, hCaptcha, or disabling Captcha for internal networks. |
| **5** | **Legal Policies & Inactivity** | `/options/privacy`<br>`/options/features` | Privacy policy (*Datenschutzerklärung*), terms of service, and inactive user retention rules. |
| **6** | **Communication & Email Templates**| `/options/communication`<br>`/options/emails_participants` | SMTP test, outgoing mail sender, customized invitation & reminder email copy. |
| **7** | **Laboratory Rooms & Locations** | `/options/locations` | Physical lab rooms, workstation capacities, and calendar ICS attachments. |
| **8** | **Payment Methods & Cash Registers**| `/options/payment_types`<br>`/options/finance_settings` | Enable cash on-site, SEPA bank transfer, course credit (*VP-Stunden*), or vouchers. |
| **9** | **Staff Accounts & Role Assignment**| `/users`<br>`/options/staff_settings` | Onboard researchers and lab managers (Experimenter, Admin, Banking-Admin). |
| **10**| **Background Cronjob Verification** | Host crontab / Docker | Ensure background workers process invitation digests, session reminders, and expiry checks. |

---

## Detailed Step-by-Step Setup Guide

---

### Step 1: Participant Pools & Onboarding Strategy

* **Location in UI**: **Site Settings $\rightarrow$ Participant Pools** (`/options/pools` under *Participants & Master Data*).
* **Detailed Documentation**: See **[[Pools Management]]**.

In `hroot`, experimental subjects are organized into **Participant Pools** (*Teilnehmerpools*). Pools determine which experiments subjects can participate in, which profile fields they see, and what verification is required.

> [!NOTE]
> **Fresh Installation Baseline:**  
> On a clean installation, `hroot` automatically initializes a single default pool named **"Standard-Pool"** (German) / **"Standard Pool"** (English).

#### Key Administrative Decisions

#### A. Single Pool vs. Multiple Pools
* **Single General Pool**: Suitable for laboratories where all registered participants are eligible for all laboratory studies.
* **Multiple Specialized Pools**: Recommended if your laboratory separates subjects into distinct groups, for example:
  * *On-Site Laboratory Pool* (e.g., student subjects in physical lab rooms)
  * *Online Survey Pool* (general public, remote web studies)
  * *Special Subject Pool* (e.g., fMRI studies, children, expert panels)

#### B. How Participants Join a Pool
When configuring each pool, review the **Allow Self Selection** (*Selbstauswahl erlauben*) checkbox:
1. **Self-Selection Enabled (`allow_self_selection: true`)**:
   * Participants see a checkbox for this pool during signup (`/signup`) and in their profile.
   * Best for general or opt-in pools (e.g., "Interested in Online Studies").
2. **Self-Selection Disabled (`allow_self_selection: false`)**:
   * The pool is hidden from the public registration form.
   * **Automatic Default Pool Assignment**: If self-selection is disabled on all pools (or only the default pool exists), new registrants are automatically assigned to the default pool upon signup.
   * **Targeted Admin Assignment**: Administrators can assign participants to closed or restricted pools at any time via the user details page (**Users $\rightarrow$ [Select User] $\rightarrow$ Edit Pools** at `/users/:id`).
   * **Automated SSO Assignment**: Pools can be set to **Auto-Assign Shibboleth** to automatically enroll users who authenticate via university Single Sign-On.

#### C. Verification Mode & Student Status
Each pool has a **Verification Mode** (*Verifizierungsmodus*):
* **None (`none`)**: Instant access. Participants only need to confirm their email address. Recommended for general public or online survey pools.
* **Document Upload (`document_upload`)**: Participants must upload proof of eligibility (e.g., a current certificate of enrollment / *Immatrikulationsbescheinigung* or student ID).
  * Their account remains unverified until an administrator reviews and approves the document under **Users $\rightarrow$ Pending Verifications** (`/users/unverified`).
  * Unverified participants cannot sign up for sessions in that pool.
* **Shibboleth SSO (`shibboleth`)**: Participants authenticate via your university identity provider, automatically verifying their affiliation.
* **Shibboleth or Document Upload (`shibboleth_or_document`)**: Hybrid option offering users a choice between instant institutional SSO or manual document review.

#### D. Matriculation Date & Expiry Transitions
* **Requires Matriculation**: If checked, participants are asked for their matriculation date or semester end date.
* **Allow Expiry Transition & Transition Target Pool**: When a student's verification period expires (e.g., upon graduation), `hroot` can automatically transition them to a non-student target pool (e.g., "Alumni / Citizen Pool") rather than disabling their account.

---

### Step 2: Contact & Financial Requirements (Phone & IBAN)

* **Location in UI**: 
  * **Site Settings $\rightarrow$ Participant Pools** (`/options/pools`)
  * **Site Settings $\rightarrow$ Features / Plugins** (`/options/features`)
  * **Site Settings $\rightarrow$ Payment Types** (`/options/payment_types`)
* **Detailed Documentation**: See **[[Finance]]** and **[[Pools Management]]**.

One of the most frequent post-installation surprises is the registration form asking for banking details or telephone numbers when not intended. In `hroot`, these requirements are controlled per-pool and via global feature switches.

#### A. Mobile Phone Number Requirement
* Edit each pool in `/options/pools` and check or uncheck **Requires Phone** (*Telefonnummer erforderlich*):
  * **Unchecked**: The phone number field on the registration page is marked **Optional**.
  * **Checked**: The participant **must** provide a valid telephone number during signup. Use this if your laboratory sends SMS appointment reminders or requires phone contact.

#### B. Banking Details (IBAN / BIC) Requirement
* **Global Banking Switch**: In **Site Settings $\rightarrow$ Features** (`/options/features`), ensure **Banking** (`feature_banking`) is enabled if your laboratory issues wire transfers. If disabled, banking fields are hidden globally.
* **Pool-Level Requirement**: In **Site Settings $\rightarrow$ Participant Pools** (`/options/pools`), check or uncheck **Requires Banking** (*Auszahlungsdaten erforderlich*):
  * **Unchecked (Recommended for cash/voucher labs)**: The IBAN field is marked **Optional** during signup. Participants can register without disclosing their bank account.
  * **Checked (Recommended for wire payout labs)**: The participant **must** enter a valid IBAN (and BIC if applicable) before completing registration.

#### C. Payment Methods
Under **Site Settings $\rightarrow$ Payment Types** (`/options/payment_types`), activate the payout methods used by your researchers:
* **Cash (*Bargeld*)**: On-site cash disbursement with digital receipts.
* **Bank Transfer (*Überweisung*)**: SEPA XML export for university finance offices.
* **Course Credit (*VP-Stunden*)**: Participation certificates for psychology or economics students.
* **Online Vouchers (*Gutscheine*)**: Digital gift codes for remote studies.

Link allowed payment types to each pool so participants only see methods supported for their pool.

---

### Step 3: Custom Participant Fields & Study Programs

* **Location in UI**: 
  * **Site Settings $\rightarrow$ Custom Fields** (`/options/custom_fields`)
  * **Site Settings $\rightarrow$ Courses of Study** (`/options/study_programs`)
* **Detailed Documentation**: See **[[Custom field definitions]]**.

Every laboratory has specific screening requirements (e.g., medical safety questions, language proficiency, or demographics).

#### A. Defining Custom Fields
1. Navigate to `/options/custom_fields` and click **New Custom Field**.
2. Select the field type:
   * Single Select (dropdown)
   * Multi-Select (checkboxes)
   * Free Text or Textarea
   * Number or Decimal
   * Date or Boolean (checkbox)
3. Set the field attributes:
   * **Mandatory**: Must be filled out by the participant.
   * **Show on Registration**: Displays the field directly on the initial `/signup` form.
   * **Editable by Participant**: Whether participants can update this answer in their profile.
   * **Visible to Experimenters**: Allows researchers to filter by this field when creating invitations without seeing identifiable participant data.

#### B. Linking Custom Fields to Specific Pools
> [!TIP]
> Custom fields can be restricted to specific participant pools.  
> For example, an fMRI screening question (*"Do you have metal implants or a pacemaker?"*) can be linked exclusively to the *On-Site Imaging Pool*, keeping the registration questionnaire short for general online survey participants.

#### C. Setting up Study Programs (Majors)
If your laboratory recruits university students, populate the list of academic departments and majors under **Site Settings $\rightarrow$ Courses of Study** (`/options/study_programs`). This creates a standardized dropdown for participant profiles.

---

### Step 4: Bot Protection & Captcha Configuration

* **Location in UI**: **Site Settings $\rightarrow$ Security** or server `.env` file.
* **Detailed Documentation**: See **[[Environment Configuration]]**.

To protect the public registration form against automated spam bots, `hroot` supports both **Cloudflare Turnstile** and **hCaptcha**.

#### Recommended Configuration by Environment:
1. **Local Development, Staging, or Intranet Deployments**:
   * Set `HCAPTCHA_ENABLED=false` and `CLOUDFLARE_TURNSTILE_ENABLED=false` in your `.env` file.
   * This completely disables captcha verification, preventing registration errors caused by missing API credentials.
2. **Public Production Deployments**:
   * Register your domain with [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) (recommended, user-friendly) or [hCaptcha](https://www.hcaptcha.com/).
   * Enter the corresponding site key and secret key in your `.env` file:
     ```bash
     CLOUDFLARE_TURNSTILE_ENABLED=true
     CLOUDFLARE_TURNSTILE_SITE_KEY=your_turnstile_site_key
     CLOUDFLARE_TURNSTILE_SECRET_KEY=your_turnstile_secret_key
     ```
     *or for hCaptcha:*
     ```bash
     HCAPTCHA_ENABLED=true
     HCAPTCHA_SITE_KEY=your_hcaptcha_site_key
     HCAPTCHA_SECRET_KEY=your_hcaptcha_secret_key
     ```

---

### Step 5: System Branding, Legal Texts & Data Retention

* **Location in UI**:
  * **Design & Layout**: `/options/design`
  * **Privacy & Public Texts**: `/options/privacy` and `/options/public_texts`
  * **System & Plugins**: `/options/language_settings` and `/options/features`
* **Detailed Documentation**: See **[[Basic configuration]]**, **[[Language configuration and timezone]]**, and **[[Deleting users]]**.

1. **Brand Identity**:
   * Upload your laboratory logo and set primary brand colors in `/options/design`.
   * Set the public laboratory name, contact email address, and institute header.
2. **Language & Timezone**:
   * Under `/options/language_settings`, define the default language (German, English, Spanish, Czech, etc.), activate permitted participant languages, and configure the local timezone (e.g., `Europe/Berlin`).
3. **Legal Policies & Imprint**:
   * Enter your localized Privacy Policy (*Datenschutzerklärung*) and Terms & Conditions under `/options/privacy`.
   * Add legal contact details and institution imprint under `/options/public_texts`.
4. **Data Retention & Inactivity Policies**:
   * In **Features $\rightarrow$ User Management / Retention** (`/options/features`), configure inactivity limits:
     * *First Inactivity Warning*: e.g., after 12 months without login or experiment participation.
     * *Grace Period*: e.g., 30 days to react before automated account deactivation or anonymization.

---

### Step 6: Communication Matrix & Outgoing Mail

* **Location in UI**: 
  * **Communication Matrix**: `/options/communication`
  * **Participant Email Texts**: `/options/emails_participants`
* **Detailed Documentation**: See **[[Sending messages]]**, **[[Invitation emails]]**, and **[[Confirmation emails]]**.

1. **Verify Outgoing Mail**:
   * Test your SMTP connectivity by sending a test email to an administrator address.
2. **Communication Channels**:
   * Under `/options/communication`, specify which notification channels are enabled for each event:
     * Experiment invitations (Email, SMS, Push)
     * Registration confirmations
     * 24-hour and 2-hour appointment reminders
     * Session cancellations or schedule modifications
3. **Customize Email Templates**:
   * Under `/options/emails_participants`, review system email templates.
   * Ensure laboratory contact signatures, address directions, and no-show policies are accurately reflected in the template text placeholders.

---

### Step 7: Laboratory Rooms & Locations

* **Location in UI**: 
  * **Lab Locations**: `/options/locations`
  * **Calendar & ICS**: `/options/ics_templates`
* **Detailed Documentation**: See **[[Calendar]]** and **[[Managing Experiments]]**.

If your laboratory conducts in-person sessions:
1. Add physical laboratory rooms and testing cabins under `/options/locations`.
2. Configure workstation capacity (e.g., 24 cubicles + 2 buffer seats) and building address instructions.
3. Configure ICS calendar attachments under `/options/ics_templates` so session confirmations include `.ics` calendar invites for Google Calendar, Outlook, and Apple Calendar.

---

### Step 8: Staff Accounts & Role Permissions

* **Location in UI**: **Users** (`/users`) and **Site Settings $\rightarrow$ Experimenter Settings** (`/options/staff_settings`).
* **Detailed Documentation**: See **[[Roles: Users, Admins, Experimenters|Roles: Users, Admins, Experimenters, Banking-Administrators]]** and **[[Staff Management]]**.

Create accounts for your laboratory personnel and assign them to the appropriate roles:

| Role | Intended User | Key Permissions |
| :--- | :--- | :--- |
| **Participant** | Experimental subject | Browse available studies, register for sessions, manage personal profile. |
| **Experimenter** | Research assistants, PhD candidates, PIs | Create studies, send participant invitations, track session attendance, log payouts. |
| **Administrator** | Laboratory managers | Manage participant pools, custom fields, email templates, rooms, and user accounts. |
| **Banking-Administrator** | Financial officer / Senior lab manager | All administrator rights **plus** viewing/editing participant IBAN/BIC, generating SEPA payment files, and managing Kimai integrations. |

Under `/options/staff_settings`, configure default permissions for experimenters (e.g., whether experimenters can view full participant contact lists or only pseudonymous participation codes).

---

### Step 9: Background Scheduler Verification (Cronjob)

* **Detailed Documentation**: See **[[Cronjob for background task]]**.

`hroot` relies on automated background tasks to handle:
* Scheduled invitation delivery and invitation digest emails.
* Automated 24-hour and 2-hour session reminder messages.
* Student matriculation status expiration checks.
* Inactivity notifications and retention cleanup.

Ensure the background runner is active:
* **Docker Deployment**: The built-in worker container or internal cron service runs automatically.
* **Manual / Bare-Metal Deployment**: Verify that the system crontab contains the hourly and daily rake tasks:
  ```bash
  # Check system crontab
  crontab -l
  # Ensure bundle exec rake hroot:cron runs regularly
  ```

---

## Next Steps

Once the administrative setup is complete, your laboratory is ready for active research:
* Learn how researchers create studies and sessions in **[[Managing Experiments]]** and **[[Adding Sessions]]**.
* Discover recruitment workflows and pool filters in **[[Inviting participants]]** and **[[Assign participants from the pool]]**.
* Set up digital reception check-ins in **[[QR Code Admission]]** or **[[Online Waiting Room]]**.
