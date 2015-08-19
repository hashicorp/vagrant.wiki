You can install from source to get the bleeding edge of Vagrant.

Clone the git repository out into any directory.

    $ git clone https://github.com/mitchellh/vagrant.git

If you don't have it installed yet, you'll need bundler ( http://bundler.io/ ):

    $ sudo gem install bundler

Then, install the gem.
    $ cd </path/to/your/vagrant/clone>
    $ bundle install
    $ sudo rake install

The dev version will now become the active Vagrant version.

If you want to switch back to the previously active version, simply uninstall the dev version.

    $ gem uninstall vagrant

Choose to remove  the ".dev" version.