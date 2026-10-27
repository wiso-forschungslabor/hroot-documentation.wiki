This feature automates the synchronization of financial projections and actual expenditures with the external time-tracking and invoicing system Kimai.

---

## 1. Description

To prevent duplicate data entry, hroot can sync project budgets and actual session expenditures directly into Kimai. This is useful for large research projects where all university expenditures must be tracked in a central ERP or project management tool.

---

## 2. Configuration

- Enable the **Kimai-Integration aktivieren** switch in **Site Settings -> Finance** (`/admin/options/finance_settings`).
- Configure host credentials and API tokens under **Site Settings -> Kimai Synchronization** (`/admin/options/kimai`).
- Map hroot experiments to Kimai Projects and hroot payment types to Kimai Activities.
- **Budget Syncing**: In the experiment's budget settings, check "Sync with Kimai". The system will update the project budget inside Kimai whenever budget limits are altered in hroot.
- **Expense Syncing**: In the session report view, clicking the **Sync with Kimai** button pushes the finalized participant payout totals and research assistant hours directly into Kimai as project expenses.

---

## 3. Typical Use Case

A department receives a 50,000 EUR third-party grant for a psychology study, which is tracked as a project in Kimai.
- The administrator creates the experiment in hroot and allocates a 5,000 EUR budget for participant payouts, syncing it to the Kimai project.
- Multiple sessions are run, resulting in 4,500 EUR paid to participants and 200 EUR in laboratory helper costs.
- After finalizing the session reports, the administrator clicks **Sync with Kimai**. The 4,700 EUR in expenditures are immediately logged as booked expenses under the Kimai project, allowing real-time tracking of the remaining grant funds.
