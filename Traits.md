# Controller Traits

Use traits with backslash:
```
use \Redirectable, \Uploadable;
```

## Redirectable

Automatically redirects you after CRUD operations in resource controllers, shows flash message with CRUD status.

Controller must have `protected $redirectTo` property with url to redirect on.

## Uploadable

...