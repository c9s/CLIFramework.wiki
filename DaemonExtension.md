CLIFramework provides an out-of-box extension feature to help you write less code. You can mount extensions to your cliframework application.

There are two types of extension:

1. CommandExtension
2. ApplicationExtension

`CommandExtension` binds to a command while `ApplicationExtension` binds to an application.

## DaemonExtension

DaemonExtension helps you define a command that can be run as a background process.

To use DaemonExtension, simply adds few lines to your init method:

```php
    public function init()
    {
        $service = $this->getApplication()->getService();
        $this->addExtension(new DaemonExtension($service));
    }
```
