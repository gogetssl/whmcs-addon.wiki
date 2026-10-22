There are multiple options for the renewal process controlled by the SSL Addon. By default, the addon starts sending the expiration notifications messages before 30 days; however, you can set a manual period.

![alt text](https://www.gogetssl.com/media/images/whmcs-renew.png "SSL Renewal settings")

* Visible "Renew" button in Client Area. Allow enable/disable renewal button for end customers
* Renew order via existing order. If enabled, the WHMCS will renew the expiring order within the same order. The original expiring order will be overwritten. If disabled, the WHMCS will create new order, in that case the end-customer would have both orders available, expiring and renewal
* Create automatic renewal invoice within 30-21-14-7-3-1-0 days before expiration
* Send expiration notifications. 
* Automatic processing of renewal orders. If enabled, WHMCS would initiate the renewal process automatically. If disabled, the order will be renewed only if a customer clicks the "RENEW" button. 
* Set the status of Unpaid for renewal invoices (default is payment pending)

### Subscription billing
For subscription products (CaaS/ACME) the separate **Renewal Settings (Subscription billing)** block sets automatic renewal invoices, the number of days before expiry and expiration notifications. See [CaaS/ACME → Renewal](https://github.com/gogetssl/whmcs-addon/wiki/CaaS-ACME#renewal).

### Reissue reminders
Multi-year subscription certificates also get a reissue reminder. See [Customer notifications](https://github.com/gogetssl/whmcs-addon/wiki/Customers-notifications#reissue-reminder).