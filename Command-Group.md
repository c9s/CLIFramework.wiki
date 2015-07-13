Command Group can group your commands into groups, these groups will be put in the help page in different sections:

To define command groups, simply write:

```php
    public function init() {
        $this->commandGroup('General Commands', ['foo', 'bar']);

        $this->commandGroup('Database Commands', ['create-db', 'drop-db']);

        // register commands in group with specified command class name
        $this->commandGroup('More Commands', [
            'foo' => 'WhatEver\MyCommand\FooCommand',
            'bar' => 'WhatEver\MyCommand\BarCommand'
        ]);
    }
```