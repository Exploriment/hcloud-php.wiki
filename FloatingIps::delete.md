Delete a Floating IP. If it is currently assigned to a server it will automatically get unassigned.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Floating IP ID |

### Returns
`true`

### Example
```php
<?php
use Exploriment\HetznerCloud;

HetznerCloud\FloatingIps::delete(1);
```