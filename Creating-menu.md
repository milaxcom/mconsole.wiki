Menu is stored in database and has a tree type with two levels depth.

To create few menu items:

```php
<?php

use Milax\Mconsole;

MconsoleMenu::create([
    'name' => 'Pages',
    'visible' => true
]);

MconsoleMenu::create([
    'menu_id' => 1,
    'name' => 'All pages',
    'url' => 'pages',
    'visible' => true,
]);

MconsoleMenu::create([
    'menu_id' => 1,
    'name' => 'Create new page',
    'url' => 'pages/create',
    'visible' => true,
]);
```

That will create root menu 'Pages' with two child menus - 'All pages' and 'Create new page'.