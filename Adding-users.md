Adding users can be done in two ways: Users can sign up for themselves, and you can add users manually.

### Registering as a user

Registering in hroot as an experiment participant is easy - just guide your users to the registration page (&lt;your site url&gt;/register). Users have to have a unique email address, they have to pick a password and repeat it, and they have to provide all data fields marked as mandatory (in the official version these fields are first name, last name, gender and student number, but this is configurable).

After providing all necessary data, users will have to confirm their email by visiting the url they receive in the confirmation email.

After registration and confirmation, users can log in and signup for sessions of experiments they were invited for.

The content of the start page can be configured manually, if you want to link to the registration page, simply the following link in the start page HTML:

    <a href="/register">Register now!</a>

You can edit the start page content in _Settings_ / _Texts_

### Adding users manually

As an admin, you can add new users manually without the confirmation email loop. Just click on the "Users" item in the admin menu and click "New user" on the top of the page. Fill in all necessary information and click "save" to create the user. Manually created users can log in immediately, there is no confirmation of email address, so be sure you enter the correct email address, as there is no check whether the email exists using a confirmation email.

When you manually create a user, you also have to specify a password for that user. Please provide this initial password in a safe manner - do not send passwords via email, the best way is to tell the password to the user in person. As soon as the user logs in, the password can be changed in the account settings.

### CSV User Import (Mass-Import)

For importing a large number of users at once (for example, migrating from a legacy system or registering a specific cohort), administrators can use the **CSV Import** feature:

1.  **Access the Import Tool**: Navigate to the **Users** management section in the admin menu and click the **Import Users** button.
2.  **File Format**: 
    *   Upload a standard CSV file (supported delimiters: comma `,` or semicolon `;`).
    *   The file should ideally contain a header row defining the column names.
3.  **Column Mapping**: After uploading, you will be presented with a mapping interface. You must map the CSV columns to the corresponding hroot user attributes:
    *   *Mandatory fields*: Email, First Name, Last Name (or as defined in your site configuration).
    *   *Optional fields*: Gender, Matriculation number, Phone number, and any defined custom profile fields.
4.  **Duplicates & Conflict Handling**:
    *   The system uses the email address as a unique identifier.
    *   If a CSV row contains an email address that already exists in hroot, the import will flag a conflict and skip the duplicate, keeping the existing database record intact.
5.  **Import Options**:
    *   **Send Invitation/Activation Email**: You can toggle whether imported users should automatically receive an email prompting them to set their password.
    *   **Activation Tokens**: The system generates a unique activation token for each imported user. If email invitations are disabled, administrators can export these tokens to distribute them manually.
6.  **Preview & Validation**: 
    *   Before committing, review the preview grid displaying the first few rows of the parsed data.
    *   Any validation errors (e.g. invalid email format) will be displayed as warnings.
7.  **Execution**: Click **Commit Import** to write the records to the database. Once done, a summary report showing the number of successfully imported users, warnings, and skipped duplicates will be displayed.


