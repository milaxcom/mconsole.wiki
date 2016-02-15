Roles is used to protect mconsole sections from specific user groups.

To create new role:

```php
<?php

use Milax\Mconsole;

MconsoleRole::create([
    'name' => 'admin',
]);

```