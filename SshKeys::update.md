Rename a SSH key.

### Alias
* `::rename()`

### Parameters
| Parameter | Type | Description |
|:-----------|:---------|:---------|
| `$id` | int | SSH key ID |
| `$name` | string | New name |

### Returns
[SshKey object](https://github.com/Exploriment/hcloud-php/wiki/resources:-sshkeys#sshkey-object)

### Example
```php
<?php
use Exploriment\HetznerCloud;

$key = HetznerCloud\SshKeys::update(1, 'My new name');

echo $key->getName();
```