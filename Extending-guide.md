## Creating custom Mconsole sections

You can [see tutorial](Extending-tutorial) to get started or read this document.

All custom controllers should be `resource` and extend `Milax\Mconsole\Http\Controllers\CMSController`.

Default `view()` helper function is replaced by `$this->view()` in `Milax\Mconsole\Http\Controllers\CMSController `, that will allow to overwrite package views by custom application views.

Views should be placed in `/resources/views/mconsole`. To use views from package, use `mconsole::viewname`.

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