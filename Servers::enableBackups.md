Enables and configures the automatic daily backup option for the server. Enabling automatic backups will increase the price of the server by 20%. In return, you will get seven slots where images of type backup can be stored.

Backups are automatically created daily.

Passing the `$backup_window` will select the time window for the daily backup to run. All times are in UTC. `22-02` means that the backup will be started between 10 PM and 2 AM. This will be done on a best-effort base, so Hetzner cannot guarantee the backup window will be met.

If you do not provide a time window one will be randomly selected.

### Parameters
| Parameter | Type | Description | Optional | Default |
|:-----------|:---------|:---------|:---------|:---------|
| `$id` | int | Server ID | No | - |
| `$backup_window` | null/string | Time window (UTC) in which the backup will run. Choices: `22-02` `02-06` `06-10` `10-14` `14-18` `18-22` | Yes | `null` |

### Returns
[Action object](https://github.com/Exploriment/hcloud-php/wiki/resources:-actions#action-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$action = HetznerCloud\Servers::enableBackups(1, '02-06');

echo $action->getStatus();
```