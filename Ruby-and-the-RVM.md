hroot is implemented using [Ruby on Rails](www.rubyonrails.org), a web development framework based on the programming language [Ruby](https://www.ruby-lang.org).

Most linux versions already have a ruby version installed, but since hroot uses many third party extensions and packages (called 'gems' in the ruby world), it is the best choice to install a ruby version manager, which provides separation from your system ruby and the ruby that your hroot installation will use.

So the first step will be to install the [Ruby Version Manager RVM](http://rvm.io/). Please visit this site for installation instructions.

Once you have installed the rvm, check your installation with

    rvm info

You should get a bunch of information about ruby versions and installation paths of rvm.

Now we can install Ruby using RVM, we will use version 3.2.1:

    rvm install 3.2.1

The management of packages and third party extensions used by hroot is also much easier using the concept of gemsets: Gems (Packages and libraries in Ruby) can be installed into a gemset, which will only be used by hroot without interfering with your system ruby or other ruby applications on you server. For this to work, we will create an empty gemset:

    rvm gemset create hroot

After these steps, your installation of the RVM and Ruby should be complete - you can now use your custom ruby for hroot with the command

    rvm use 3.2.1@hroot

Run the following command to verify the correct version:

    ruby --version


