Detaches an ISO from a server. In case no ISO image is attached to the server, the status of the returned action is immediately set to `success`.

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

$action = HetznerCloud\Servers::detachIso(1);

echo $action->getStatus();
```