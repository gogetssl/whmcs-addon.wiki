## CRON jobs

The addon needs several cron jobs. The exact command lines for your installation (with your WHMCS path) are shown on **Addons → SSLCENTER WHMCS → Configuration**, in the *Crons* section.

The examples below use `/var/www/whmcs` as the WHMCS root. Replace it with your own path.

| Cron | Schedule | Required for |
|---|---|---|
| [processCronQueue](#processcronqueue-every-5-minutes) | every 5 minutes | Automatic cPanel Installation |
| [checkActiveOrders](#checkactiveorders-every-12-hours) | every 12 hours | Expiry detection, due date sync |
| [APIProcessingOrders](#apiprocessingorders-every-5-minutes) | every 5 minutes | All |
| [APIDailyStatusUpdater](#apidailystatusupdater-once-a-day) | once a day | All |
| [cron](#cron-every-hour) | every hour | All |
| [notifier](#notifier-once-a-day) | once a day | Renewal invoices, notifications, reissue reminders |
| [certificateSender](#certificatesender-every-3-hours) | every 3 hours | Sending issued certificates |
| [certificateDetailsUpdater](#certificatedetailsupdater-once-a-day) | once a day | All |
| [certificateStatsLoader](#certificatestatsloader-every-4-hours) | every 4 hours | Client Area Orders Summary |
| [APIPriceUpdater](#apipriceupdater-every-3rd-day) | every 3rd day | Price auto-download |
| [installCertificates](#installcertificates-legacy) | once a day | Legacy cPanel installation (orders before 3.1.0) |

### processCronQueue (every 5 minutes)
Processes the [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation) tasks: uploads validation files, checks validation, installs issued certificates, and reissues automatic orders before they expire.
<pre><b>*/5 * * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/processCronQueue.php</b></pre>

### checkActiveOrders (every 12 hours)
Checks issued certificates: detects expired and revoked certificates (sends the *Certificate Expired* / *Certificate Revoked* email once), and keeps the WHMCS next due / next invoice dates in sync with the subscription end date.
<pre><b>0 */12 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/checkActiveOrders.php</b></pre>

### APIProcessingOrders (every 5 minutes)
Updates the status of certificates that are being processed (pending validation).
<pre><b>*/5 * * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIProcessingOrders.php</b></pre>

### APIDailyStatusUpdater (once a day)
Updates the status of all active certificates.
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIDailyStatusUpdater.php</b></pre>

### cron (every hour)
Synchronises certificate status and expiry dates with WHMCS: sets expired or cancelled orders to Terminated and syncs the next due date.
<pre><b>0 * * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/cron.php</b></pre>

### notifier (once a day)
Sends expiration notifications, creates automatic renewal invoices (see [Renewal settings](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Notifications)) and sends the [reissue reminder](https://github.com/gogetssl/whmcs-addon/wiki/Customers-notifications#reissue-reminder) for multi-year subscriptions.
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/notifier.php</b></pre>

### certificateSender (every 3 hours)
Emails the certificate to the client once the order becomes active, using the *Send Certificate Email Template*.
<pre><b>0 */3 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateSender.php</b></pre>

### certificateDetailsUpdater (once a day)
Stores the certificate details (status, validity, SANs, certificate files) in WHMCS, so the client area loads without extra API calls.
<pre><b>0 1 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateDetailsUpdater.php</b></pre>

### certificateStatsLoader (every 4 hours)
Updates the numbers shown in the [Client Area Orders Summary](https://github.com/gogetssl/whmcs-addon/wiki/Orders-Summary).
<pre><b>1 */4 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateStatsLoader.php</b></pre>

### APIPriceUpdater (every 3rd day)
Downloads the API prices for products with **Price Auto Download** enabled. Prices are used as they are for the WHMCS default currency and converted for other currencies with the WHMCS exchange rates. If your GoGetSSL account currency differs from the WHMCS default currency, set the [currency rate](https://github.com/gogetssl/whmcs-addon/wiki/Currency-conversion).
<pre><b>0 0 */3 * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIPriceUpdater.php</b></pre>

### installCertificates (legacy)
Installs certificates in *Pending Installation* status for orders placed with the cPanel flow of versions 2.9 – 3.0. Since 3.1.0 installation is handled by `processCronQueue`. Keep it only if you still have such orders.
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/installCertificates.php</b></pre>

### Running a cron manually
Run the command line as the user that owns the WHMCS files (e.g. `www-data`), so files created by WHMCS keep the right permissions.
