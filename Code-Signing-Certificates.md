## Code Signing Certificates

Code signing certificates let your clients sign software, drivers and scripts, so that operating systems and browsers show who published the code and that it was not changed. The addon orders them through **GoGetSSL API v2**: the client enters the organization and an administrator contact and chooses how the certificate is delivered, the certificate authority validates the organization, and the certificate is installed on a hardware token or on the client's own HSM.

Available since 3.5.0.

### Supported products

| GoGetSSL product ID | Product | Certificate authority | Validation | Term |
|---|---|---|---|---|
| 137 | GoGetSSL Code Signing | DigiCert | Organization (OV) | 12 months |
| 138 | GoGetSSL EV Code Signing | DigiCert | Extended (EV) | 12 months |
| 39 | DigiCert Code Signing | DigiCert | Organization (OV) | 12 months |
| 89 | DigiCert EV Code Signing | DigiCert | Extended (EV) | 12 months |

The ID is the GoGetSSL product ID. It is not the ID of the product you create in WHMCS (the number in `configproducts.php?action=edit&id=...`), which is your own and can be any number. Products Creator and the product's *Module Settings* list the GoGetSSL products by name.

Prices and terms come from the GoGetSSL API v2 product list. **Cloud code signing** (GoGetSSL Cloud Code Signing, KeyLocker) is not supported by the addon.

### Certificate delivery (provisioning) methods

Since June 2023 code signing keys must be stored on certified hardware, so every order has a delivery method:

| Method | What the client needs | What happens | Extra cost |
|---|---|---|---|
| **New hardware token** | A shipping address | After the validation the certificate authority ships a new hardware token (SafeNet eToken) with the certificate installed. | Token shipping: Standard shipping, currently $120 (GoGetSSL price) |
| **Existing hardware token** | A compatible token: SafeNet eToken 5110 FIPS, 5110 CC or 5110+ FIPS | The certificate authority emails the administrator instructions to install the certificate on the token. | none |
| **Own HSM** | A CSR generated on the client's HSM (key pair created on the HSM) | The certificate authority emails the administrator instructions to download the certificate. | none |

The token itself is included in the certificate price; only its shipping is charged.

### Setup

1. **API Configuration:** the API login and password on the [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration) page are all that is needed. Code signing uses GoGetSSL API v2 with the same credentials.
2. **Products Creator:** click **Re-sync products**. The code signing products appear in the *SSLCenter Product* list.
3. Create a product for each code signing certificate you want to sell:
   * **Product Name** and **Product Group** as you like,
   * **Auto Setup:** *Automatically setup the product as soon as the first payment is received*,
   * **Pricing:** with *Automatic price download* the prices follow the GoGetSSL prices.

   For code signing products the creator:
   * turns SANs and **Require Domain** off (the client enters the organization, not a domain),
   * enables only the billing cycles of the terms GoGetSSL sells (Annually for these products); the other cycles are disabled,
   * turns *Configurable Options Upgrades* off,
   * creates the configurable option **Certificate Delivery** (see below).
4. **Products Configuration:** check the product and set it to **Enabled**.

### The "Certificate Delivery" configurable option

The client chooses the delivery method when ordering, in the configurable option **Certificate Delivery** (group *SSLCenter - &lt;product name&gt;*):

| Option | Price |
|---|---|
| New hardware token - Standard Shipping | Setup fee = GoGetSSL shipping price × currency rate × price rate |
| I already have a compatible hardware token | free |
| My own HSM (I will provide a CSR) | free |

* The shipping is a **one-time setup fee**: it is on the first invoice only, not on renewals.
* **To stop offering a method**, open *System Settings > Configurable Options*, edit the option and tick **Hide** for that choice. For example, hide *New hardware token* if you do not want to ship tokens.
* The price updater cron keeps the shipping fee in line with the GoGetSSL shipping price (products with *Automatic price download*).
* A new token is shipped **only when its shipping was paid with the order** (the *New hardware token* choice). A product without this option, and every renewal, offers the existing token or own HSM only. Do not rename the option values (the part before `|`); a value the module does not know stops the order with "contact support".

### Client flow

1. The client orders the product, chooses the **Certificate Delivery** method and pays. The service gets the status *Awaiting Configuration* and the client receives the configuration email.
2. **Configure Now** opens the code signing configuration form:
   * **Organization:** legal name, phone and registered address, filled in from the client profile. Enter them exactly as in official records; the certificate authority validates them.
   * **Administrator contact:** name, job title, email and phone. The certificate authority contacts this person by email and phone to verify the order. By default the administrator works at the organization address.
   * **Certificate delivery:** the method chosen with the order, and
     * *New hardware token*: the shipping address (by default the administrator at the organization address),
     * *Existing hardware token*: the token model,
     * *Own HSM*: the CSR.
3. After **Order certificate** the order is placed at GoGetSSL. The certificate authority validates the organization (OV) or performs the extended validation (EV) and contacts the administrator.
4. The service page shows:
   * order status (*Processing*, *Pending validation*, *Active*, ...), GoGetSSL order ID and CA order ID,
   * organization and certificate delivery,
   * order date, and the validity dates once the certificate is issued,
   * **Refresh details**.
5. When the certificate is issued, it is delivered on the shipped token, or the certificate authority emails the administrator the installation / download instructions. Code signing certificates are not downloaded from WHMCS.

The status is refreshed when the client opens the service page and by the [CRON jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs) (processing orders, daily status, synchronization).

### Admin area

The service's module tab shows the code signing details: GoGetSSL order ID, certificate ID, CA order ID, order status, organization, certificate delivery, term, validity dates and the last refresh time.

Module commands for code signing services:

* **Refresh Code Signing Details:** reads the current state from GoGetSSL.
* **Terminate:** cancels the order at GoGetSSL (not for already cancelled or expired ones).

The SSL buttons (Resend Approver Email, Reissue, View Certificate, ...) are not shown for code signing services, and the client area has no *Reissue Certificate* button.

### Cancellation

When the client requests the cancellation (*Request Cancellation* in the client area) and WHMCS processes it, or an administrator clicks **Terminate**, the module cancels the order at GoGetSSL. The reason sent to GoGetSSL is:

* *Order cancelled via WHMCS by the client* when the service has a client cancellation request,
* *Order cancelled via WHMCS by the administrator* when an administrator clicks **Terminate** in the admin area (since 3.5.1),
* *Order canceled for non-payment.* otherwise (automatic termination of unpaid services by the WHMCS cron).

The same reasons are sent when SSL and S/MIME orders are terminated.

### Renewal

When the certificate is active, the synchronization cron sets the service's next due date to the certificate's end date, so renewal invoices and expiration notifications follow the certificate.

API v2 has no code signing renewal: a renewal is a new code signing order.

* When the renewal is paid, the service goes back to *Awaiting Configuration* and the client receives the configuration email. When the addon's renewal creates a new service instead, the client configures that service like a new order.
* A renewal uses the client's **existing token** or **own HSM**: no new token is shipped, because the renewal invoice has no shipping fee. A client who needs a new token contacts you.

### Notes

* GoGetSSL charges the API prices plus VAT where VAT applies to your GoGetSSL account; set your WHMCS prices or price rate accordingly.
* The organization validation takes longer than domain validation, especially for EV, and the administrator must answer the certificate authority's emails and calls.
* Code signing services ordered for DigiCert Code Signing / DigiCert EV Code Signing with an addon version before 3.5.0 (API v1) stay on the SSL certificate flow.
