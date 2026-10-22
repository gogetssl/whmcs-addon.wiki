## Admin area actions

Open the SSL service in WHMCS: *Clients → client → Products/Services → SSL service*.

### Standard WHMCS module commands
* **Create:** creates the order with GoGetSSL. The service becomes *Active* and the client can configure the certificate.
* **Suspend / Unsuspend:** suspends the service in WHMCS; the client cannot configure or manage the certificate while suspended.
* **Terminate:** cancels the order with GoGetSSL.
* **Renew:** renews the certificate.

### Addon buttons
* **Manage SSL:** logs in as the client and opens the certificate page.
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
