## Admin area actions

Open the SSL service in WHMCS: *Clients → client → Products/Services → SSL service*.

### Standard WHMCS module commands
* **Create:** creates the order with GoGetSSL. The service becomes *Active* and the client can configure the certificate.
* **Suspend / Unsuspend:** suspends the service in WHMCS; the client cannot configure or manage the certificate while suspended.
* **Terminate:** cancels the order with GoGetSSL.
* **Renew:** renews the certificate.

### Addon buttons
* **Manage SSL:** logs in as the client (the same way as *Login as Owner*) and opens the certificate page of this service in a new tab. Use it to configure or manage the certificate for your client. Fixed for WHMCS 9 in 3.11.1.
* **Resend Approver Email:** resends the validation email.
* **Change Approver Email:** changes the approver email of the order.
* **Resend Certificate:** emails the issued certificate to the client.
* **View Certificate:** shows the certificate, CA bundle and CSR.
* **Reissue Certificate:** reissues the certificate (new CSR, changed SANs).
* **Recheck Certificate Details:** reloads the order details from GoGetSSL.

![Admin Area Actions](https://www.gogetssl.com/media/images/whmcs-admin2.png "Admin Area Actions")

### Module tab
The *Module* tab of the service shows the API order ID, partner order ID, configuration and order status, domain, validity dates and SANs.

**Install certificate on** (since 3.2.0): choose which of the client's cPanel hosting services the certificate is installed on, and switch on automatic installation and reissue. Click **Save Changes** to apply. See [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation#install-certificate-on).

![Admin Module tab](https://raw.githubusercontent.com/wiki/gogetssl/whmcs-addon/images/admin-module-tab.png "Admin Module tab")

**Link to API Order ID** (since 3.11.0): shows another GoGetSSL order on this service, for example a certificate you bought or renewed directly in your GoGetSSL account. Enter the GoGetSSL API order ID and click **Save Changes**. Leave the field empty to keep the current order. See [Manual Import](https://github.com/gogetssl/whmcs-addon/wiki/Manual-Import#link-an-order-to-an-existing-service).
