A default view is provided by this package for declined billing, or issues with billing.

To create your own, create `resources/views/vendor/shopify-app/billing/error.blade.php`.

One variable is passed to the view, `$message` (usage: `{{ $message }}`) which contains the human-friendly error message.
