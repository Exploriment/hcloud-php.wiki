The `ActionPasswordReset` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// returns the new root password (string)
$action_pwr->getRootPassword();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action_pwr->getAction();
```