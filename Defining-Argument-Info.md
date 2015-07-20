Defining Command Argument Info
--------------------------------
In order to provide more information about your command, and generate
meaningful completion script, CLIFramework provides a way for you to define the
argument info of a command:

```php
namespace YourApp\Command;
use CLIFramework\Command;
class FooCommand extends Command {

    public function arguments($args) {

        $args->add('user')
            ->desc('user name')
            ->validValues(['c9s','bar','foo']);

        $args->add('repo')
            ->desc('repository')
            ->validValues(['CLIFramework','GetOptionKit']);
    }
}
```