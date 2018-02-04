Rebuilds a server overwriting its disk with the content of an image, **thereby destroying all data on the target server.**

The image can either be one you have created earlier (backup or snapshot image) or it can be a completely fresh system image provided by Hetzner.

Your server will automatically be powered off before the rebuild command executes.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |
| `$image` | int/string/[Image](https://github.com/Exploriment/hcloud-php/wiki/resources:-images#image-object) | image ID, image name or [Image object](https://github.com/Exploriment/hcloud-php/wiki/resources:-images#image-object) |

### Returns
[ActionPasswordReset object](https://github.com/Exploriment/hcloud-php/wiki/objects:-actionpasswordreset)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$reset = HetznerCloud\Servers::rebuild(1, $image);

// returns the new root password
$password = $reset->getRootPassword();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action = $reset->getAction();

echo $action->getStatus();
```