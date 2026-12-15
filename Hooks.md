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

### SSLCenter_DcvDataUpdated
Available since 3.8.0. Runs every time GoGetSSL gives new domain validation (DCV) data, so you can put the DNS validation records into your own DNS:

| `action` | When |
|---|---|
| `order` | New order: classic step three or the SSL Configuration page |
| `renew` | Renewal: WHMCS Renew or a paid renewal invoice |
| `reissue` | Reissue: client area, admin area or the automatic reissue of the cron queue |
| `dcv_change` | The client changed the validation method |

```php
<?php
add_hook('SSLCenter_DcvDataUpdated', 1, function ($vars) {
    // $vars['serviceid']    (int)    WHMCS service ID
    // $vars['userid']       (int)    WHMCS client ID
    // $vars['action']       (string) order | renew | reissue | dcv_change
    // $vars['source']       (string) client_area | admin_area | cron | ssl_configuration | invoice | whmcs_renew
    // $vars['domain']       (string) main domain of the certificate
    // $vars['api_order_id']          GoGetSSL order ID
    // $vars['api_response'] (array)  GoGetSSL API response of the call
    // $vars['order_status'] (array)  GoGetSSL order status after the call (approver_method, san[].validation)
    // $vars['dns_records']  (array)  DNS validation records, ready to use

    foreach ($vars['dns_records'] as $record) {
        // $record['domain'] - domain it validates (e.g. *.example.com)
        // $record['name']   - record name, without the trailing dot
        // $record['type']   - CNAME or TXT
        // $record['value']  - CNAME target or TXT value (without quotes)
    }
});
```

`dns_records` is empty when the order uses e-mail or HTTP/HTTPS validation; the file name and content for HTTP/HTTPS are in `order_status` (`approver_method`, `san[].validation`). An exception in your hook is written to the WHMCS module log (Utilities > Logs > Module Log) and does not stop the order.

`SSLCenter_StepThree` keeps running for new orders only, as before.
