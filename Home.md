# PHP library for the Hetzner Cloud API by Exploriment

## Installation: Composer

You can install this library via [Composer](http://getcomposer.org/). Run the following command:

```bash
composer require exploriment/hcloud-php
```

## Usage
### HetznerCloud

```php
<?php
use Exploriment\HetznerCloud;

/**
 * set your API token like this and you are ready to
 * make API calls using this library!
 */
HetznerCloud\HetznerCloud::setToken('my_token_here');
```

## Prerequisites and dependencies
- PHP 5.6.4 or higher
- ext-mbstring
- ext-json
- ext-curl _(recommended)_
- [Laravel Collections](https://laravel.com/docs/5.4/collections)
- [GuzzlePHP](http://docs.guzzlephp.org/en/stable/)

## License
MIT