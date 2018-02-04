Updates the image description. Only images of type `snapshot` and `backup` can be updated.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Image ID |
| `$description` | string | New description |

### Returns
[Image object](https://github.com/Exploriment/hcloud-php/wiki/resources:-images#image-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$image = HetznerCloud\Images::update(1, 'My new fancy description');

echo $image->getDescription();
```