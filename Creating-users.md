Before creating new user you need to:

* [Create a role](Creating-roles)
* [Extend User model](Installation-and-updating#setup)

To create a new user:

```php
$user = new App\User();

$user->role_id = 1;
$user->name = 'Admin';
$user->email = 'admin@domain.com';
$user->password = bcrypt('123456');

$user->save();
```