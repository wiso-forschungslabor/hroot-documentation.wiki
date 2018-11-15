### Setting up a local repository

In this step, we will setup a local copy of the source code on your target machine. Please make sure, that you have a fork of the hroot repository. You should checkout your fork and use the master branch to setup the server. You can commit any modifications on your version to the master branch or any other branch of your fork, just be sure to never include any sensitive information like passwords.

Open a shell, change to the directory where you want to place the code and run the following command:

    git clone git@github.com:<your-github-account-name>/hroot.git

Now you have a local copy of the source code.

Next, cd into the hroot directory. RVM should now automatically choose ruby 2.0 and the hroot gemset (this is due to the files .ruby-version and .ruby-gemset in the hroot folder). Check this with

    rvm info

### Installing required gems


Now we can install the gems which are necessary to run hroot. We will use bundler for this, run:

    bundle install

This will take a minute or two, bundler will now fetch and install all necessary gems for hroot. If you have no installation of bundler, you can install it with 

    gem install bundler

To give you some background information here: The required gems of hroot are defined in the file Gemfile in the root folder of the hroot project. Since from time to time, gems are updated, the exact version of the installed gems are defined in the file Gemfile.lock. You can update gems yourself, but be careful, as newer versions migt break some features of hroot. It is best to just run bundle install, we will upgrade the gems from time to time and checkin a new version of the Gemfile and Gemfile.lock, This way, you can be sure to have a compatible set of gems.



### Setting up the database

#### Step 1: create empty databases

Now we need a database for our hroot installation. Be sure to have a running mysql server on your machine. The database access data is located in the file `config/database.yml`. Add your database user in this file, and add the url of your database server, as well as port information, in case you are running mysql on a non-standard port. If you only want to run the server in production mode, you can delete the development environment completely, however, we advise to also have a test database to be able to run the automated tests.

To create the empty databases, run

    rake db:create

    # or for production server

    RAILS_ENV=production rake db:create

This creates the empty databases, you can also create these manually using any mysql client. Note that all databases should be named `hroot_<environment name>` (hroot_development, hroot_test, hroot_production). This will only work, if your database user has the privileges to create databases, otherwise you have to create the databases manually using a mysql client.

#### Step 2: create the tables

To create the tables, run

    rake db:migrate

    # or for production server

    RAILS_ENV=production rake db:migrate

This will run all ruby scripts in db/migrate, creating all necessary tables.

#### Step 3: create a first user

Lastly we need an initial user, you can insert this data using

    rake db:seed

    # or

    RAILS_ENV=production rake db:seed


This will create a very first user with the email `admin@domain.net` and the password `admin_12345`

It should be very clear and self-explanatory, that you have to change the password of this user immediately, otherwise you will have a well known open account. Duh.

You should now be ready to start the server for the first time locally. Proceed to the next chapter: [[Starting a local server and running automated tests]]

