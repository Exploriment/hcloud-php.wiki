Delete a SSH key.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | SSH key ID |

### Returns
`true`

### Example
```php
<?php
use Exploriment\HetznerCloud;

HetznerCloud\SshKeys::delete(1);
```