## Special methods
The `Datacenters` resource does not have any special methods.

## Datacenter object
The `Datacenter` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// retrieve the datacenter
$datacenter = HetznerCloud\Datacenters::find(1);

// returns the datacenter ID (int)
$datacenter->getId();

// returns the datacenter name (string)
$datacenter->getName();

// returns the datacenter description (string)
$datacenter->getDescription();

/**
 * returns the datacenter location
 * @return https://github.com/Exploriment/hcloud-php/wiki/resources:-locations#location-object
 */
$datacenter->getLocation();

// returns the server types the datacenter can handle
$datacenter->getServerTypes();

/**
 * check if a server type is supported
 *
 * $server can be either the ServerType ID, ServerType name
 * or ServerType object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-servertypes#servertype-object
 */
$datacenter->isSupported($server);

/**
 * check if a server type is available
 *
 * $server can be either the ServerType ID, ServerType name
 * or ServerType object
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-servertypes#servertype-object
 */
$datacenter->isAvailable($server);
```