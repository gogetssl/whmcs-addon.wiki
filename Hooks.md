## Hooks

The addon runs custom WHMCS hooks you can use in your own code (e.g. a file in `includes/hooks/`).

### SSLCenter_StepThree
Available since 2.12.1. Runs after an SSL order has been placed with GoGetSSL, at the end of the configuration.

```php
<?php
add_hook('SSLCenter_StepThree', 1, function ($vars) {
    // $vars['serviceid']     (int)   WHMCS service ID
    // $vars['userid']        (int)   WHMCS client ID
    // $vars['api_ssl_order'] (array) GoGetSSL API response of the new order
    // $vars['order_details'] (array) order details stored by the addon

    logActivity('SSL order placed for service #' . $vars['serviceid']);
});
```

Use it to notify external systems, start your own provisioning, or update a CRM.
