## AutoInstall SSL (+ Automate)

AutoInstall SSL products are subscriptions where the certificate is **installed and renewed automatically by GoGetSSL's AutoInstall SSL service** on the client's server. The client sets it up once through the AutoInstall SSL panel, and no manual CSR, validation or installation is needed afterwards.

Available since 3.1.4. RapidSSL and GeoTrust plan variants since 3.1.6.

> Not the same as [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation), where **this addon** installs a standard certificate on the client's cPanel account in WHMCS.

### Products

| API product ID | Product |
|---|---|
| 400 | RapidSSL Plan + Automate |
| 401 | RapidSSL Wildcard Plan + Automate |
| 402 | GeoTrust DV Plan + Automate |
| 403 | GeoTrust DV Wildcard Plan + Automate |

The addon recognises AutoInstall SSL products by these API product IDs (since 3.1.9).

### Setup

1. Make sure the API login and password are set on the [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration) page. AutoInstall SSL uses GoGetSSL API v2 with the same credentials.
2. In **Products Creator**, create a product from one of the products above. Use **Re-sync products** first if they are not listed.
3. In **Products Configuration**, check the pricing and set the product to **Enabled**.
4. Set the product to *Automatically setup the product as soon as the first payment is received*.

### Client flow

1. The client orders and pays the product.
2. **Configure Now** opens the AutoInstall SSL configuration page. The client enters the domain (or `*.domain` for wildcard plans) and creates the subscription.
3. The service page shows:
   * order status, domain, AutoInstall status and next renewal date,
   * **Get started / Login** and **Manage AutoInstall SSL** links (single sign-on to the AutoInstall SSL panel, where the client completes the installation),
   * **Refresh details**,
   * **Stop Auto-Renewal**: the subscription stays active until the end of the term and is not renewed,
   * **Cancel Subscription**: cancels the subscription; the WHMCS service is set to *Cancelled*.

### Notes

* Reissue reminder emails are not sent for AutoInstall SSL products, because the certificate is reissued automatically.
* Renewal of the subscription is billed through the normal WHMCS invoice for the service.
