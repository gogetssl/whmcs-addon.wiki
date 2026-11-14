## Addon settings

All settings are on **Addons → SSLCENTER WHMCS → Configuration**.

### API
Login (your GoGetSSL account email) and API password. See [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration).

### Technical Contact
Tick **Use Administrative Contact Details** to use the client's administrative contact as the technical contact. You can also enter a fixed technical contact for all orders (not recommended).

### CSR Generator
![CSR settings](https://www.gogetssl.com/media/images/whmcs-csr.png "CSR settings")

* **Allow To Use CSR Generator:** clients can generate the CSR in the client area. The private key is stored in WHMCS and can be downloaded by the client. Required for [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation).
* **Default country** for the CSR form.
* **Use Profile Data for CSR:** takes the CSR data from the client profile; only the Common Name has to be entered.

### Automatic cPanel Installation
* **Automatic certificate installation in cPanel**
* **Wildcard DNS Validation Timeout (minutes)**
* **Auto-Reissue Days Before Expiry**
* **Disable Hosting Module Log**

See [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation#addon-settings).

### Send Certificate Email Template
The email template used to send the issued certificate to the client.

### Client Area Orders Summary
* **Display Orders Summary:** show or hide the SSL orders summary in the client area.
* **Expires Soon:** number of days for the "Expires Soon" counter.
* **List of pages with visible sidebar:** comma-separated list of client area pages showing the sidebar, e.g. `clientareaproducts,clientareaproductdetails,clientareainvoices`. Empty = every page.

![SSL addon summary](https://www.gogetssl.com/media/images/whmcs-order-stats.png "SSL addon summary")

See [Orders Summary](https://github.com/gogetssl/whmcs-addon/wiki/Orders-Summary).

### Validation Settings
* **Disable Email Validation:** only HTTP, HTTPS and DNS validation are offered. Brands that support email validation only are not affected.
* **Email WHOIS:** offer only the generic approver addresses (admin@, administrator@, hostmaster@, postmaster@, webmaster@).

### Custom Guide on Product Page
A general guide message shown to clients while an order is being processed. Per-product messages: see [Guide Messages](https://github.com/gogetssl/whmcs-addon/wiki/Guide-Messages).

### Renewal Settings (Standard billing)
Renew button, renewal orders, automatic renewal invoices and expiration notifications for recurring and one-time orders. See [Renewal settings](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Notifications).

### Renewal Settings (Subscription billing)
Automatic renewal invoices, days before expiry and expiration notifications for subscription products (CaaS/ACME). See [CaaS/ACME](https://github.com/gogetssl/whmcs-addon/wiki/CaaS-ACME#renewal).

### Rate for currency from SSLCENTER
Exchange rate used by price auto-download when your GoGetSSL account currency differs from the WHMCS default currency. See [Currency conversion](https://github.com/gogetssl/whmcs-addon/wiki/Currency-conversion).

### Logs Settings
**Activity log:** write addon events to the WHMCS activity log. See [Log Settings](https://github.com/gogetssl/whmcs-addon/wiki/Log-Settings).

### Crons
The command lines of all cron jobs for your installation. See [CRON Jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs).
