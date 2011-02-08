You can install from source to get the bleeding edge of Vagrant.

Clone the git repository out into any directory.

    git clone https://github.com/mitchellh/vagrant.git

Then, install the gem (sudo may not be needed for the first command).

    sudo bundle install
    sudo rake install

Any previously installed version of Vagrant will be kept, while the one you just installed becomes active. When you want to switch back to the previously installed version, simply uninstall the development version.

    gem uninstall vagrant

Choose to remove  the ".dev" version.