Completion generator is the killer feature of CLIFramework. It compiles the information in your application and commands into zsh/bash completion script in second.

CLIFramework completion generator supports command argument completion, command name completion, sub-command name completion and command option completion.

Adding Completion Support
-------------------------

To help completion generator work, you need to provide more information in your command classes.

### Argument Info

You need to define what argument does this command take, and what's the type of argument, file path? directory name? ip? email address? or is the argument optional? these helps the completion generator generates the right script for you.

Here is an example of Argument Info. (from phpbrew):

```php
<?php
namespace PhpBrew\Command;
...
class InstallCommand extends Command
{
    ....

    public function arguments($args) {
        $args->add('version')->suggestions(function() {
            $releaseList = ReleaseList::getReadyInstance();
            $releases = $releaseList->getReleases();

            $collection = new ValueCollection;
            foreach($releases as $major => $versions) {
                $collection->group($major, "PHP $major", array_keys($versions));
            }

            $collection->group('pseudo', 'pseudo', array('latest', 'next'));

            return $collection;
        });
        $args->add('variants')->multiple()->suggestions(function() {
            $variants = new VariantBuilder;
            $list = $variants->getVariantNames();
            sort($list);
            return array_map(function($n) { return '+' . $n; }, $list);
        });
    }

```

In the above example, you shall find out that the value generator doesn't have to be written in ugly zsh, you can just write your favorite PHP code to generate completion results!

When you set closure as the value generator to suggestions/validValues accessor, the closure will be executed every time completion function is invoked. The completion items will be retrieved from meta command (see `CLIFramework\Command\MetaCommand`). If you want the suggestion to be compiled statically, you can just pass plain array to suggestions/validValues accessor.

### Options

Options can also help the completion generator work. here is an example of using it.  (CLIFramework uses GetOptionKit for command option parsing)

```php
    /**
     * @param \GetOptionKit\OptionCollection $opts
     */
    public function options($opts)
    {
        $opts->add('build-dir:','Specify the build directory. '
            . 'the distribution tarball will be extracted to the directory you specified '
            . 'instead of $PHPBREW_ROOT/build/{name}.')
            ->isa('dir')
            ;
        $opts->add('f|force', 'Force the installation (redownloads source).')
            ->defaultValue(false)
            ;

    }
```

For more detail, please see GetOptionKit (https://github.com/c9s/GetOptionKit)


