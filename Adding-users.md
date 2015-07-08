## Adding users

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

