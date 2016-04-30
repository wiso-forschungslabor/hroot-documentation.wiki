It is time to explain some concepts to give you a broad view of different parts of the system. This page aims at giving you an overview of where to look and what to expect. You can find more detailed information to some of the topics in later chapters. It might be convenient to have a local copy of the code to navigate through it, see [[Getting the source, Gem installation and database setup]] to learn how to clone your github fork.

## Rails concepts

### Directory structure

Every project developed with Ruby on Rails has a fixed directory structure. The hroot project has the same organisation. These are some folders and their contents:

- _app_: contains the application code. This folder is further structured in _controllers_ (application logic), _models_ (database access), _views_ (templates for all viewable pages) and _assets_ (Javascripts, CSS-files)
- _config_: contains all configuration files
- _db_: contains the description of the database (in form of _migrations_)
- _log_: contains log files (useful for debugging!)
- _test_: contains automated tests
- _public_: contains public assets (i.e. images)
- _uploads_: contains all uploaded files (not Rails standard, but added by hroot) 

You can see another overview on this page: http://guides.rubyonrails.org/v3.2.14/getting_started.html#creating-the-blog-application

### Environments and Configurations

Rails applications can run in different environments - that means the code is the same, but the configuration of the application is (very) different. Typically, a rails app runs in one of the following environments:

- _development_: The server is configured for development, meaning that on every reload of a page the code is reinterpreted. This is slow, but convenient for developers, who only have to reload a page to see changes in the code. The database typically contains a few test entries. Mails are not sent to actual users, and assets like javascripts or CSS style files are not compressed for performance.

- _test_: This environment contains configurations for automated tests. The test database is __destroyed and recreated__ for each run of the test suite, so be careful to always use a different database for the test environment.

- _production_: In this environment, the server is optimized for speed. Code is cached and not reloaded per page request, Javascripts and CSS are compressed for faster downloads. Page caching might be used, and emails are actually sent out to real users.

The configuration files for the different environments can be found in the folder [config/environments](https://github.com/wiso-forschungslabor/hroot/tree/master/config/environments). You can add more environments if needed, for example a staging environment for a test server close to the production environment to preview development changes to a wider audience.

### Gems, Gemfile and Bundler

Packages and external add-ons are called gems in the ruby world. hroot uses many of those, for example [devise](https://github.com/plataformatec/devise) for login and authentication, or [haml](http://haml.info/) as a template language. You can find a list of all gems in the [Gemfile](https://github.com/wiso-forschungslabor/hroot/tree/master/Gemfile). Gems are installed and updated with a tool called bundler, which reads the Gemfile, downloads and installes the necessary gems and keeps track of versions in the file Gemfile.lock (please NEVER edit this file).

### Internationalization (I18n)

hroot uses the rails i18n framework, meaning that all text strings are stored in languages files (in .yml format). This way the user can choose the interface language, and it is fairly easy to add more languages. See [config/locales/en.yml](https://github.com/wiso-forschungslabor/hroot/blob/master/config/locales/en.yml) for an example. Currently, we have locales for English and German, we are more than happy about additional locales, please contribute if you have the time.

### rake

Rake is the ruby build tool, you can compare it to make in the C world or ant in the Java world. We will use rake in the shell to perform tasks like database creation and migration or asset compilation. You can get an overview of all tasks if you run

    rake -T

in your hroot home folder.

### Assets and asset compilation

Rails supports a concept called asset compilation. That means that in production mode, all Javascript and CSS files are minimized by removing all whitespace characters (and many other optimizations). This effectively makes files unreadable, but they are a lot smaller and can be transmitted faster. When you run hroot in production mode, you have to run the asset compilation to have styles and javascript support. If you can't see images or many buttons are unresponsive after installation, you might have to run the asset compilation.

### Migrations

In rails, a database migration is a small script that creates tables, updates and alters them and performs necessary changes to data in case a new feature requires changes in the databases. Over the time, [quite a few migrations have accumulated](https://github.com/wiso-forschungslabor/hroot/tree/master/db/migrate). These migrations have to be executed on installation to create the hroot database

### Webservers

To run hroot in production mode, a webserver is required. For testing purposes, a small server (webrick) is included in rails, so it is possible to start the application locally for testing. However, in a production environment a webserver with rails support is needed. There are a couple of options out there, we recommend using Apache or Nginx together with [Phusion Passenger](https://www.phusionpassenger.com/). You can think of passenger as a module for Apache which enables running Rails projects, similar to mod_php, which enables Apache to run PHP.

Another popular server option is [unicorn](http://unicorn.bogomips.org/), in this case Apache serves only as a proxy.

### Capistrano and deploys

Capistrano is a deployment tool which helps you getting your local hroot code to a server. If you plan to develop features for hroot, it is a good idea to get used to capistrano. If you just want to install hroot and use it as a user, capistrano is a bit too much, so just skip the capistrano sections

## Hroot concepts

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

