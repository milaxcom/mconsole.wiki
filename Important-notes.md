## Controllers

* All custom controllers should extend `Milax\Mconsole\CMSController`.

## Views

* Default `view()` helper function is replaced by `$this->view()` in `Milax\Mconsole\CMSController`, that will allow to overwrite package views by custom application views.

## Middleware

To use Mconsole middleware add it to your `app/Http/Kernel.php`:

```php
protected $routeMiddleware = [
    // ...
    'mconsole' => \Milax\Mconsole\Middleware\MconsoleMiddleware::class,
];
```