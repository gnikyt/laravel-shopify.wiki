## Information

If you're wishing to use this package through Laravel's API routes (`routes/api.php`), you must make a modification to `App/Http/Kernel.php`. Calling `ShopifyApp::shop()` inside any controller behind the API middleware, will return `null`.

The reason for this change is because this package stores the shop's Shopify domain in a session cookie. These cookies are not available through the API routes by default.

## Modifications

1. Open `App/Http/Kernel.php`
2. Find the following inside `$middlewareGroups`:
```php
        'api' => [
            'throttle:60,1',
            'bindings',
        ],
```
3. Modify the code to become:
```php
        'api' => [
            \App\Http\Middleware\EncryptCookies::class,
            \Illuminate\Session\Middleware\StartSession::class,
            'throttle:60,1',
            'bindings',
        ],
```
4. Save and close the file