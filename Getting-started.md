## Installation

Via Composer

``` bash
$ composer require rossity/laravel-json-api-scaffolder
```

## Commands

### Create a new model config file
``` bash
$ php artisan scaffold:config {model}
```
* Creates a config file at `scaffolding/Modelname.php`
* {model} should be the Study/Pascal formatted ModelName
* Will give you prompts on the creation of your model and scaffolds


### Scaffold the application based on the config files located in `scaffolding/`
``` bash
$ php artisan scaffold:application
```
* Scaffolds the application, placing the files where they should go
* Overwrites files if they already exist (except for migrations), so be _**very**_ careful with this command
* Prints routes to the console, for easy copy + pasting to your API routes file