Retrieve a specific action object for a Server.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$server_id` | int | Server ID |
| `$action_id` | int | Action ID |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::findAction(1, 1);

echo $action->getStatus();
```