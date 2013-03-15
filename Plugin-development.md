## How a plugin is detected and activated

### v1.0.x

Vagrant checks installed gems for a file in its root lib path called `vagrant_init.rb` and requires it, if present.

### v1.1

Require "vagrant" inside your plugin gem. Then create a class that inherits from the dynamically determined plugin base class:

``` ruby
class MyPlugin < Vagrant.plugin(2)
  name "My Plugin"
end
```

The call to `name` will both name the plugin and register it with Vagrant's global plugin manager, activating any behavior the plugin provides.