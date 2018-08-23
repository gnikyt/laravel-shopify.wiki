Here's some helpful tips on using this package's facade.

## Accessing the current shop

Using the facade:

```php
// Returns instance of \OhMyBrew\ShopifyApp\Models\Shop
ShopifyApp::shop()
```

## Accessing API for the current shop

```php
// Returns instance of \OhMyBrew\BasicShopifyAPI (ohmybrew/basic-shopify-api)
$shop = ShopifyApp::shop();
$shop->api()->request(...);
```

Example:

```php
$shop = ShopifyApp::shop();
$request = $shop->api()->request('GET', '/admin/shop.json');
echo $request->body->shop->name;
```

## Accessing Shopify data for a charge

For single/recurring/credit type charges, you can access them via the Charge model's `retrieve` method for charges which exist in the database for a shop.

Example:

```php
$shop = ShopifyApp::shop();
$charge = $shop->charges()->get()->last();
print_r($charge->retrieve); // Returns an object of the API data for the charge
```
