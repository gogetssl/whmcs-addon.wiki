# GoGetSSL WHMCS SSL Addon (SSLCENTERWHMCS)

Free WHMCS addon to sell, configure, validate, install and renew GoGetSSL, Sectigo, DigiCert, GeoTrust, RapidSSL and Thawte SSL certificates through the [GoGetSSL](https://www.gogetssl.com) reseller API.

* **Latest version and downloads:** [Releases](https://github.com/gogetssl/whmcs-addon/releases)
* **Full change history:** `release_notes.txt` in the module package
* **Compatibility:** WHMCS 7.x – 9.x
* **Questions, bugs, feature requests:** [Issues](https://github.com/gogetssl/whmcs-addon/issues/new/choose)

## What the addon does

* **Standard SSL certificates** (DV / OV / EV, wildcard, multi-domain, FLEX): ordering, CSR generation, domain validation (email, HTTP, HTTPS, DNS), reissue, renewal and downloads directly from WHMCS. See [SSL Certificates](https://github.com/gogetssl/whmcs-addon/wiki/SSL-Certificates).
* **Automatic cPanel Installation:** validation files, DNS records, installation and reissue on the client's own cPanel or cPanel Extended hosting, handled by cron. See [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation).
* **Sectigo CaaS (ACME)** subscription product: certificates issued and renewed by the client's own ACME client. See [CaaS/ACME](https://github.com/gogetssl/whmcs-addon/wiki/CaaS-ACME).
* **AutoInstall SSL (+ Automate)** subscription products: RapidSSL and GeoTrust plans installed and renewed automatically. See [AutoInstall SSL](https://github.com/gogetssl/whmcs-addon/wiki/AutoInstall-SSL).
* **S/MIME certificates** (Sectigo and DigiCert email signing) ordered through GoGetSSL API v2, with mailbox and organization validation. See [S/MIME Certificates](https://github.com/gogetssl/whmcs-addon/wiki/SMIME-Certificates).
* **Code signing certificates** (GoGetSSL and DigiCert, OV and EV) ordered through GoGetSSL API v2, delivered on a new or existing hardware token or the client's own HSM. See [Code Signing Certificates](https://github.com/gogetssl/whmcs-addon/wiki/Code-Signing-Certificates).
* **DigiCert X9 PKI for TLS** (OV, server and/or client authentication) ordered through GoGetSSL API v2, with the key usage chosen by the client. See [X9 PKI Certificates](https://github.com/gogetssl/whmcs-addon/wiki/X9-PKI-Certificates).
* **Multi-year subscriptions**, automatic renewal invoices, expiration and reissue reminders. See [Renewal](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Process).
* **Pricing tools:** automatic price download, mark-up, per-client commission, currency conversion.

## Latest major updates

### 3.11.0 – 3.11.1
* **Link to API Order ID** on the admin service page: show a certificate bought or renewed in your GoGetSSL account on the client's existing service. See [Manual Import](https://github.com/gogetssl/whmcs-addon/wiki/Manual-Import#link-an-order-to-an-existing-service).
* **Manage SSL** button works again on WHMCS 9: it logs in as the client and opens the certificate page in a new tab.

### 3.6.0
* [DigiCert X9 PKI for TLS](https://github.com/gogetssl/whmcs-addon/wiki/X9-PKI-Certificates): OV certificate from the X9 Financial PKI with a *Certificate Usage* choice (server and/or client authentication, key encipherment), up to 249 SANs priced from GoGetSSL, renewal linked to the previous certificate.
* OV and EV certificate page: the organization and contacts the client submitted are shown before the certificate is issued, with an organization validation note; the admin service page shows the organization too.

### 3.5.0
* [Code signing certificates](https://github.com/gogetssl/whmcs-addon/wiki/Code-Signing-Certificates): GoGetSSL Code Signing, GoGetSSL EV Code Signing, DigiCert Code Signing and DigiCert EV Code Signing, with a *Certificate Delivery* option (new hardware token with the shipping as a one-time fee, existing token, own HSM).
* S/MIME and code signing products are sold only for the billing cycles that match a GoGetSSL term.

### 3.4.0
* [S/MIME certificates](https://github.com/gogetssl/whmcs-addon/wiki/SMIME-Certificates): Sectigo SMIME MVM / MVS / OVM and DigiCert Secure Email for Individual / Business, ordered and tracked from WHMCS.

### 3.3.0
* All client area texts of the module are translatable (both language folders and their `overrides` folders are loaded). See [Translation](https://github.com/gogetssl/whmcs-addon/wiki/Translation).
* Certificate Activity with pagination, and date and time in the WHMCS date format.
* All certificates use the redesigned [certificate page](https://github.com/gogetssl/whmcs-addon/wiki/Certificate-Page), including orders placed before 2.9.0.

### 3.2.0 – 3.2.1
* **Install certificate on:** choose the client's cPanel hosting service for each certificate, in the admin and client area. See [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation#install-certificate-on).
* Automatic installation can be switched on for existing certificates.
* ModulesGarden **cPanel Extended** supported.
* Module upgrades no longer overwrite customised email templates. See [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates).
* Security: automation only uses the client's own Active or Suspended hosting services.

### 3.1.x
* New SSL Configuration page and redesigned certificate page.
* Automatic cPanel Installation rebuilt around a cron queue (validation, installation, automatic reissue).
* [AutoInstall SSL (+ Automate)](https://github.com/gogetssl/whmcs-addon/wiki/AutoInstall-SSL) products.
* Revalidate button with a 3-minute cooldown, View Certificate (CRT), CSR / CRT / PEM downloads.
* Reissue reminders sent once per certificate within its last 30 days.

### 3.0.x
* [Sectigo CaaS (ACME)](https://github.com/gogetssl/whmcs-addon/wiki/CaaS-ACME) subscription product, GoGetSSL API v2.
* Compatibility with [Lagom Smart Order Form](https://www.modulesgarden.com/products/whmcs/lagom-smart-order-form) from ModulesGarden.

### 2.12.0
* WHMCS 9 support.

### Earlier
* 2.9.0: first version of Automatic cPanel Installation (previously called "cPanel AutoSSL").
* 2.7.0: ModulesGarden DNS Manager integration, [FLEX SSL](https://github.com/gogetssl/whmcs-addon/wiki/FLEX-SSL).
* 2.5.4a: [sub-resellers](https://github.com/gogetssl/whmcs-addon/wiki/Sub-Resellers-module) through ModulesGarden Products Reseller.
* 2.5.0c: HTTP/DNS validation for DigiCert brands, LEI codes, [subscription dates](https://github.com/gogetssl/whmcs-addon/wiki/Subscription-SSL).

## Where to start

1. [Installation](https://github.com/gogetssl/whmcs-addon/wiki/Installation), or [Upgrade](https://github.com/gogetssl/whmcs-addon/wiki/Upgrade) from an older version
2. [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration)
3. [CRON Jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs)
4. [Product Configuration](https://github.com/gogetssl/whmcs-addon/wiki/Product-Configuration)
5. [Addon Settings](https://github.com/gogetssl/whmcs-addon/wiki/Addon-Feature-setup)

The menu on the right lists all pages.
