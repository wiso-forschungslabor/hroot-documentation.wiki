### Setting up a local repository

In this step, we will setup a local copy of the source code on your target machine. Please make sure, that you have a fork of the hroot repository. You should checkout your fork and use the master branch to setup the server. You can commit any modifications on your version to the master branch or any other branch of your fork, just be sure to never include any sensitive information like passwords.

Open a shell, change to the directory where you want to place the code and run the following command:

    git clone git@github.com:<your-github-account-name>/hroot.git

Now you have a local copy of the source code.

Next, `cd` into the hroot directory. RVM should now automatically choose the latest ruby version and the hroot gemset (this is due to the files .ruby-version and .ruby-gemset in the hroot folder). Check this with

    rvm info

### Installing required gems

Gems are packages in the ruby world, and hroot relies on a number of these packages. We use `bundler` to manage these dependencies. Initially run `gem install bundler` to install this tool.

Now we can install the gems which are necessary to run hroot. We will use bundler for this, run the following command in your hroot folder:

    bundle install

This will take a minute or two, bundler will now fetch and install all necessary gems for hroot. On some systems you might experience error messages, but we are not able to cover all possible problems here. Usually any installation problem of gems can be quickly resolved by looking for an answer on stackoverflow.com, which has a large ruby on rails community. Also, most of the time a failing gem is simply due to missing dependencies which can be installed via aptitude or yum depending on your linux flavor.

To give you some background information here: The required gems of hroot are defined in the file Gemfile in the root folder of the hroot project. Since from time to time, gems are updated, the exact version of the installed gems are defined in the file Gemfile.lock. You can update gems yourself, but be careful, as newer versions might break some features of hroot. It is best to just run bundle install, we will upgrade the gems from time to time and checkin a new version of the `Gemfile` and `Gemfile.lock`. 

### Setting up the database

#### Step 1: create empty databases

Note: Skip this step, if you're updating an existing installation.

Now we need a database for our hroot installation. Be sure to have a running mysql server on your machine. The database access data is located in the file `config/database.yml` (the file 'config/database.example.yml' gives an example on the required fields). Add your database user in the database.yml-file, and add the url of your database server, as well as port information, in case you are running mysql on a non-standard port. If you only want to run the server in production mode, you can delete the development environment completely, however, we advise to also have a test database to be able to run the automated tests.

To create the empty databases, run

    rails db:create

    # or for production server

    RAILS_ENV=production rails db:create

This creates the empty databases, you can also create these manually using any mysql client. Note that all databases should be named `hroot_<environment name>` (hroot_development, hroot_test, hroot_production). This will only work, if your database user has the privileges to create databases, otherwise you have to create the databases manually using a mysql client.

#### Step 2: create the tables

To create the tables, run

    rails db:migrate

    # or for production server

    RAILS_ENV=production rails db:migrate

This will run all ruby scripts in db/migrate, creating all necessary tables.

If you're updating an existing installation, this command will run all the migrations necessary to adapt the database to the most current versions. Please backup your existing database beore running the migrations!

#### Step 3: create a first user

Lastly we need an initial admin user, you can insert this data using

    rails hroot:create_admin

    # or

    RAILS_ENV=production rails hroot:create_admin

If you are updating from an existing version, please verify that your database does not contain the default admin user anymore - previous versions of hroot allowed to create an admin user with an initial password, and some administrators of hroot have not changed the password of this initial user.

Please run `RAILS_ENV=production rails hroot:remove_default_admin` to remove this admin account if you're not sure. In case you have changed your admin account password properly, you can skip this step.

This script will ask you about the credentials of your admin user and create the user in the database - thanks @cessor for this contribution.

You should now be ready to start the server for the first time locally. Proceed to the next chapter: [[Starting a local server and running automated tests]]

#### Step 4: create an application secret

A secret is a cryptographic key which is used for encryption of cookies and other important pieces of data. You have to create a secret config file and create a secret key in order to run hroot in production.

You can find an example for a secret config file in `config/secrets.example.yml`. Copy this file to `config/secrets.yml` and add your keys to the file. You can generate a random secret key with the command `rails secret`.

For more information see https://guides.rubyonrails.org/security.html#encrypted-session-storage.
