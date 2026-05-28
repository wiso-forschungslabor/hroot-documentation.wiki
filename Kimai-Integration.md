# Kimai Time Tracking Integration

This page describes how to integrate `hroot` with **Kimai** (an open-source time-tracking platform) to automate tracking lab usage, staff labor hours, and session costs.

> [!NOTE]
> The Kimai integration is optional and can be enabled or disabled under the global **Feature Switches** in **Site Settings** (`config.enable_kimai_integration = true` in `production.rb` or via the admin settings panel).

---

## 1. Prerequisites: Required Kimai Plugins

To utilize the full capabilities of the Kimai integration, specific plugins must be installed on your Kimai instance:

1.  **Expenses Plugin (Ausgaben-Plugin):**
    *   *Required for:* Synchronizing payouts, show-up fees, donations, and manual expenses from `hroot` session lab reports.
    *   *How it works:* Without this plugin, API requests to `/api/expenses` will return `404 Not Found`. `hroot` will log warnings but gracefully bypass expense synchronization.
2.  **Keleo Absences / Keleo Controlling Plugin (Abwesenheits-Plugin):**
    *   *Required for:* Synchronizing leaves and absences.
    *   *How it works:* Imports user absences from Kimai as availability exceptions (Staff Availability Exceptions) in `hroot`.

---

## 2. API & Global Settings Configuration

Before linking projects and users, the API connection must be configured in `config/environments/production.rb`:

```ruby
config.enable_kimai_integration = true
config.kimai_base_url = 'https://your-kimai-instance.example.com'
config.kimai_api_token = 'YOUR_KIMAI_API_TOKEN'
```

### Options & Expense Mappings

Once connected, navigate to **Site Settings > Kimai Tracking > Settings** (`/options/kimai/settings`) to configure:

*   **Expense Plugin Active (Ausgaben-Plugin aktiv):** Check this if the Kimai Expenses plugin is installed.
*   **Urlaub & Abwesenheiten (Keleo) aktiv:** Check this if you want to synchronize absences.
*   **Default Activity for Expenses (Standard-Aktivität für Ausgaben):** Select the default activity to log expenses against if your Kimai configuration requires it.
*   **Category Mappings (Erstattungsregeln):** Map `hroot` session finance sources to Kimai expense categories:
    *   *Payout Sum (Teilnehmer-Auszahlung)*
    *   *Participant Count (Teilnehmer-Anzahl)*
    *   *Show-up Fees*
    *   *Donations/Deductions (Abtretungen)*
    *   *Labor Hours (Laborstunden)*
    *   *Manual Entry (Manuelle Eingabe)*: Defines custom key-value items that will show up in the session lab report form for manual input.
    *   *Rates:* Enter internal and external billing rates. `hroot` automatically applies the correct rate depending on whether the linked Kimai project is configured as *Internal* or *External*.

---

## 3. Linking Users (Kimai-Nutzer verknüpfen)

Every `hroot` staff member who triggers session postings or works on sessions must be paired with their Kimai user profile. If a user is not linked, posting expenses will fail because Kimai requires a valid author user ID.

### How to link users:
1.  Go to **Site Settings > Kimai Tracking** (`/options/kimai`).
2.  Click on **Link Users (Benutzer verknüpfen)** in the top menu (or go to `/options/kimai/users`).
3.  You will see a list of active `hroot` staff members (Admins, Banking Admins, and User Admins).
4.  For each user, select the corresponding **Kimai User** from the dropdown menu and click **Link (Verknüpfen)**.
5.  Alternatively, click **Sync Users (Benutzer synchronisieren)** to auto-match profiles by email address.

---

## 4. Linking Experiments to Projects (Kimaiprojekte verknüpfen)

To track timesheets or book session costs, each `hroot` experiment must be linked to a Kimai project.

### Option A: Manual Mapping (Existing Project)
1.  Go to **Site Settings > Kimai Tracking** (`/options/kimai`).
2.  Find the experiment under the pending list, or search for it.
3.  Click **Link Experiment (Experiment verknüpfen)**.
4.  Choose **Link to an existing project (Mit bestehendem Projekt verknüpfen)**.
5.  Select the Kimai project and classify it as **Internal (Intern)** or **External (Extern)** to determine which billing rates apply.

### Option B: Auto-Creation
1.  When creating a new experiment in `hroot`, check the box **Auto-Create Kimai Project**.
2.  `hroot` will automatically create the project in Kimai under a customer matched to the primary experimenter's name (`Lastname, Firstname`).
3.  It generates a unique project number (e.g., `EXP000042`) and syncs the budget and calculated duration automatically.

---

## 5. Daily Operations & Syncing

Once mapped, you can perform the following actions from the **Kimai Dashboard** or the respective experiment page:
*   **Import Timesheets:** Download logged hours from Kimai to calculate actual labor cost inside an `hroot` experiment.
*   **Post Session Expenses:** Once a lab report is completed, the financial data (participant payouts, manual costs) can be posted to Kimai with a single click.
*   **Sync Absences:** Run the absence sync task to block staff availabilities in `hroot` for any leaves approved in Kimai.
