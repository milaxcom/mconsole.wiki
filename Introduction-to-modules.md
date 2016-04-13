## What is modules in Mconsole?

Modules in Mconsole are micro Laravel applications and have their own resources (controllers, routes, views, models, etc.). Mconsole installation requires only `milax/mconsole-base-components` package, wich have two modules `News` and `Pages`.

There are 3 module types:
 * base - module installed from package manager
 * custom - module created within laravel project
 * extended - module installed from package manager and extended by custom module

## How to create new modules

To create new custom module install Mconsole and then call artisan command: `php artisan make:module {ClassName}` - this command will create module inside `/app/Mconsole/` directory.

If you wish to extend base module (for example Pages or News) use module name as class name: `php artisan make:module Page`.

To develop module package run: `php artisan make:module --package`, this will create module in `/workbench` directory, set namespaces to `Milax\Mconsole` instead of `App\Mconsole`, and generates `composer.json` inside module directory.