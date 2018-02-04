### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$config` | [`Configs\SshKey`](https://github.com/Exploriment/hcloud-php/wiki/SshKeys::create#sshkey-configuration-object) | SSH key configuration |

### Returns
[SshKey object](https://github.com/Exploriment/hcloud-php/wiki/resources:-sshkeys#sshkey-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$key = HetznerCloud\SshKeys::create($config);

echo $key->getFingerprint();
```

### SshKey configuration object
Creating a new SSH key requires the `Configs\SshKey` config object, an example below:

```php
<?php
use Exploriment\HetznerCloud;

/**
 * new SSH key configuration
 *
 * You may also set the name and public key immediately like so:
 * $config = new HetznerCloud\Configs\SshKey('My SSH key name', 'ssh-rsa AAAAB3Nz...');
 */
$config = new HetznerCloud\Configs\SshKey();

// set the name of the SSH key (required)
$config->setName('My SSH key name');

// set the public key of the SSH key (required)
$config->setPublicKey('ssh-rsa AAAAB3Nz...');

/**
 * Your configuration for the SSH key is now ready.
 */
```

