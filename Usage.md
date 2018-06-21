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