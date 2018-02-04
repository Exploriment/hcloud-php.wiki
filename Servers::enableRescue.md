Enable the Hetzner Rescue System for this server. The next time a Server with enabled rescue mode boots it will start a special minimal Linux distribution designed for repair and reinstall. In case a server cannot boot on its own you can use this to access a server’s disks.

Rescue Mode is automatically disabled when you first boot into it or if you do not use it for 60 minutes.

Enabling rescue mode will not reboot your server — you will have to do this yourself.

### Parameters
| Parameter | Type | Description | Optional | Default |
|:-----------|:---------|:---------|:---------|:---------|
| `$id` | int | Server ID | No | - |
| `$type` | string | Type of rescue system to boot, must one one of: `linux32`, `linux64`, `freebsd64` | No | `linux64` |
| `$ssh_keys` | array | Array of SSH key IDs which should be injected into the rescue system | Yes | `array( )` |

### Returns
[ActionPasswordReset object](https://github.com/Exploriment/hcloud-php/wiki/objects:-actionpasswordreset)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$rescue = HetznerCloud\Servers::enableRescue(1, 'linux64', [ 1, 2 ]);

// returns the new root password (if no SSH keys were provided)
$password = $rescue->getRootPassword();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action = $rescue->getAction();

echo $action->getStatus();
```