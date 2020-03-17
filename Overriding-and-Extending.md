## Controllers & Routes

Because our provider is loaded before the app providers, you're free to use your `routes/web.php` to override routes.

To override the homepage route to point to your controller you can add the following to `routes/web.php`, example:

```php
# Assumes you have a controller called "HomeController" (App\Http\Controllers\HomeController)
Route::get(
    '/',
    'HomeController@index'
)->middleware(['auth.shopify', 'billable'])->name('home');
```

`/` will now point to your own controller `HomeController`. Now, you can add your own methods/views. Keep in mind, to extend the base layout as it contains all ESDK setup, example: `@extends('shopify-app::layouts.default')`.

### New Routes

When defining your own routes, be sure to always have the route behind `auth.shop` as this will confirm the shop's session is valid before entering the controller.

If you wish to gate an area to paid shops only, also add `billable` middleware.

## Views

If you wish to simply change a view in this package, such as the layout file...

Laravel will look for views in `resources/views/vendor/shopify-app`. To override the layout view you would create `resources/views/vendor/shopify-app/layouts/default.blade.php`.

## Models

Simply edit your Laravel user's model class.