Retrieve a specific action object for a Floating IP.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$ip_id` | int | Floating IP ID |
| `$action_id` | int | Action ID |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\FloatingIps::findAction(1, 1);

echo $action->getStatus();
```