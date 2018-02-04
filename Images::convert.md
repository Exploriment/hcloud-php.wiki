Convert a backup image to a snapshot image.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Image ID |

### Returns
[Image object](https://github.com/Exploriment/hcloud-php/wiki/resources:-images#image-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$image = HetznerCloud\Images::convert(1);

echo $image->getType();
```