## 2.3.1

+ Modified `AuthShop` middleware to check for a missing shop access token, and redirect to auth process if missing. Fix for issue #29.

## 2.3.0

+ Updates underlying Shopify API to allow for both REST and GraphQL calls (which is in BETA by Shopify) (ohmybrew/basic-shopify-api@1.x -> ohmybrew/basic-shopify-api@3.0.0)
+ No breaking changes should occur as the underlying library for the Shopify API remains the same

## 2.2.0

+ Adds support for passing UsageCharge API details (capped_amount, terms) to the billing screen (issue #21)

## v2.1.1

+ Solves edge cases for items like issue #18 where session authentication gets axed before the redirection, it is now moved to use HTTP params instead of session

## v2.1.0

+ Added ability to disable ESDK (which is enabled by default) (see [configuration](https://github.com/ohmybrew/laravel-shopify/wiki/Installation#esdk--legacy) for disabling) (issue #16)
+ Automatic header handling for ESDK mode through the middleware

## v2.0.1

+ Fix for issue #14 for webhook causing CSRF issue (moved route to API group)
+ Fix to allow for 5.6 of Laravel to be installed through Composer from pull #13 (@c4l3b)

## v2.0.0

+ Added ability for billable applications through simple configuration
+ Apps can now easily charge either single or recurring applications charges
+ Updated tests to be cleaner by using new fixtures
+ StyleCI integrated to correct code styling

## v1.3.1

+ Fix to use base64 encoding for checking webhook HMAC strings

## v1.3.0

+ Added support for Laravel 5.5 release

## v1.2.0

+ Added ability for a user-defined job to run after shop authentication

## v1.1.0

+ Added support for application proxies via middleware

## v1.0.0

+ All features implemented and tested for which includes:
    - [x] Provide assistance in developing Shopify apps with Laravel
    - [x] Integration with Shopify API
    - [x] Authentication & installation for shops
    - [x] Auto install app webhooks and scripttags thorugh background jobs
    - [x] Provide basic ESDK views
    - [x] Handles and processes incoming webhooks

## v0.1.1

+ Fixed issue with build causing 500 error

## v0.1.0

+ Initial working code release