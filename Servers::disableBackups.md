Disable the automatic backup option and deletes all existing Backups for a Server. No more additional charges for backups will be made.

**Caution: This immediately removes all existing backups for the server!**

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

$action = HetznerCloud\Servers::disableBackups(1);

echo $action->getStatus();
```