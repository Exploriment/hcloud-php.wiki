## Special methods
The `ISOs` resource does not have any special methods.

## ISO object
The `ISO` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// retrieve the ISO
$iso = HetznerCloud\ISOs::find(1);

// returns the ISO ID (int)
$iso->getId();

// returns the ISO name (string)
$iso->getName();

// returns the ISO description (string)
$iso->getDescription();

// returns the ISO type (public/private)
$iso->getType();

// type = public? (boolean)
$iso->isPublic();

// type = private? (boolean)
$iso->isPrivate()
```