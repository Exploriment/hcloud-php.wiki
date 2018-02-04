## Special methods
The `Actions` resource does not have any special methods.

## Action object
The `Action` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// retrieve the action
$action = HetznerCloud\Actions::find(1);

// returns the action ID (int)
$action->getId();

// returns the command (string)
$action->getCommand();

// returns the status (string)
$action->getStatus();

// status = success? (boolean)
$action->isSuccess();

// status = running? (boolean)
$action->isRunning();

// status = error? (boolean)
$action->hasError();

// get the progress in percent (int)
$action->getProgress();

// started date (in ISO-8601 format) (string)
$action->getStarted();

// finished date (string or null)
$action->getFinished();

// resources the action relates to (array)
$action->getResources();

// error message (object or null)
$action->getError();
```