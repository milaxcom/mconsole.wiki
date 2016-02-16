# Welcome to Milax Mconsole wiki

## Table of contents

#### General
* [Installation guide](#download-package)
* [Changelog](/misterpaladin/mconsole/blob/master/CHANGELOG.md)

#### Usage
* [Extending guide](Extending-guide)

#### Customizing
* [Creating menus](Creating-menus)
* [Blade directives](Blade-directives)

# Installation guide

## Download package

Download, install and configure latest [Laravel 5](http://laravel.com) application and it's dependencies.

Navigate to application directory and download [milax/mconsole](https://packagist.org/packages/milax/mconsole) package.

```sh
$ composer require milax/mconsole
```

## Prepare for installation

Add Service Providers to config/app.php:

```php
'providers' => [
    // ..
    Milax\Mconsole\Providers\MconsoleServiceProvider::class,
    Collective\Html\HtmlServiceProvider::class,
],
'aliases' => [
    // ..
    'Form' => Collective\Html\FormFacade::class,
    'Html' => Collective\Html\HtmlFacade::class,
],
```

***

Extend your User model (`app/User.php`) with [`Milax\Mconsole\Models\MconsoleUser`](https://github.com/misterpaladin/mconsole/blob/master/src/Milax/Mconsole/Models/MconsoleUser.php):

```php
use Milax\Mconsole\Models\MconsoleUser;

class User extends MconsoleUser
{
    //
}
```

***

Add `/public/massets` to your `.gitignore` file.

## Installation

Run mconsole installation command:

```sh
$ php artisan mconsole:install
```

## Updating

To update package run `composer update` and then `php artisan mconsole:install --update` option:

```sh
$ composer update --no-scripts
$ php artisan mconsole:install --update
```

The `--update` option will not prompt for any user input so it is safe for CI.