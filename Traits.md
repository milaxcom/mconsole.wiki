# Controller Traits

Use traits with backslash:
```php
use \Redirectable, \Uploadable;
```

## Redirectable

Automatically redirects you after CRUD operations in resource controllers, shows flash message with CRUD status.

Controller must have `protected $redirectTo` property with url to redirect on.

```php
use \Redirectable;

protected $redirectTo = '/mconsole/users';

```

## Paginatable

Automatically creates pagination for given model with defined table headers.

```php
use \Paginatable;

protected $model = 'App\User';
protected $pageLength = 20;

public function index()
{
    return $this->paginate('mconsole::users.list', function ($item) {
        return [
            '#' => $item->id,
            'Name' => $item->name,
            'Email' => $item->email,
        ];
    });
}

```


...