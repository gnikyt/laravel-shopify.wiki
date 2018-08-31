*Please refer to the [[Changelog]] doc as well.*

## v3.1.x => v3.2.0

1. Run the migrations to change the `shops` table and add `namespace` column:

`php artisan vendor:publish --tag=migrations` and `php artisan migrate`

## v3.x.x => v3.1.0

1. Remove the facade entry for this package in `config/app.php` under the facades array (now handled by auto-discovery).

2. Remove the provider entry for this package in `config/app.php` under the providers array (now handled by auto-discovery).

3. Run the migrations to change the `charges` table's `charge_id` column from `int` to `bigint` via:

`php artisan vendor:publish --tag=migrations` and `php artisan migrate`

## v2.x.x => v3.0.0

Breaking changes.

1. Run migrations which will remove `charge_id` from the Shop table and create a `charges` table:

`php artisan vendor:publish --tag=migrations` and `php artisan migrate`

2. Review the installation guide of the wiki (theres a new section on enabling an optional app/uninstalled webhook job).

That's it. There's currently no script to convert the old `charge_id` into the charges table for the shops. You can view our wiki on creating a charge under the billing section and manually write a migration script in the meantime.

## v1.x.x => v2.0.0

No internal code upgrades are required.

Simply upgrade the version in your composer file.

To enable billing feature on existing installs of this package:

Open `app/Http/Kernel.php` find `routeMiddleware` array. Add a new line with:

```php
'billable' => \OhMyBrew\ShopifyApp\Middleware\Billable::class,
```

Just under `auth.shop`, `auth.proxy`, `auth.webhook`, etc.
