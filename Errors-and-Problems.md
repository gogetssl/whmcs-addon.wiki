## Errors and problems

### "Check your username and password"
Shown on certificate pages when the GoGetSSL API rejects the credentials. Generate a new API password and save it on the [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration) page.

### "Can not fetch Web Server list, please refresh page or contact support"
Appears during ordering when the API password is wrong or expired. Regenerate the API password as above.

### Texts are shown in English although a translation exists
Put your translation in `langs/overrides/<language>.php` of the module, saved as UTF-8, with the WHMCS language name as file name. Before 3.3.0 the client area did not load the server module's language files. Upgrade to the latest version. See [Translation](https://github.com/gogetssl/whmcs-addon/wiki/Translation).

### Customised email templates were replaced after an upgrade
Fixed in 3.2.0: upgrades no longer change existing templates. See [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates).

### Certificate is not installed automatically on cPanel
See the troubleshooting table on [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation#troubleshooting). Most common causes: the cron queue is not running, the private key is not stored (own CSR), or the domain is not on one of the client's own active cPanel accounts.

### Statuses, dates or renewal invoices are not updated
Check that all [CRON jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs) are set up and run as the WHMCS file owner.

### Where to find details about an error
* WHMCS → System Logs → **Module Log** (API requests and responses; enable module logging temporarily)
* WHMCS → System Logs → **Activity Log** (see [Activity Log](https://github.com/gogetssl/whmcs-addon/wiki/Activity-LOG))
* Addons → SSLCENTER WHMCS → **Logs** (automatic cPanel installation)
* To see PHP errors on screen, enable *Display Errors* in WHMCS → General Settings → Other, temporarily.
