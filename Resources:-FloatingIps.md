## Special methods
* [`::create`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::create) - Create a new floating IP.
* [`::update`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::update) - Change the description of a floating IP.
* [`::assign`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::assign) - Assign a floating IP to a server.
* [`::unassign`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::unassign) - Unassign a floating IP.
* [`::changeDnsPtr`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::changeDnsPtr) - Changes the hostname that will appear when getting the hostname belonging to this Floating IP.
* [`::delete`](https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::delete) - Delete a floating IP.

## FloatingIp object
The `FloatingIp` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// retrieve the floating IP
$ip = HetznerCloud\FloatingIps::find(1);

// returns the floating IP ID (int)
$ip->getId();

// returns the floating IP description (string or null)
$ip->getDescription();

// returns the IP address of the floating IP (string)
$ip->getIp();

// returns the type of the floating IP (ipv4/ipv6) (string)
$ip->getType();

// type = ipv4? (boolean)
$ip->isIpv4();

// type = ipv6? (boolean)
$ip->isIpv6();

// returns the server ID the floating IP is assigned to (null or int)
$ip->getServerId();

/**
 * returns the Server object of the server that the floating IP
 * is assigned to (null or Server object)
 *
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-servers#server-object
 */
$ip->getServer();

// returns an array of reverse DNS entries (array)
$ip->getDnsPtr();

/**
 * returns location of the floating IP was created in (Location object)
 *
 * @see https://github.com/Exploriment/hcloud-php/wiki/resources:-locations#location-object
 */
$ip->getHomeLocation();

// returns whether the IP is blocked
$ip->isBlocked();

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::update
 */
$ip->update($description);

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::assign
 */
$ip->assign($server);

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::unassign
 */
$ip->unassign();

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/FloatingIps::delete
 */
$ip->delete();
```