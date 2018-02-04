Delete an image. You can only delete images of types `snapshot` or `backup`.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Image ID |

### Returns
`true`

### Example
```php
<?php
use Exploriment\HetznerCloud;

HetznerCloud\Images::delete(1);
```