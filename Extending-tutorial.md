## Extending Mconsole Page section

Before you start this tutorial you need to [install package](home#installation-guide) and add [Mconsole middleware](Extending-guide#routing-and-middleware) first.

### Routing

Start with overwriting Mconsole routes:

```php
# app/Http/routes.php

Route::group(['prefix' => 'mconsole', 'middleware' => ['web', 'mconsole']], function () {
    Route::resource('/pages', 'PagesController');
});

```

_You can see all mconsole routes by executing artisan command: `php artisan route:list --path=mconsole`._

### Controller

Create a new controller:

```sh
$ php artisan make:controller PageController --resource
```

Extend it with PageController from Mconsole package:

```php
# app/Http/Controllers/PageController.php

use Milax\Mconsole\Http\Controllers\PageController as BasePageController;

class PageController extends BasePageController
{
    /**
     * Your custom index method.
     */
    public function index()
    {
        // This will load view from resources/views/mconsole/pages/ in APP, not from package
        $this->view('mconsole.pages.list');
        // To load view from Mconsole package, use $this->view('mconsole::mconsole.pages.list');
    }

}
```

## View

Create a view file in `resources/views/mconsole/pages/list.blade.php`:

```html
@extends('mconsole::app')

@section('title', 'Pages | Mconsole')

@section('content')
    <div>Your custom page content</div>
@endsection
```

***

That's it!

You can also create new sections, without extending existing.