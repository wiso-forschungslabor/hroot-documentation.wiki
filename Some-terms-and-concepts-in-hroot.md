### Users and roles

Users in hroot are categorized in three roles:

- _Users_ are typically participants of experiments. They signup to hroot using a register page, they confirm their email address, and then they wait for invitations to experiments. Once they are selected and invited to experiments, they can interact with hroot to register for experiments and to choose their experiment sessions.

- Administrators (probably you) have access to all parts of the system. They can browse the user database, activate and deactivate users, send messages, create experiments and sessions and more. You should only give selected team members administrative access

- Experimenters have limited privileges on their own experiments. They can only send messages to users in their experiments, and they don't have access to some parts of the system.

### Experiments and Sessions

Experiments are the core of the hroot system. An experiment has assigned users (people who will get invited, but don't necessarily participate), participants (people who actually participate in a session) and experimenters (people who can change experiment settings, manage sessions and interact with the participants). At the moment, only administrators can create experiments, but we might add a "request experiment" workflow later.

An experiment consists of one or more sessions, each session has a number of participants and a definitive time and location. Invited users can choose a session and experimenters can keep track of people who showed up, people who didn't show up and a number of other variables.

A typical experiment has the following lifecycle: 

- The experiment is created, basic settings are entered
- The sessions are created and planned
- Users are selected for the invitation process based on various criteria
- invitations are mailed to the users and the session registration is opened
- users visit the website using a link in the invitation email and sign up for experiments
- at some point, the session registration might be closed, if the sessions are full
- 1 or 2 days in advance, the participants of a session are reminded via email
- people show up to sessions
- all sessions are finished, and experimenters keep track of the participants

Most of these steps are supported by hroot.

### Cron-Jobs

To send out emails (notifications, invitations, reminders), a background task must be installed on the hroot server. This is called a cron job. It is a small script which is executed every 5 minutes and sends out emails and performs a few maintenance tasks.

### Emails in hroot

Many of the emails in hroot can be configured (invitation emails, reminder emails). To personalize emails you can use a couple of variables to insert links, session times and user names into emails. Be aware that although the system interface can have different languages, we don't store the users language in the database. Emails are always in one language, and you have to be careful to use the correct variable for session dates, since the english date format differs from the german date format. If you want to send emails to a multilanguage group, you should send out emails containing your text in two languages.

### Configurable custom fields

In the current version of hroot, we have included a mechanism to extend the database with your own field. We currently support text fields, selection fields (1 of n / n of m value selection) and date fields. The use of the custom fields requires quite a bit of configuration mainly due to internationalization. Currently this feature is not very sophisticated, but it's a start, and we will improve it over time.

Many of the fields which are included in the base version of hroot are already using this mechansmm, so it is also easy to remove fields you don't need. We have chosen the current field set, as it is the field set which orsee used.

### File uploads

The current version of hroot also has a file upload mechanism. This is currently restricted to administrators, we will improve this feature in the next versions. As an administrator, you can upload files to experiments and sessions and share them with other administrators.
