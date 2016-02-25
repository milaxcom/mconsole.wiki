# Controller Traits

## Redirectable

Automatically redirects you after CRUD operations in resource controllers, shows flash message with CRUD status.

You can pass string or array with `CREATE, UPDATE, DELETE` sequence:

```php
use \Milax\Mconsole\Traits\Redirectable;

public function __construct()
{
    $this->setRedirects('/mconsole/users');
    $this->setRedirects(['/mconsole/permissions', '/mconsole/users', '/mconsole/users']);
}

```

Alternatively you can set `protected $redirectTo` as string or array with `create, update, delete` urls:

```php
protected $redirectTo = [
    '/mconsole/permissions',
    '/mconsole/users',
    '/mconsole/users',
];
```

## Paginatable

Automatically creates pagination for given model with defined table headers.

```php
use \Milax\Mconsole\Traits\Paginatable;

protected $model = 'App\User';
protected $perPage = 20;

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

Alternatively you can set per page number by using `$this->setPerPage(20)`.

```php
return $this->setPerPage(20)->paginate('mconsole::users.list', function ($item) {
	return [
		'#' => $item->id,
		'Name' => $item->name,
		'Email' => $item->email,
	];
});
```

## Filterable

Automatically creates filter form for queries. You can set rules by using these methods in your controller:

```php
use Milax\Mconsole\Traits\Filterable;

protected $model = 'App\User';

public function __construct()
{
    $this->setText('Email', 'email', true)
        ->setSelect('Role', 'role_id', MconsoleRole::all()->lists('name', 'id'), true);
}
```

This will create text field with label `Email` that will search for `email` column in model `App\User` with exact match, and same select input `Role` with key `role_id` and options from MconsoleRole model.

Alternatively you can set filters by assigning `protected $filters` property array:

```php
protected $filters = [
    [
        'label' => 'Email',
        'key' => 'email',
        'exact' => true,
    ],
    [
        'label' => 'Role',
        'key' => 'role_id',
        'exact' => true,
        'options' => [
            [1 => 'Some role'],
            [2 => 'Another role'],
        ]
    ],
];
```