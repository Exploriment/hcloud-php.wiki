Unassign a Floating IP, resulting in it being unreachable. You may assign it to a server again at a later time

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\FloatingIps::unassign(1);

echo $action->getStatus();
```