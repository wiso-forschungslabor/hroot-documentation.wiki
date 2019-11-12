Most labs need to introduce some custom field definitions - hroot provides a simple mechanism for customization: You can add additional fields to the user table. At the moment, the following field types are supported:

- free text entry
- selection (one of n items)
- checkboxes
- date fields

Any other custom fields have to be implemented manually, we are happy to include your pull request.

Adding a custom field consists of 3 steps - you have to configure the field in order to allow hroot to show the new custom field in the UI and on the register page for users, you have to add a database column per custom field, and you have to provide the necessary translations for captions and values.

## Configuration of custom fields

Custom field definitions are placed in the config files (i.e. `config/environments/production.rb`), here are some example definitions:

    config.customfields = [
      # a custom mandatory text field named student_id
      { type: :text, name: :student_id },
    
      # a custom gender field with 3 options, meaning of values 1, 2 and 3 is determined by translations
      { type: :selection, name: :gender, db_values: [1, 2, 3] }

      # an optional birthday date field
      { type: :date, name: :birthday, required: false },
  
      # a language multiple selection field
      { type: :selection, name: :language, db_values: ["English", "French",  "German"], translate: false, store_multiple: true }
    ]

As you can see in this example, the property `config.customfields` is a list of Ruby hashes, each hash contains a custom field definition.

The following keys can be used to define custom fields:

__name__: The name of the custom field as Ruby symbol. This name is used to define the database column (which will be a combination of the prefix `custom_` and your field name), as well as the translation keys for all captions and texts necessary to display the UI for this custom field.

__type__: The type of the field as Ruby symbol. Currently, the following types are implemented: `:text`, `:selection`, `:date`, `:boolean`, `:bool`, `:yesno`, `:checkbox`, `:approval`

__translate__: Either `true` or `false` - determines if the values of a selection field are translated - default is `true`.

__db_values__: The values which will be stored in the database for a selection field - can be a list of numbers or a list of strings.

__required__: Either `true` or `false` - determines if the value is optional or required during registration - default is `true`.

__store_multiple__: Either `true` or `false` - for a selection field, determines whether a user can pick multiple values from a selection - default is `false`.

__other_option__: Either `true` or `false` - for a selection field, determines whether a user can pick an additional value "other" - this will then display a text field, where users can provide a textual value. Textual values are currently not searchable and do not show up in the backend search, this should  be improved in the future. Default is `false`.

__hidden__: Creates a custom field which is not included in the user-facing forms, so only admins and experimenters can see and manipulate it. Must not be mixed with `required: true`, default is `false`.

## Changes to the database

For each custom field, a corresponding database column (prefixed with `custom_`) must be created. This can be done with a helper task:

    rake hroot:create_db_fields_for_custom_fields

    # or for production environment

    RAILS_ENV=production rake hroot:create_db_fields_for_custom_fields

The following column types are used, depending on the field type:

| field type  | database column type |
| ----------- | -------------------- |
| `:text`        | `VARCHAR(255)` or `TEXT` |
| `:date`        | `DATE`                 |
| `:selection` | `VARCHAR(255)` or `TEXT` if your `db_values` are strings or if you want to allow multi-selection, or `INT` if your `db_values` are numbers and you don't allow multi-selection |
| `:boolean`, `:bool`, `:yesno`, `:checkbox`, `:approval`  |  `BOOLEAN`  |

## Providing translations

As soon as you have your configuration and your database columns in place, you can test the system (restart your server to apply changes to the configuration file) - you should both see your custom fields on the registration page and in the admin area when browsing users.

However, for captions and field values, translation strings are required. The easiest way to do this, is to browse through the system and identify the missing translations. You can set missing captions for labels and values on the translation page in the admin backend.

For a typical selection column, the following translation keys will have to be provided:

| translation key  | used in |
| ----------- | -------------------- |
| `activerecord.attributes.user.custom_[columnname]` | form captions |
| `search.links.[columnname]` | links for filters in admin backend |
| `search.titles.custom_[columnname]` | admin backend, column selection |
| `user.column_header.custom_[columnname]` | admin backend, column header| 
| `customfields.[columnname].value1`, `customfields.[columnname].value2`, ... | caption of value if your `db_values` are numbers |
| `customfields.[columnname].[string1]`, `customfields.[columnname].[string2]`, ... | caption of value if your `db_values` are strings, and the column should be translated |

Missing translations will be shown as `translation missing...` in the UI, so you can simply visit the pages of your hroot installation and provide translation keys as you find them.