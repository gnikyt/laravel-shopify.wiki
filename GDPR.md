As per [Shopify guidelines](https://help.shopify.com/api/guides/gdpr-resources) your app (in some cases) should implement webhooks for GDPR.

This package is remaining agnostic in this issue, but follow this guide to implement an easy solution.

## Webhook Creation (shop/redact)

`php artisan shopify-app:make:webhook ShopRedactJob shop/redact`

This will create a webhook job: `App/Jobs/ShopRedactJob`. You're now free to modify the webhook job and use it to delete information about the shop.

## Webhook Creation (customers/redact)

`php artisan shopify-app:make:webhook CustomersRedactJob customers/redact`

This will create a webhook job: `App/Jobs/CustomersRedactJob`. You're now free to modify the webhook job and use it to delete information about customers.

## Activation

1. Visit your partner dashboard and select your app
2. Click the *App Setup* link from the top toolbar
3. Scroll down to *Mandatory Webhooks*
4. Enter `https://(your-domain).com/webhook/shop-redact` and `https://(your-domain).com/webhook/customers-redact`

## Notes

**Do not** register the webhook in your `config/shopify-app.php`, the URL(s) you used your app's settings page from the activation step above, will automatically fire by Shopify.