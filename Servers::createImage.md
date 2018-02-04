Creates an image (snapshot) from a server by copying the contents of its disks. This creates a snapshot of the current state of the disk and copies it into an image. If the server is currently running you must make sure that its disk content is consistent. Otherwise, the created image may not be readable.

To make sure disk content is consistent, we recommend to shut down the server prior to creating an image.

You can either create a backup image that is bound to the server and therefore will be deleted when the server is deleted, or you can create an snapshot image which is completely independent of the server it was created from and will survive server deletion. Backup images are only available when the backup option is enabled for the Server. Snapshot images are billed on a per GB basis.

### Parameters
| Parameter | Type | Description | Optional | Default |
|:-----------|:---------|:---------|:---------|:---------|
| `$id` | int | Server ID | No | - |
| `$description` | string | Description of the image. If none is set, one will be generated automatically. | Yes | - |
| `$type` | string | Image type, must be `snapshot` or `backup` | Yes | `snapshot` |

### Returns
[ImageCreation object](https://github.com/Exploriment/hcloud-php/wiki/objects:-imagecreation)

### Example
```php
<?php
use Exploriment\HetznerCloud;

// creates a snapshot with an automatically generated description
$image = HetznerCloud\Servers::createImage(1);

/**
 * returns the Image object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-images#image-object
 */
$image = $image->getImage();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action = $image->getAction();

echo $action->getStatus();
```