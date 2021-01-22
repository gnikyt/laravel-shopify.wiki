## Minor clean up

* Clean Blade files, combine to a common layout which can be extended
* See if Cookie helper is still required
* Create Laravel Resources for responses
* Migrate HTTP errors to use HTTP status constants

## ~~#81 - Auto-discovery support;~~ Status: Complete
~~Shorten the install process by auto discovery.~~

Handled in v3.1.0

## ~~#80 - Allow for getting API results of a charge;~~ Status: Complete
~~Modify the Charge model to grab the shop, run the applicable API call.~~

Handled in v3.1.0

## ~~#61 - Multiple billing plan support;~~ Status: Complete
~~Modify code to support plans through config, this may be a breaking release.~~

Handled in v4.0.0

## ~~#63 - Free access for staff and affiliates;~~ Status: Complete
~~Modify code to use an observer which is enabled/disabled via config allowing a shop to be set as a grandfather on install. This will not be a breaking release.~~

Handled with [[this wiki entry|Free-Access-Based-on-Shopify-Plan]]