Available resources are:
- `Actions`
- `Servers`
- `FloatingIps`
- `SshKeys`
- `ServerTypes`
- `Locations`
- `Datacenters`
- `Images`
- `ISOs`

## Common methods
All resources have the following methods in common:

| Method (replace `Resource` with the resource name) | Description | Returns |
|:-----------|:---------|:---------|
| `Resource::get($page = 1, $options = [ ])` | Retrieve a list of the resource (pagination enabled) | `Illuminate\Support\Collection` |
| `Resource::find($id)` | Retrieve a single one of the resource | `Exploriment\HetznerCloud\Objects\Server` |
| `Resource::hasNextPage()` | Does your recent `::get()` request have a next page? | `boolean` |
| `Resource::getCurrentPage()` | Retrieve the current page number | `integer` |
| `Resource::next()` | Retrieve the next page (will remember your options) | `Illuminate\Support\Collection` |

## Example
In this example we will be using the `Servers` resource.

```php
<?php
use Exploriment\HetznerCloud;

/**
 * Retrieve a list of servers
 * returns a Laravel Collection with Server objects,
 * see what you can do with collections here:
 * @see https://laravel.com/docs/5.4/collections
 *
 * @return Illuminate\Support\Collection
 */
$servers = HetznerCloud\Servers::get();

// collections can be used like a normal PHP array
foreach($servers as $server)
{
    echo $server->getName();
}

// does we have another page with servers?
$hasNextPage = HetznerCloud\Servers::hasNextPage();

// if we do, then we retrieve the next page
if($hasNextPage) {
    // also returns a Laravel Collection
    $nextPage = HetznerCloud\Servers::next();
}

/**
 * Retrieve a single server with ID 1
 *
 * @return Exploriment\HetznerCloud\Objects\Server
 */
$server = Servers::find(1);
```
