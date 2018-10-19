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
$shop->api()->rest(...);
```

Example:

```php
$shop = ShopifyApp::shop();
$request = $shop->api()->rest('GET', '/admin/shop.json');
echo $request->body->shop->name;
```

## Accessing Shopify data for a charge

For single/recurring/credit type charges, you can access them via the Charge model's `retrieve` method for charges which exist in the database for a shop.

Example:

```php
$shop = ShopifyApp::shop();
$charge = $shop->charges()->get()->last();
print_r($charge->retrieve()); // Returns an object of the API data for the charge
```

## (Coming Soon) Resource API

*On the roadmap*; this [repo](https://github.com/ohmybrew/Basic-Shopify-Resource) will allow for easier interaction with the API.

Examples:

```php
$product = Product::find(1624265326631);
echo "Product: {$product->title}";
$product->title = 'New Title';
$product->save();

$variant = $product->variants->first();
echo $variant->id;
print_r($variant->image->src); // Gets the variant image (lazy loaded)
print_r($variant->product); // Gets product for variant (lazy loaded)
print_r($product->collections->first()->collects); // Gets collects for the collection (lazy loaded)

$count = Product::all()->count();
echo "There are {$count} products";

$variant = Variant::findThrough(12999209309, $product);
echo $variant->id;

$collection = CustomCollection::find(29889201111);
echo $collection->handle;

$collect = Collect::all(['collection_id' => $collection->id]);
$products = $collect->map(function ($c) { return $c->product; });
```