Shopify now has limitations on unpublished apps. Custom Apps can only be used on one store. This is an issue if you have a "private" app you wish to share with your clients, but use the same codebase.

This solution allows for swapping out API keys on-the-fly to a Custom App's keys.

In your `config/shopify-app.php`'s `api_init` option, you would do:

```php
use Osiset\BasicShopifyAPI\BasicShopifyAPI;
use Osiset\BasicShopifyAPI\Options;
use Osiset\BasicShopifyAPI\Session;
use Osiset\ShopifyApp\Contracts\Objects\Values\ShopDomain as ShopDomainValue;

    // ...

    'api_init' => function (Options $opts, ?Session $session, array $request) {
        $ts = Config::get('shopify-app.api_time_store');
        $ls = Config::get('shopify-app.api_limit_store');
        $sd = Config::get('shopify-app.api_deferrer');

        $shop = $session ? $session->getShop() : $request['shop'];
        if ($shop) {
            $shopDomain = preg_replace('/[^A-Z0-9]/', '', strtoupper(explode('.', $shop)[0]));
            $opts->setApiKey(env("API_KEY_{$shopDomain}"));
            $opts->setApiSecret(env("API_SECRET_{$shopDomain}"));
        }

        return new BasicShopifyAPI(
            $opts,
            new $ts(),
            new $ls(),
            new $sd()
        );
    },

    'config_api_callback' => function (string $key, $shop) {
        if (! $shop) {
            return Config::get("shopify-app.{$key}");
        }

        $shopDomain = $shop instanceof ShopDomainValue ? $shop->toNative() : $shop;
        $shopDomain = preg_replace('/[^A-Z0-9]/', '', strtoupper(explode('.', $shop)[0]));

        return env(strtoupper($key)."_".$shopDomain, Config::get("shopify-app.{$key}"));
    },
```

This will pull API key and secret from your environment variables. So, if a shop domain is `charles-store.myshopify.com`, you would make two entries in your environment variables:

```
API_KEY_CHARLESSTORE="66d7f69b713b201e06805db4d6f9bcefa"
API_SECRET_CHARLESSTORE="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"
```

Now, anytime the API interface is called for the shop, it will use the keys defined for that shop.