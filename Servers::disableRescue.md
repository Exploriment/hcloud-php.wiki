Disables the Hetzner Rescue System for a server. This makes a server start from its disks on next reboot. Rescue Mode is automatically disabled when you first boot into it or if you do not use it for 60 minutes. Disabling rescue mode will not reboot your server — you will have to do this yourself.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::disableRescue(1);

echo $action->getStatus();
```