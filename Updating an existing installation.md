## Updating an existing installation

**Read this first: Before you make any changes to an existing installation, please make a complete copy of a) the database of your installation (via a mysql client or `mysqldump`) and b) your complete source folder.**

Updating an existing is similar to installing hroot - depending on how many changes you made to the original code you can do an update in the following ways:

### Reinstalling hroot, reusing the existing database

If you haven't made many changes except some configuration files, it might be the easiest to clone the new version from github, copy over the relevant lines from the main settings files (database.yml and config/production.rb). In this case..

- plan some downtime in your lab
- save your database and code folder to a secure location
- proceed with the [[Installation]] instructions (skip the database setup and instead reuse your existing database)

Note: the content and naming of variables in config files might change between versions, so it's best to not copy over whole config files, but rather to work through the different items in the config files.

Since the database usually evolves and adds new columns and tables, you will have to run `rake db:migrate` (or `RAILS_ENV=production rake db:migrate` in case you have multiple environments) to update your database to the latest version. It is crucial to have a backup before running this script in case of problems!

### Updating ruby and gems

When installing a new version of hroot, chances are high that you should also install a current version of ruby - as of time of writing, the current ruby version is 2.5.3, please use `rvm` or your preferred method of installation to update your ruby version.

Along with an update of ruby, you will have to update the gems necessary to run hroot. This can be done by running `bundle install` in your hroot folder (and if bundler is not installed, run `gem install bundler`).


### Merging the code updates with your source

If you have made substantial code changes, you can add the github repository of hroot as a remote using git and fetch/merge the code of the new version with your code. Be aware that this is a bit advanced and might result in merge conflicts, which have to be resolved manually.

First be sure that you have committed all your changes to your local clone of your fork. To update your fork, you have to add our github repository as a remote repository (usually named `upstream`), github provides the necessary documentation:

https://help.github.com/articles/configuring-a-remote-for-a-fork/

After configuring the remote repository, you can fetch and merge the changes into your codebase. Again, github provides detailled instructions to do this:

https://help.github.com/articles/syncing-a-fork/



