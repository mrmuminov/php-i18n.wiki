# Welcome to the php-i18n wiki!


### Include package
```php
<?php

require 'vendor/autoload.php';

$i18n = new \MrMuminov\PhpI18n\I18n([
    'languages' => ['en', 'uz'],
    'language' => 'en',
]);
```

### Only text
```php
echo $i18n->get('Home');
// Output: "Home"

```

### Formatted text
```php
echo $i18n->get('Hello %s', 'John');
// Output: "Hello John"
```