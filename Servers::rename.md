Rename a server.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |
| `$name` | string | New name |

### Returns
[Server object](https://github.com/Exploriment/hcloud-php/wiki/resources:-servers#server-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$server = HetznerCloud\Servers::rename(1, 'My new name');

echo $server->getName();
```