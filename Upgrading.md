## v1.x.x => v2.0.0

No internal code upgrades are required. This release adds billing features for apps.

Simply upgrade the version in your composer file.

To enable billing feature on existing installs of this package:

Open `app/Http/Kernel.php` find `routeMiddleware` array. Add a new line with:

```php
'billable' => \OhMyBrew\ShopifyApp\Middleware\Billable::class,
```

Just under `auth.shop`, `auth.proxy`, `auth.webhook`, etc.
