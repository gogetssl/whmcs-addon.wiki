Use these options when a certificate was ordered outside WHMCS, for example bought or renewed directly in your GoGetSSL account, or placed before you started using the module.

* **Import SSL Order** creates a new WHMCS service for the client, linked to the GoGetSSL order. This is the recommended way.
* **Link to API Order ID** (since 3.11.0) links the order to a service the client already has.

To avoid this, order and renew certificates through WHMCS: the service then stays linked to its certificate.

### To import order
1. Go to Addons -> SSLCENTER WHMCS
2. Click Import SSL Order from main menu
3. Submit API order ID
4. Select existing customer in WHMCS to add SSL to
5. Click Import button

![alt text](https://www.gogetssl.com/media/images/whmcs-import.png "Import SSL")

The module creates a new order and service for the client with the matching product, domain, SANs and next due date. The product must be set up in WHMCS with pricing for the certificate's period. If the client had an old service for the same certificate, set it to *Cancelled* manually; do not use the **Terminate** button, which cancels the order with GoGetSSL.

### Link an order to an existing service
Since 3.11.0 you can keep the client's existing service and point it to another GoGetSSL order.

1. Open the service: *Clients → client → Products/Services → SSL service*.
2. Enter the GoGetSSL API order ID in **Link to API Order ID**.
3. Click **Save Changes**.

The module checks that the order exists in your GoGetSSL account, is not cancelled, is for the same GoGetSSL product as the service and is not linked to another service. It then loads the certificate, CA bundle, dates, status and SANs from GoGetSSL and sets the service domain to the certificate's domain. The result is shown above the field and written to the activity log and the module logs.

* The previous order's certificate data is removed from the service. The stored private key is kept only when the new order was placed with the same CSR.
* To link an order for another product, change the product of the service first.
* Not available for S/MIME, code signing, ACME and Plan + Automate services.

### Configuring certificates for your clients
You can configure a certificate yourself instead of waiting for the client: click **Manage SSL** on the service page (or *Login as Owner* on the client's summary page), then complete the SSL configuration in the client area as the client would.