You can install from source to get the bleeding edge of Vagrant.

Clone the git repository out into any directory.

    $ git clone https://github.com/mitchellh/vagrant.git

If you don't have it installed yet, you'll need bundler ( http://bundler.io/ ) (depending on how you are working you might have to use sudo):

    $ [sudo] gem install bundler

Then, install the gem.

If you have a newer version of bundler it might be that vagran complains, because it needs an older version (e.g. dev version from august 2014 depends on bundler (<= 1.10.5, >= 1.5.2)) You can install the different version in parallel and call it explicitly:

    $ [sudo] gem install bundler --version "=1.5.2"

    $ cd /path/to/your/vagrant/clone
    $ bundle install

... or - if you installed an older version in parallel: you have to add the version number wrapped in underscores to the bundle call to use the specific version.

    $ bundle _1.5.2_ install

Finally:

    **WARNING** This fails with the same bundler error as before. 
    **TODO** Add instructions how to use older bundler version 
    $ sudo rake install

The dev version will now become the active Vagrant version.

If you want to switch back to the previously active version, simply uninstall the dev version.

    $ gem uninstall vagrant

Choose to remove  the ".dev" version.