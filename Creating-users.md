Before creating new user you need to:

* [Create a role](Creating-roles)
* [Extend User model](Installation-and-updating#setup)

To create a new user:

```php
User::create([
    'role_id' => 1,
    'name' => 'Admin',
    'email' => 'admin@domain.com',
    'password' => bcrypt('123456'),
]);
```