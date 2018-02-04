Update the floating IP description.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |
| `$description` | string | New description |

### Returns
[FloatingIp object](https://github.com/Exploriment/hcloud-php/wiki/resources:-floatingips#floatingip-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$ip = HetznerCloud\FloatingIps::update(1, 'My new fancy description');

echo $ip->getDescription();
```