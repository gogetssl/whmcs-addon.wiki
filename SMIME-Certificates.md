## S/MIME Certificates

S/MIME (email signing) certificates let your clients sign and encrypt their emails. The addon orders them through **GoGetSSL API v2**: the client enters the email address(es) to secure, the certificate authority validates the mailbox by email, and the certificate is delivered to that mailbox.

Available since 3.4.0.

### Products

| GoGetSSL product ID | Product | Certificate authority | Validation |
|---|---|---|---|
| 90 | SMIME Mailbox Validation Multipurpose (MVM) | Sectigo | Mailbox |
| 87 | SMIME Mailbox Validation Strict (MVS) | Sectigo | Mailbox |
| 88 | SMIME Organization Validation Multipurpose (OVM) | Sectigo | Mailbox + organization |
| 171 | Secure Email for Individual | DigiCert | Mailbox |
| 172 | Secure Email for Business | DigiCert | Mailbox + organization |

The ID is the GoGetSSL product ID. It is not the ID of the product you create in WHMCS (the number in `configproducts.php?action=edit&id=...`), which is your own and can be any number. Products Creator and the product's *Module Settings* list the GoGetSSL products by name.

The addon recognises S/MIME products from the GoGetSSL API v2 product list (`"category": "smime"`), so S/MIME products GoGetSSL adds later work without a module update. Terms and prices come from the same list (currently 12 and 24 months).

### Setup

1. **API Configuration:** the API login and password on the [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration) page are all that is needed. S/MIME uses GoGetSSL API v2 with the same credentials.
2. **Products Creator:** click **Re-sync products**. The S/MIME products appear in the *SSLCenter Product* list.
3. Create a product for each S/MIME certificate you want to sell:
   * **Product Name** and **Product Group** as you like,
   * **Auto Setup:** *Automatically setup the product as soon as the first payment is received*,
   * **Months:** the certificate term (12 or 24),
   * **Pricing:** set the prices. Since 3.5.0 the creator enables only the billing cycles of the terms GoGetSSL sells (Annually = 12 months, Biennially = 24 months) and disables the others; the price updater and Products Configuration keep it that way for recurring products.

   The creator turns SANs off and **Require Domain** off for S/MIME products: the client enters email addresses, not domains, when configuring the certificate. Additional email addresses are entered on the configuration form, not bought as SANs.
4. **Products Configuration:** check the product and set it to **Enabled**. With *Automatic price download* the WHMCS prices follow the GoGetSSL prices.

Billing cycle and certificate term: Annually = 12 months, Biennially = 24 months. When the product does not offer the term of the billing cycle, a 12-month certificate is ordered.

### Client flow

1. The client orders and pays the product. The service gets the status *Awaiting Configuration* and the client receives the configuration email.
2. **Configure Now** opens the S/MIME configuration form:
   * **Email address to secure:** filled in with the client's email. The certificate is issued for this mailbox.
   * **Additional email addresses** (optional, one per line): added as alternative names when the product supports them. The API rejects more addresses than the product allows.
   * **Organization** and **Administrator contact:** only for organization-validated products (OVM, Secure Email for Business), filled in from the client profile. The certificate authority validates the organization and contacts the administrator.
   * **Certificate Signing Request (CSR)** (optional): paste a CSR only if the client created the private key. Without a CSR, the client follows the certificate collection instructions in the email from the certificate authority.
3. After **Order certificate**, the certificate authority emails every address. The client opens that email and confirms the mailbox.
4. The service page shows:
   * order status (*Processing*, *Pending validation*, *Active*, ...), GoGetSSL order ID and CA order ID,
   * each email address with *Validated* / *Awaiting validation*,
   * order date, and the validity dates once the certificate is issued,
   * **Refresh details**.
5. When the certificate is issued, the certificate authority sends it, or a link to collect it, to the email address of the certificate. It is not downloaded from WHMCS.

The status is refreshed when the client opens the service page and by the [CRON jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs) (processing orders, daily status, synchronization).

### Admin area

The service's module tab shows the S/MIME details: GoGetSSL order ID, S/MIME certificate ID, CA order ID, order status, emails with their validation state, term, whether the client used their own CSR, validity dates and the last refresh time.

Module commands for S/MIME services:

* **Refresh S/MIME Details:** reads the current state from GoGetSSL.
* **Terminate:** cancels the certificate at GoGetSSL (not for already cancelled or expired ones).

The SSL buttons (Resend Approver Email, Reissue, View Certificate, ...) are not shown for S/MIME services, and the client area has no *Reissue Certificate* button.

### Renewal

When the certificate is active, the synchronization cron sets the service's next due date to the certificate's end date, so renewal invoices and expiration notifications follow the certificate.

API v2 has no S/MIME renewal: a renewal is a new S/MIME order.

* With **Renew order via existing order**, paying the renewal invoice puts the service back to *Awaiting Configuration* and sends the configuration email. The client then configures the new certificate.
* Otherwise the renewal invoice creates a new service, which the client configures like a new order.

### Notes

* Make sure clients enter a mailbox they can receive email at: the certificate authority validates every address by email.
* Organization-validated products take longer: after the email validation, the certificate authority validates the organization.
* Reissue reminder emails are not sent for S/MIME certificates.
