## Customer notifications

Most notifications are sent by the [notifier cron](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs#notifier-once-a-day), once a day:

<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/notifier.php</b></pre>

### Expiration notifications
Template **SSLCenter - Service Expiration**. Sent before the certificate expires when *Send expiration notifications* is enabled for the billing type (recurring, one-time, subscription) in the [renewal settings](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Notifications).

### Renewal invoices
Created before expiry when *Create automatic renewal invoice* is enabled, with the selected number of days. See [Renewal](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Process).

### Reissue reminder
Template **SSLCenter - Reissue**. For multi-year [subscription certificates](https://github.com/gogetssl/whmcs-addon/wiki/Subscription-SSL), the certificate has to be reissued during the subscription term. The client receives one reminder per certificate when:

* the WHMCS service is *Active*,
* the product's *Max Months* is over 12 (multi-year subscription),
* the current certificate expires within the next **30 days** and has not expired yet,
* the subscription continues at least 30 days after this certificate (the last certificate of a subscription needs a renewal, not a reissue).

It is sent **once per certificate**: if the cron misses a day, it is sent on the next run; after a reissue, the new certificate gets its own reminder.

Not sent for CaaS/ACME, AutoInstall SSL and [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation) orders, which are reissued automatically.

### Certificate issued
Template selected in *Send Certificate Email Template* (default **SSLCenter - Send Certificate**), sent by the certificateSender cron when the certificate becomes active.

### Other notifications
Automatic installation, ACME and expiry/revocation emails are listed in [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates).
