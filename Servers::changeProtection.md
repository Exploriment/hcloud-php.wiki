Changes the protection configuration of the server.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |
| `$delete` | boolean| If true, prevents the server from being deleted |
| `$rebuild` | boolean | If true, prevents the server from being rebuilt |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::changeProtection(1, true, true);

echo $action->getStatus();
```