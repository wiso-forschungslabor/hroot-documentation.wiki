When you are logged in with the role 'admin', you can export data from Users and Sessions.

Using the user management page (4th link "Users" in the main menu), you can see the list of all registered users. On the upper right corner of the list you have the dropdown Menu "Data" and there you have three options: you can have a print preview _print view_ of the site or you can export the data with the options _Save as CSV_ or _Save as Excel_ to files at your preference.

You can do the same with the list of sessions participants of an experiment.

---

## Custom Export Profiles

Starting with version 4.0, administrators can create customized export templates called **Export Profiles** to standardize reporting formats.

### Creating Export Profiles
1. Navigate to **Site Settings** > **Export Profiles** (under `options/export_profiles`).
2. Click **New Export Profile**.
3. Configure the profile details:
   - **Name**: A descriptive name for the export (e.g. "Banking Payout Export").
   - **Context**: The model context to export from (`User` or `SessionParticipation`).
   - **Format**: Output file extension (`CSV` or `Excel`).
   - **Fields**: Choose exactly which columns (including core database fields and custom fields) are included in the download.
4. Save the profile. Once created, it appears as a selectable option under the **Data** dropdown list in user/session management.

### Reporting Settings (Socio-demographic fields)
At the bottom of the Export Profiles page, you can define which participant demographic fields (such as age, gender, or custom fields) should be displayed in the experiment reporting dashboard.
- Select the target fields.
- Configure the **Top X** threshold (e.g. Top 5) to rank and aggregate minority selections under a grouped "Other/Sonstige" category in pool statistics.
