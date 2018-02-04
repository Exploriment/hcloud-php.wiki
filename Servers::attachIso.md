Attaches an ISO to a server. The Server will immediately see it as a new disk. An already attached ISO will automatically be detached before the new ISO is attached.

Servers with attached ISOs have a modified boot order: They will try to boot from the ISO first before falling back to hard disk.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |
| `$iso` | int/string/[ISO](https://github.com/Exploriment/hcloud-php/wiki/resources:-isos#iso-object) | ISO ID, ISO name or [ISO object](https://github.com/Exploriment/hcloud-php/wiki/resources:-isos#iso-object) |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::attachIso(1, $iso);

echo $action->getStatus();
```