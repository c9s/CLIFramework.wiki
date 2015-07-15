CLIFramework let you register your commands in the `init` method. However, if you have many commands, and some commands are from elsewhere, e.g. external packages. You might want to take a look at the command autoloading feature.

Command autoloading let you not to write command registration code. It scans the files under a specific namespace directory, translate class names into command names and register them to their parent command automatically. for example:

    src/MyApp/Command/FooCommand.php  => becoming 'foo' command in 'MyApp'
    src/MyApp/Command/BarCommand.php  => becoming 'bar' command in 'MyApp'
    src/MyApp/Command/FooBarCommand.php  => becoming 'foo-bar' command in 'MyApp'

To enable command autoloading, simply add a property `protected $commandAutoloadEnabled;` in your CLIFramework\Application class:

```php

namespace MyApp;
use CLIFramework\Application;
class Console extends Application {
    protected $commandAutoloadEnabled = true;
}
```

Then the init method from `CLIFramework\Application` will work for you, here is the init method in `CLIFramework\Application`:

```php
    public function init()
    {
        if ($this->isCommandAutoloadEnabled())
            $this->autoloadCommands();
    }
```

There are two methods you can change the property, they are:

```php
$app->enableCommandAutoload();
$app->disableCommandAutoload();
```