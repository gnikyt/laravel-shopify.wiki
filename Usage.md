Here's some helpful tips on using this package's facade.

## Accessing the current shop

Using the facade:

```php
// Returns instance of \OhMyBrew\ShopifyApp\Models\Shop
// For this to properly work your route must be behind auth.shop
// In example: Route::get('shopify', 'ShopifyController@index')->middleware(['auth.shop']);
// In controllers you must include: use OhMyBrew\ShopifyApp\Facades\ShopifyApp;
ShopifyApp::shop()
```

Simple Controller Example:

In routes/web.php:

`Route::get('shopify', 'ShopifyController@index')->middleware(['auth.shop']);`

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use OhMyBrew\ShopifyApp\Facades\ShopifyApp;
use Log;

class ShopifyController extends Controller
{
    public function index() {
  
        $shop = ShopifyApp::shop();
        Log::info('This is the Shop Object: '.print_r($shop,true));
        return;

    }
}

?>
```
## Accessing API for the current shop

```php
// Returns instance of \OhMyBrew\BasicShopifyAPI (ohmybrew/basic-shopify-api)
$shop = ShopifyApp::shop();
$shop->api()->rest(...);
```

Example:

```php
$shop = ShopifyApp::shop();
$request = $shop->api()->rest('GET', '/admin/shop.json');
echo $request->body->shop->name;
```

## Accessing Shop's plan charge

For single/recurring/credit type charges, you can access them via the Charge model's `retrieve` method for charges which exist in the database for a shop.

Example:

```php
$shop = ShopifyApp::shop();
$charge = $shop->planCharge();
print_r($charge->retrieve()); // Returns an object of the API data for the charge
```

## URLs in Blade Templates

Its a good idea to utilize our built in Blade helpers for URLs to ensure the shop domain is passed to prevent session clashing. Both functions, `shop_route` and `shop_url` will append the shop's Shopify domain as a GET parameter.

```html
<!-- shop_route() extends route() so you can use it just the same... -->
<a href="{{ shop_route('your-orders') }}">Orders</a>

<!-- For custom URLS... !->
<a href="{{ shop_url('/custom-url') }}">Orders</a>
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

For more information on rate limiting features, see [BasicShopifyAPI](https://github.com/ohmybrew/Basic-Shopify-API#rate-limiting).