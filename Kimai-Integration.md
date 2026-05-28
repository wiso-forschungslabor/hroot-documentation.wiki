# Kimai Time Tracking Integration

This page describes how to integrate `hroot` with **Kimai** (an open-source time-tracking platform) to automate tracking lab usage, staff labor hours, and session costs.

> [!NOTE]
> The Kimai integration is optional and can be enabled or disabled under Feature switches in Site Settings.

---

## 1. Mappings & Configuration

When enabled, a banking admin can configure Kimai settings via `options/kimai/settings`:
- **API Connection**: Integrates with a Kimai instance via an API token.
- **Default Activity**: Set a default activity ID (e.g. "Experiment Session") in Kimai to log hours against.
- **Expense Mappings**: Define JSON mappings between `hroot` session parameters and Kimai expense categories.
- **Absences**: Optionally synchronize absences/leaves (`kimai_enable_absences`).

---

## 2. Linking Experiments to Projects

To associate time and cost data with specific research studies, `hroot` links experiments directly to Kimai projects:
- **Auto-Creation**: If configured, `hroot` can automatically create a corresponding project in Kimai when a new experiment is saved.
- **Link Existing**: Admins can search existing projects in Kimai and map them manually to an `hroot` experiment.
- **Unlinking**: Relationships can be removed through the Kimai link management dashboard.

---

## 3. Syncing Users & Importing Data

- **User Linking**: Admins can match `hroot` staff accounts with Kimai user profiles.
- **Importing Timesheets**: Import timesheet entries logged in Kimai directly into an `hroot` experiment for reporting.
- **Importing Expenses**: Import financial expense records (such as participant payments or materials costs logged in Kimai) over a specific date range.
- **Dashboard Summary**: Track successful and failed synchronization attempts through the Kimai dashboard.
