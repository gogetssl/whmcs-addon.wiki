## DigiCert X9 PKI Certificates

DigiCert X9 PKI for TLS is an organization-validated (OV) TLS certificate issued from the X9 Financial PKI, a certificate hierarchy for the financial services industry. Besides a server certificate, it can be issued for client authentication (mutual TLS); the client chooses the key usage written into the certificate.

The addon orders it through **GoGetSSL API v2** (the product is not available in API v1). After the order, the certificate is handled like any other SSL certificate: validation, status, downloads, reissue and cancellation use the regular SSL flow with the same GoGetSSL order ID.

Available since 3.6.0.

### Product

| GoGetSSL product ID | Product | Certificate authority | Validation | SANs | Wildcard |
|---|---|---|---|---|---|
| 192 | DigiCert X9 PKI for TLS | DigiCert (X9 Financial PKI) | Domain + organization (OV) | up to 249 single names | No |

The ID is the GoGetSSL product ID. It is not the ID of the product you create in WHMCS (the number in `configproducts.php?action=edit&id=...`), which is your own and can be any number. Products Creator and the product's *Module Settings* list the GoGetSSL products by name.

Terms and prices come from the GoGetSSL API v2 product list. An additional SAN is charged for every term.

### Setup

1. **API Configuration:** the API login and password on the [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration) page are all that is needed. The X9 order goes through GoGetSSL API v2 with the same credentials.
2. **Products Creator:** click **Re-sync products**. *DigiCert X9 PKI for TLS* appears in the *SSLCenter Product* list.
3. Create the product:
   * **Product Name** and **Product Group** as you like,
   * **Auto Setup:** *Automatically setup the product as soon as the first payment is received*,
   * **Pricing:** the creator enables only the billing cycles of the terms GoGetSSL sells and disables the others.

   The creator turns wildcard SANs off and adds the configurable option **Additional Single domain SAN's** with the API maximum (249) and the GoGetSSL price per SAN for each billing cycle. Hide or limit the option in WHMCS if you don't want to sell SANs.
4. **Products Configuration:** check the product and set it to **Enabled**. With *Automatic price download* the product prices and the SAN prices follow the GoGetSSL prices (Products Configuration *update prices* and the price updater cron).

### Client flow

1. The client orders and pays the product. The service gets the status *Awaiting Configuration* and the client receives the configuration email.
2. **Configure Now** opens the [SSL configuration](https://github.com/gogetssl/whmcs-addon/wiki/Configuration) form, as for other OV certificates: CSR (own or generated), domain validation method (email, HTTP, HTTPS, DNS), SAN names, organization details and the administrative / technical contacts. X9 adds the **Certificate Usage** section:
   * **Extended key usage:** *Server and client authentication* (default), *Server authentication only* or *Client authentication only*,
   * **Add key encipherment (RSA key) / key agreement (ECC key):** optional. Digital signature is always included.

   The usage is written into the certificate and cannot be changed later.
3. After the order is placed, the client completes the domain validation. DigiCert also validates the organization: it emails and calls the administrative contact to confirm the organization details and that the contact is authorized. The certificate is issued when both validations are complete.
4. The [certificate page](https://github.com/gogetssl/whmcs-addon/wiki/Certificate-Page) shows:
   * Type *OV* and the organization, address and contacts the client submitted, already before the certificate is issued,
   * the **Key usage** row (for example *Server and client authentication, digital signature, key encipherment / key agreement*),
   * an *Organization validation* note above the validation instructions,
   * downloads, reissue and installation once the certificate is issued, as for other SSL certificates.

Limits:

* Wildcard names (`*.example.com`) are refused, both as the common name and as SANs.
* IP addresses can be added as SANs; they are validated by HTTP.
* A certificate for **client authentication only** cannot secure a website: automatic installation is not offered (the client chooses manual installation) and the certificate page has no install button. The client downloads the certificate and installs it.

### Admin area

The service's module tab shows the usual SSL order details plus:

* **Key Usage (X9):** the key usage the client chose,
* **Organization**, **Organization Address** and **Organization Phone:** the organization details the client submitted.

The SSL module commands (Refresh, Reissue, Resend Approver Email, View Certificate, Terminate, ...) work as for other SSL certificates.

### Renewal

A renewal is a new X9 order with the **same key usage** as the previous certificate. When the renewal is ordered within the last 30 days of the previous certificate, it is linked to it and the remaining days are carried over. Earlier, or after the expiry, it is a plain new order. The client configures the renewal as usual. See [Renewal](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Process).

### Notes

* Make sure the organization details and the administrative contact are correct: DigiCert calls this contact during the organization validation, which takes longer than the domain validation.
* The organization and contacts the client submitted are stored with the order and shown on the client and admin pages. Status updates from GoGetSSL (CRON jobs, the client's *Sync* button) only fill in missing values and never overwrite what the client submitted.
