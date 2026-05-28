# Settings

## Options tab

### Status of cron jobs

There are a few cron jobs configured during installation. These cron jobs are executed automatically every few minutes. For the three most important cron jobs there is a status displayed on the options tab in settings. These are green when the cron jobs have been executed in the last 10 minutes and red otherwise. If they are red, there is a problem which can not be solved from within hroot. If the status does not become green after a reload, please contact your server administrator.

The "Invitation mailing" cron job sends out the invitation mailings when the process is started for any experiment. The status does not contain any information if actually any invitation was send in the last 10 minutes, it does only state if there would have been send invitations if there were any to send. Not having to send invitations because there is no invitation process running or ending an invitation process because there are no more free seats, is completely expected behaviour within this job, therefore it will stay green. 

The "Mail queue" cron job sends out all the messages to users or groups of users send with the "send message to ..." functions in user lists. The status again just indicates if the job has been run, not whether it has actually send any mails.

The "Session reminder" job is responsible for sending out the session reminders. It works in the same way as the other status indicators. The status just signals if the job was run, not if there are any reminders to be send, therefore if the reminders were not turned on, the status will keep green even if there were no reminders to send.

### Default privileges

With the default privileges you can define a set of privileges every experimenter should get when they are assigned to an experiment. Usually there are a set of actions the experimenter should be able to do within hroot. If you set the according privileges here, you will save yourself a few clicks every time adding a experimenter to an experiment. It is possible to remove these default privileges once an experimenter is assigned to an experiment. Therefore it is possible to override these settings on an individual basis.

## Duplicate accounts

The system automatically checks for duplicate Accounts based on first and last name. Only active accounts, in terms of "not marked as deleted", will be shown. The Accounts are sorted alphabetically. Displayed information is: Role, Email, Course of Studies, #N (for Number of No-Shows), #P (for Number of Participations) and the registration date.

It is possible to open the participant’s page directly and compare other relevant information such as student number. In case of two accounts belonging to the same user it is possible to delete one of them (or both) via the edit button on the participant’s page. 

Since deleted users are not included in the comparison, it is not possible to check if a user you have excluded from the pool has registered again with another email.

## Location management & Buildings

The tab "Locations" in the settings section allows defining, editing and deleting locations and buildings that can be used for sessions.

### 1. Buildings (Gebäude)
Starting with version 4.0, laboratories can group individual rooms or testing locations under specific physical **Buildings**.
- **Management**: A new sub-page or tab allows defining building names and addresses.
- **Association**: When editing or creating a location, administrators can assign it to a building.
- **Mail Integration**: Email templates support the placeholder `#location_building` to output the name of the building associated with the session's location automatically.

### 2. Locations (Räume/Standorte)
The list shows all locations that have been defined. Locations have a name and a description. As of version 3 the name should be short as it is used at many places for quick overview. The description can have all the detailed information, like how to get to the location. 

#### Creating locations
The button “create new location” opens a simple form, where one can submit the name, the building association, and the description. The edit button opens a similar form filled with the previously saved data.
Locations can be set active or inactive. Only active locations can be chosen for sessions or bookings. All changes must be saved by clicking on “save”.

#### Deleting locations
Locations can only be deleted if they are not in use for any session or booking. If you need to keep a location for documentation purposes, but want to remove it from the list of possible locations you can set it to inactive by unchecking the box "Location is active" on its edit page.


## Default email texts

On the "Emails" tab there can be defined a set of default emails. These default emails are used when creating an experiment to pre fill the experiment emails with these defaults. Changing the defaults **will not** change any email text in existing experiments.

How to build a template for these emails is explained in [sending out messages](https://github.com/wiso-forschungslabor/hroot-documentation/wiki/Sending-messages)

It is possible to predefine here:

-	Email for experiment invitation

	This text will be set as "Invitation email" on the experiments "Email texts" page during experiment creation. It will be used during the invitation process.

-	Email for registration confirmation

	This text will be set as "Confirmation email" on the experiments "Email texts" page during experiment creation. It will be send to a participant after they signed up for a session.

-	Reminder email

	This text will be set as "Reminder email" on the "Experiment reminders" page during experiment creation or in the "Session reminders" tab during session creation. It will be used at a set interval before the start of the session to remind the participants of the session they signed up for.

-	Reminder email for session completion

	This text is an exception to the rule, since it can not be set per experiment. This text is used directly to send experimenters a reminder to document the participation status for the sessions of their experiment.

-	Email for activation invitation after import

	This text is deprecated and explained in the installation manual. 

-	Email for waiting list notification

	This text is set as "Email for waiting list notification" on the experiments "Email texts" page during experiment creation. It is used to send a notification to all the users in the waiting list of a session once a seat will get available.

## Texts

On the texts tab you can define the texts available to the public or all users to connect hroot to your lab. Each of the text can be defined in English and German. You have to define them in all the languages which are made available to the users during the installation of hroot.

As of version 3 all texts support HTML tags and have to be formatted with these.

The texts are:

-	Text for Terms and Conditions

	The terms and conditions are shown to every user during registration and have to be confirmed in order to create an account in hroot. You should include your lab rules and data and or privacy policy here.

-	Welcome text for users

	The welcome text is shown to participants after they login into hroot.

-	Site credits and contact information

	The sites credits and contact information are available with a link at the bottom of every page. The text you define here is included at the top of that page above the "Developers and Software" part. The later is not editable

- Text on start page

	This text is displayed in the center grey box on the start page of hroot. You can keep this simple and welcoming or link to important information.

	To include a "Register now" button as in Hamburg use this code:
			
		<a class="btn btn-primary btn-large" href="/register">Register now</a>

	Eventually you have to change the href part to point to your actual register page based on your actual configuration.

---

## Site Settings (Features & Languages)

Starting with version 4.0, a new **Site Settings** administration panel simplifies enabling, disabling, and configuring core systems.

### 1. Feature Switches
Administrators can toggle major modules on or off directly through the UI.
- **Kimai Integration**: Toggles the external Kimai time tracking integration.
- **Staff Tasks & Availabilities**: Toggles the staff scheduling and task management features.
- **Usability Status**: Enforces rules regarding scientifically usable participations.
- **Push Notifications**: Enables/disables web push notifications for invitations, reminders, or warnings.
- **Cash Registers (Finances)**: Enables or disables the lab cash boxes, coins tracking, and cash register transaction log.
- **Banking & Advances**: Toggles participant banking fields and payment advances tracking.
- **Matriculation Verification**: Enables matriculation verification workflows.

### 2. Usable Languages
Allows selecting which languages are active on the site (e.g. English, German, French, etc.) from the site settings, enabling or disabling the language selector for participants.

### 3. SMS Gateway Settings (sms-gate.app)

To send reminders or notifications via SMS, `hroot` integrates with the `sms-gate.app` API.
- **SMS Gateway Toggles**: Enable or disable first/second SMS reminders.
- **Interception Mode**: In non-production environments, SMS sending can be set to interception mode to prevent actual transmission while keeping debug logs.
- **Custom SMS**: Allows experimenters to send custom text messages to participants directly from the actions dropdown.