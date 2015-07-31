```php
use CLIFramework\ChainedCommand;

class YourCommand extends ChainedCommand
{

    public $commands = [ 'MyApp\Command\FooCommand', 'MyApp\Command\BarCommand' ];
}