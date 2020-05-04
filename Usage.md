Here's some helpful tips on using this package's facade.

## Accessing the current shop

Simply use Laravel's `Auth::user()`.

Controller example:

In routes/web.php:

`Route::get('shopify', 'ShopifyController@index')->middleware(['auth.shopify']);`

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Log;

class ShopifyController extends Controller
{
    public function index() {
        $shop = Auth::user();
        $domain = $shop->getDomain()->toNative();

        Log::info('This is the Shop Object: '.json_encode($shop));
        return;

    }
}

?>
```
## Accessing API for the current shop

```php
// Returns instance of \Osiset\BasicShopifyAPI (osiset/basic-shopify-api)
$shop = Auth::user();
$shop->api()->rest(...);
$shop->api()->graph(...);
```

Example:

```php
$shop = Auth::user();
$request = $shop->api()->rest('GET', '/admin/shop.json');
// $request = $shop->api()->graph('{ shop { name } }');
echo $request->body->shop->name;
```

Example with parameters:
```php
$shop = Auth::user();
$request = $shop->api()->rest('GET', '/admin/api/customers/search.json', ['query' => 'phone:' . $phone]);
echo $request->body->customers;
```

## Accessing Shop's plan charge

For single/recurring/credit type charges, you can access them via the Charge model's `retrieve` method for charges which exist in the database for a shop.

Example:

```php
use Osiset\ShopifyApp\Services\ChargeHelper;

$shop = Auth::user();
$chargeHelper = app()->make(ChargeHelper::class);
$charge = $chargeHelper->chargeForPlan($shop->plan->getId(), $shop);
$chargeApi = $chargeHelper->useCharge($charge->getReference())->retrieve(); 
```

## Rate Limiting

### Info

The package (through _BasicShopifyAPI_ library) has the ability to handle basic rate limiting to ensure your API requests will run a single API call during _x_ milliseconds.

### Limits

+ Plus Plans: 2 calls per 500ms (4 calls per second)
+ Regular Plans: 1 call per 500ms (2 calls per second)

### Enable

To enable, edit your environment variables or `config/shopify-app.php`; example (for env variables):

```conf
SHOPIFY_API_RATE_LIMITING_ENABLED=true
SHOPIFY_API_RATE_LIMIT_CYCLE=500 # This is default
SHOPIFY_API_RATE_LIMIT_BUFFER=100 # This is default
```

### Notes

This will not handle the _429 Too Many Requests_ exception from Shopify, but it will track the time it takes to completed one API calls to another, and if the call is too quick, it will calculate the required microseconds needed to sleep before making another call. For _429_ specifically, should it ever happen, you'll have to handle this through your own code by checking the API credits remaining. 

### Additional Information

For more information on Shopify's rate limiting, see [Shopify's documentation](https://help.shopify.com/en/api/getting-started/api-call-limit).

For more information on rate limiting features, see [BasicShopifyAPI](https://github.com/osiset/Basic-Shopify-API#rate-limiting).