## LineIndicator

```php
use CLIFramework\Debug\LineIndicator;

$indicator = new LineIndicator;
echo PHP_EOL, $indicator->indicateFile(__FILE__, __LINE__);
```

## ConsoleDebug class

```php
use CLIFramework\Debug\ConsoleDebug;

echo ConsoleDebug::dumpRows($pdo->fetchAll());

echo ConsoleDebug::dumpException($e);
```