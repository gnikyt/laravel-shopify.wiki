# Introduction

First of all, its best to read up on Shopify's [documentation](https://help.shopify.com/api/charging-for-your-app) to get to know how it works internally.

To enable billing on your app, there is configuration already in `config/shopify-app.php` which is based on environment variables. Using these variables, here is what you need to setup.

## Options

Here is an example setup:

```conf
SHOPIFY_BILLING_ENABLED=1
SHOPIFY_BILLING_TYPE=recurring
SHOPIFY_BILLING_PLAN="Demo Plan"
SHOPIFY_BILLING_TEST=1
SHOPIFY_BILLING_PRICE=15.00
SHOPIFY_BILLING_TRIAL_DAYS=14
```

Here is an explanation of the configuration, many are already set with sane-defaults:

### billing_enabled (required)

`SHOPIFY_BILLING_ENABLED=0` to disable billing state for application (default)

`SHOPIFY_BILLING_ENABLED=1` to enable billing state for application

### billing_type (required)

`SHOPIFY_BILLING_TYPE=recurring` for recurring monthly billing (default)

`SHOPIFY_BILLING_TYPE=single` for a one-time charge

### billing_plan (optional)

`SHOPIFY_BILLING_PLAN="Your plan name"` for a plan name to display to the customer

### billing_price (required)

`SHOPIFY_BILLING_PRICE=0.00` for a price of the plan

### billing_trial_days (optional)

`SHOPIFY_BILLING_TRIAL_DAYS=0` for number of days for trial (default: 7)

### billing_test (optional)

`SHOPIFY_BILLING_TEST=0` to disable testing mode (default)

`SHOPIFY_BILLING_TEST=1` to enable testing mode

### billing_redirect (required)

`SHOPIFY_BILLING_REDIRECT="/url/path"` for setting the path to handle the accepting or declining of the application charge (default: /billing/proccess)

*Note: Its not recommended to change this unless you're using custom logic or overriding the billing controller.*

## Setup

Open your `.env` (or `.env.test`/`.env.development`) 