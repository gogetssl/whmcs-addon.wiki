## Translation and text changes

All texts of the addon come from language files. The language follows the WHMCS language of the admin or client.

### Where the texts are
| Folder | Texts |
|---|---|
| `modules/servers/SSLCENTERWHMCS/langs/` | **Client area**: certificate page, SSL configuration, ACME and AutoInstall SSL pages, Certificate Activity |
| `modules/addons/SSLCENTERWHMCS/langs/` | **Admin area**: addon pages and settings |

Both folders are loaded in the admin and client area (since 3.3.0), so a text can be translated or changed in either folder.

### Translate or change texts without losing them on upgrade
Do **not** edit `english.php` directly; it is replaced by every upgrade. Use the `overrides` folder instead:

1. Create `langs/overrides/<language>.php` in the module folder, e.g. `modules/servers/SSLCENTERWHMCS/langs/overrides/portuguese.php`. The file name must match the WHMCS language name (as in `lang/` of your WHMCS, e.g. `portuguese-pt`, `german`, `spanish`).
2. Add only the texts you want to change, with the same keys as in `english.php`:

```php
<?php
$_LANG['serverCA']['home']['sslSerial']                = 'Número de série';
$_LANG['serverCA']['home']['sslCertExpires']           = 'Expiração do certificado';
$_LANG['serverCA']['home']['sslSubscriptionEndsLabel'] = 'Fim da subscrição';
$_LANG['serverCA']['home']['installTargetTitle']       = 'Instalação automática no cPanel';
```

3. Save the file as **UTF-8**.

How the files are combined:
* `overrides` always win over the standard files.
* Texts missing from your translation are shown in English (per text, since 3.3.0).
* Override files are not part of the package, so upgrades keep them.

To change texts in English, use `overrides/english.php`.

### Useful key groups
* `serverCA > home > ssl*`: certificate page labels and buttons
* `serverCA > home > activity*`: [Certificate Activity](https://github.com/gogetssl/whmcs-addon/wiki/Certificate-Page#certificate-activity) messages, with placeholders `{domain}`, `{method}`, `{expiry}`
* `serverCA > home > installTarget*`: "Install certificate on" panel
* `serverCA > home > revalidate*`: Revalidate button
* `serverCA > home > acme*` / `ais*`: CaaS/ACME and AutoInstall SSL pages
* `serverCA > home > sslConfig*`: SSL Configuration page

### Email templates
Email texts are WHMCS email templates, not language files. Translate them in WHMCS. See [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates).
