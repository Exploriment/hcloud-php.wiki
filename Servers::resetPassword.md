Reset the root password for a server

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |

### Returns
[ActionPasswordReset object](https://github.com/Exploriment/hcloud-php/wiki/objects:-actionpasswordreset)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$reset = HetznerCloud\Servers::resetPassword(1);

// returns the new root password
$password = $reset->getRootPassword();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action = $reset->getAction();

echo $action->getStatus();
```