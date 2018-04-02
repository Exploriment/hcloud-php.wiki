Change the hostname that will appear when getting the hostname belonging to the primary IPs (ipv4 and ipv6) of this server.

Floating IPs assigned to the server are not affected by this

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |
| `$ip` | string | A single IPV4 or IPV6 address |
| `$dns_ptr` | null/string | Hostname to set as a reverse DNS PTR entry, will reset to original default value if `null` |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::changeDnsPtr(1, '127.0.0.1', 'my.hostname.ext');

echo $action->getStatus();
```