Change the hostname that will appear when getting the hostname belonging to this Floating IP

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |
| `$ip` | string | A single IPV4 or IPV6 address |
| `$dns_ptr` | null/string | Hostname to set as a reverse DNS PTR entry, will reset to original default value if `null` |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\FloatingIps::changeDnsPtr(1, '127.0.0.1', 'my.hostname.ext');

echo $action->getStatus();
```