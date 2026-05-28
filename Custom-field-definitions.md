Most labs need to introduce some custom field definitions - `hroot` provides a simple mechanism for customization: You can add additional fields to the user table.

Starting with version 4.0, custom fields can be managed **directly via the admin interface** (UI), removing the need to edit configuration files manually.

---

## 1. Custom Fields UI Management

To manage custom fields:
1. Navigate to **Site Settings** > **Custom Fields** (under `options/custom_fields`).
2. Here you can see **Active Fields**, **Archived Fields**, and **Static Fields**.
3. After creating or editing fields, click **Trigger Server Restart** (which touches `tmp/restart.txt`) to make the web workers reload the updated schema.

### Creating and Editing Custom Fields in the UI
When adding a custom field (`options/custom_fields/new`), you can configure the following options:

- **Name**: The internal field identifier. The corresponding database column will be prefixed with `custom_`.
- **Field Type**:
  - `text` - Free text entry.
  - `selection` - Dropdown list where the user picks from defined values.
  - `date` - Calendar date selector.
  - `boolean` / `bool` / `yesno` / `checkbox` / `approval` - True/false toggles and checkboxes.
- **Required**: Determines if participants are forced to fill this field during registration.
- **Hidden**: Creates a custom field that is hidden from participant-facing forms, so only admins and experimenters can see and edit it.
- **Mutable**: If checked, participants can edit the value in their account settings after registration.
- **Sort Order**: Numerical order controlling where the field appears on pages relative to others.
- **Database Values** (for selection type): A comma-separated list of database values (e.g. `1, 2, 3` or `English, German, French`).
- **Additional Checkbox Options**:
  - `other_option` - For selections, allows participants to pick "Other" and input a custom text.
  - `store_multiple` - Allows selecting multiple choices from the selection list.
  - `fulltext` - Enables indexing this field for full-text searches.
  - `translate` - Activates translation logic for values.
  - `show_in_registration` - Explicitly shows the field on the registration form.

---

## 2. Integrated Translations Editor

The creation/edit form has a dedicated translation section for all active site locales (e.g. German, English, Italian). You can provide translations for:
- **Field Label**: The caption shown next to the input field.
- **Header**: Column header label used in tables and admin user lists.
- **Option Values**: Human-readable translations for the defined database values (e.g. mapping numeric `1` to `Male` or `de` to `Deutsch`).

---

## 3. Database Sync & Lifecycle

- **Automatic Schema updates**: When a new custom field is saved in the UI, `hroot` automatically adds the new column to the database users table.
- **Archiving**: Clicking delete on an active field archives it (marks `active: false`). It will be hidden from the UI, but the collected data in the database remains safe.
- **Archived Fields deletion**: Deleting an archived field permanently drops the database column from the users table.

---

## 4. Legacy Configuration (File-based)

For developers, custom fields can still be defined manually in `config/environments/production.rb` if needed:

```ruby
config.customfields = [
  # A custom mandatory text field
  { type: :text, name: :student_id },

  # A custom gender field with selection options
  { type: :selection, name: :gender, db_values: [1, 2, 3] },

  # An optional date field
  { type: :date, name: :birthday, required: false }
]
```
To sync the database for file-defined fields, run:
```bash
RAILS_ENV=production bundle exec rake hroot:create_db_fields_for_custom_fields
```