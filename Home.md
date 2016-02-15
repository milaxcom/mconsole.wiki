# Welcome to Milax Mconsole wiki

## Table of contents

* [Installation guide](#download-package)
* [Extending guide](Extending-guide)
* [Changelog](/misterpaladin/mconsole/blob/master/CHANGELOG.md)

# Installation guide

## Download package

Download, install and configure latest [Laravel 5](http://laravel.com) application and it's dependencies.

Navigate to application directory and download milax/mconsole package.

```sh
$ composer require milax/mconsole
```

## Prepare for install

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

Extend your User model (`app/User.php`) with MconsoleUser:

```php
use Milax\Mconsole\Models\MconsoleUser;

class User extends MconsoleUser
{
    //
}
```

## Installation

Run mconsole installation command:

```sh
$ php artisan mconsole:install
```

## Updating

To update package run composer dependencies update and then mconsole installation command with `--update` option:

```sh
$ composer update
$ php artisan mconsole:install --update
```

# Extending guide

## Creating custom Mconsole sections

All custom controllers should be `resource` and extend `Milax\Mconsole\Http\Controllers\CMSController`.

Default `view()` helper function is replaced by `$this->view()` in `Milax\Mconsole\Http\Controllers\CMSController `, that will allow to overwrite package views by custom application views.

Views should be placed in `/resources/views/mconsole`.

To create section models you need to extend your model by Mconsole base model, for example Page model:

```php
# app/Page.php

namespace App\Page;

use Milax\Mconsole\Models\Page as BasePage;

class Page extends BasePage
{
    // ...
}
```

## Routing and middleware

To use Mconsole middleware add it to your `app/Http/Kernel.php` in `$routeMiddleware` array:

```php
# app/Http/Kernel.php

protected $routeMiddleware = [
    // ...
    'mconsole' => \Milax\Mconsole\Http\Middleware\MconsoleMiddleware::class,
];
```

```php
# app/Http/routes.php

Route::group(['middleware' => ['web', 'mconsole']], function () {
    // ...
});
```