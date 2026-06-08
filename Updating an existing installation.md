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

### Updating Ruby and Gems

When upgrading to `hroot` v4.0 (Hamburg Development 2502), you must upgrade Ruby from `3.2.1` to **`3.3.6`**.

#### Option A: If Using Docker (Recommended)
If you deploy using Docker, **you do not need to manually install Ruby or update Rails on your host machine.** The `Dockerfile` inside the repository is pre-configured with the correct Ruby `3.3.6` image.
*   Simply rebuild your containers to apply the update:
    ```bash
    docker compose down
    docker compose up --build -d
    ```

#### Option B: Manual Installation (using RVM)
If you deploy manually on bare metal or a virtual machine:
1.  **Install Ruby 3.3.6**:
    ```bash
    rvm install 3.3.6
    rvm use 3.3.6 --default
    ```
2.  **Update Bundler and Install Gems**:
    ```bash
    gem install bundler
    bundle install
    ```

#### Option C: Rails Update
The Rails framework update (to Rails `8.1`) is defined inside the `Gemfile` and is applied automatically during `bundle install`.
*   After the bundle installs, verify and apply the new Rails configurations:
    ```bash
    bundle exec rails app:update
    ```
    *Note: When prompted to overwrite existing files (like `routes.rb` or environment files), be careful and select `d` to view differences. Do not overwrite custom modifications.*
*   A new file `config/initializers/new_framework_defaults_8_1.rb` will be added to safely toggle Rails 8.x features.



### Merging the code updates with your source

If you have made substantial code changes, you can add the github repository of hroot as a remote using git and fetch/merge the code of the new version with your code. Be aware that this is a bit advanced and might result in merge conflicts, which have to be resolved manually.

First be sure that you have committed all your changes to your local clone of your fork. To update your fork, you have to add our github repository as a remote repository (usually named `upstream`), github provides the necessary documentation:

https://help.github.com/articles/configuring-a-remote-for-a-fork/

After configuring the remote repository, you can fetch and merge the changes into your codebase. Again, github provides detailled instructions to do this:

https://help.github.com/articles/syncing-a-fork/



