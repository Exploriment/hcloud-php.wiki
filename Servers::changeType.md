Changes the type (Cores, RAM and disk sizes) of a server.

Server must be powered off for this command to succeed.

This copies the content of its disk, and starts it again.

You can only migrate to server types with the same `storage_type` and equal or bigger disks. Shrinking disks is not possible as it might destroy data.

If the disk gets upgraded, the server type can not be downgraded any more. If you plan to downgrade the server type, set `$upgrade_disk` to false.

### Parameters
| Parameter | Type | Description | Default |
|:-----------|:---------|:---------|:---------|
| `$id` | int | Server ID| - |
| `$server_type` | int/string/[ServerType](https://github.com/Exploriment/hcloud-php/wiki/resources:-servertypes#servertype-object) | server type ID, server type name or [ServerType object](https://github.com/Exploriment/hcloud-php/wiki/resources:-servertypes#servertype-object) | - |
| `$upgrade_disk` | boolean | If `false`, do not upgrade the disk. This allows downgrading the server type later. | `true` |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::changeType(1, $server_type);

echo $action->getStatus();
```