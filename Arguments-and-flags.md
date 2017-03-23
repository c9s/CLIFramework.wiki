## Arguments and Flags additional info

### Arguments and flags position matters a lot!

for example if your command or sub-command has an option but not the host app

`app -v command subcommand arg1`

Will generate an exception `GetOptionKit\Exception\InvalidOptionException`

Likewise if a sub-command has an option but not a command, then it's going to generate the above exception if you try

`app command -v subcommand arg1`

This may seem intuitive but it generated many headaches for me when learning CLIFramework.