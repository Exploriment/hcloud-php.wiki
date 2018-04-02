Requests credentials for remote access via vnc over websocket to keyboard, monitor, and mouse for a server. The provided url is valid for 1 minute, after this period a new url needs to be created to connect to the server. How long the connection is open after the initial connect is not subject to this timeout.

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | Server ID |

### Returns
[ConsoleCredentials object](https://github.com/Exploriment/hcloud-php/wiki/objects:-consolecredentials)

### Example
```php
<?php
use Exploriment\HetznerCloud;

// request console credentials
$credentials = HetznerCloud\Servers::requestConsole(1);

echo $credentials->getWssUrl();
echo $credentials->getPassword();

/**
 * returns the Action object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object
 */
$action = $image->getAction();

echo $action->getStatus();
```