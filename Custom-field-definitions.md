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

## 4. File-based Configuration (`config.customfields`)

Custom fields can also be defined statically in `config/environments/production.rb` (or `development.rb` / `test.rb`) using `config.customfields`:

### Complete Configuration Options

Each custom field definition hash supports the following properties:

- **`name`** (`Symbol` / `String`, required): The internal field identifier (e.g. `:student_id`, `:birthday`). The corresponding database column will be named `custom_<name>`.
- **`type`** / **`field_type`** (`Symbol` / `String`, required): Field type. Supported values:
  - `:text` - Free text entry.
  - `:selection` - Dropdown list where the user picks from defined values.
  - `:date` - Calendar date selector.
  - `:boolean`, `:bool`, `:yesno` - Yes/No radio button selection.
  - `:checkbox`, `:approval` - Single checkbox.
- **`required`** (`Boolean`, default: `true`): Mandatory during registration. *(Note: hidden fields cannot be required)*.
- **`hidden`** (`Boolean`, default: `false`): Hidden from participant-facing forms; only visible to admins and experimenters. *(Note: hidden fields cannot be required)*.
- **`mutable`** (`Boolean`, default: `false` if `required: true`, otherwise controlled by `Settings.users_can_edit_optional_data`): Determines if participants can edit this field in account settings after registration.
- **`translate`** (`Boolean`, default: `true`): Enables I18n translation lookup for field options and values.
- **`hint`** (`Boolean`, default: `false`): Renders a localized hint message under the input field (read from I18n key `hints.<name>`).
- **`show_in_registration`** (`Boolean`, default: `true`): Controls whether the field is rendered on the public registration form.
- **`fulltext`** (`Boolean`, default: `false`): Enables indexing and full-text search capability for this column in admin user search.
- **`db_values`** (`Array`, default: `[]`): For `:selection` fields, the list of allowed values stored in the database (integers or strings/symbols).
- **`store_multiple`** (`Boolean`, default: `false`): For `:selection` fields, enables multiple choice selection (stored as a serialized array). *(Cannot be combined with `other_option`)*.
- **`other_option`** (`Boolean`, default: `false`): For `:selection` fields, adds a "Sonstiges" / "Other" choice with a free-text input field (`custom_<name>_other`). *(Cannot be combined with `store_multiple`)*.
- **`regex`** (`String` / `Regexp`, default: `''`): For `:text` fields, validates input string format during registration using regular expression matching (`validates_format_of`).
- **`on_delete`** (`Symbol`, default: `:keep`): Defines the action taken on custom field data when a participant account is deleted or anonymized:
  - `:keep` - Keeps the existing value in the database.
  - `:clear` - Clears (nullifies) the value upon account deletion.
  - `:clear_and_block` - Clears the value and adds it to the system blacklist (`Blacklist`) to prevent future re-registration with the same value (e.g. for student IDs / matriculation numbers).
- **`restrict_to_months`** (`Boolean`, default: `false`): For `:date` fields, restricts the datepicker to month + year selection (`YYYY-MM`).
- **`restrict_to_years`** (`Boolean`, default: `false`): For `:date` fields, restricts the datepicker to year-only selection (`YYYY`).
- **`filter_search_multiple`** (`Boolean`, default: `false`): For `:selection` fields, allows multi-select filtering in admin participant search filters.
- **`mode`** (`Symbol`, default: `:default`): Specifies UI/filter rendering mode (e.g., `:dropdown`).
- **`allow_change_on_reconfirm`** (`Boolean`): Controls whether changing this field is permitted during account re-confirmation.
- **`nonpublic_value`**: Hidden default value passed during registration when a specific key condition is met.
- **`active`** / **`archived`** (`Boolean`): Setting `active: false` or `archived: true` disables/archives a static field definition without needing to remove the hash entry from `production.rb`.

### Constraints & Incompatibilities

> [!IMPORTANT]
> - **`store_multiple` and `other_option` cannot be combined:** Enabling both on a single `:selection` field will raise a runtime error on application boot.
> - **`hidden` and `required` cannot be combined:** A field cannot be hidden from participants and simultaneously marked as required.

### Example Configuration

```ruby
config.customfields = [
  # Required text field with regex validation and blacklist on user deletion
  { 
    type: :text, 
    name: :student_id, 
    required: true, 
    regex: /\A[0-9]{6,8}\z/,
    on_delete: :clear_and_block, # :keep, :clear, or :clear_and_block
    fulltext: true,
    hint: true
  },

  # Selection field with "Other" free-text input option
  { 
    type: :selection, 
    name: :gender, 
    db_values: %w[m f o], 
    other_option: true, # Cannot be combined with store_multiple!
    translate: true
  },

  # Optional date field restricted to month & year
  { 
    type: :date, 
    name: :begin_of_studies, 
    required: false, 
    restrict_to_months: true,
    mutable: true
  },

  # Hidden field for admin/experimenter use only
  { 
    type: :text, 
    name: :admin_notes, 
    hidden: true, 
    required: false # Hidden fields must never be required!
  }
]
```

To sync the database schema for file-defined fields, run:
```bash
RAILS_ENV=production bundle exec rake hroot:create_db_fields_for_custom_fields
```

