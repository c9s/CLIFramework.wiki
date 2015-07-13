CLIFramework provides an out-of-box extension feature to help you write less code. You can mount extensions to your cliframework application.

There are two types of extension:

1. CommandExtension
2. ApplicationExtension

`CommandExtension` binds to a command while `ApplicationExtension` binds to an application.

## DaemonExtension

DaemonExtension helps you define a command that can be run as a background process.

To use DaemonExtension, simply adds few lines to your init method:

```php
use CLIFramework\Extension\DaemonExtension;
use CLIFramework\Command;

class MyCommand extends Command 
{

    ...

    public function init()
    {
        $this->addExtension(new DaemonExtension);
    }

}
```

## Create your own CommandExtension

Here is a minimum command extension example:

```php
<?php
namespace CLIFramework\Extension;
use CLIFramework\Extension\CommandExtension;

class MyAppExtension extends CommandExtension
{
    public function isAvailable()
    {
        return true;
    }

    public function options($opts) {
       $opts->add('verbose', '.....');
    }

    public function arguments($args) {
       $args->add('user');
    }

    public function prepare() { $this->logger->info("extension preparing"); }

    public function execute() {
        $this->logger->info("extension executed"); 
        $this->command;  // the binded command object
    }

    public function finish()
    {
        $this->logger->info('finishing...');
    }
}
```
