Assign a floating IP to a server

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |
| `$server` | int/string/[Server](https://github.com/Exploriment/hcloud-php/wiki/resources:-servers#server-object) | Server ID or [Server object](https://github.com/Exploriment/hcloud-php/wiki/resources:-servers#server-object) |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\FloatingIps::assign(1, $server);

echo $action->getStatus();
```