## Special methods
* [`::create`](https://github.com/Exploriment/hcloud-php/wiki/SshKeys::update) - Create a new SSH key.
* [`::update`](https://github.com/Exploriment/hcloud-php/wiki/SshKeys::update) - Rename a SSH key.
* [`::rename`](https://github.com/Exploriment/hcloud-php/wiki/SshKeys::update) - Rename a SSH key (alias).
* [`::delete`](https://github.com/Exploriment/hcloud-php/wiki/SshKeys::delete) - Delete a SSH key.

## SshKey object
The `SshKey` object has the following methods:

```php
<?php
use Exploriment\HetznerCloud;

// retrieve the SSH key
$key = HetznerCloud\SshKeys::find(1);

// returns the key ID (int)
$key->getId();

// returns the key name (string)
$key->getName();

// returns the fingerprint (string)
$key->getFingerprint();

// returns the public key (string)
$key->getPublicKey();

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/SshKeys::update
 */
$key->update($name);

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/SshKeys::update
 */
$key->rename($name);

/**
 * @see https://github.com/Exploriment/hcloud-php/wiki/SshKeys::delete
 */
$key->delete();
```