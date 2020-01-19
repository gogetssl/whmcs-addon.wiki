### Here is a list of all available CRON jobs used by our SSL Add-on.

In order to enable automatic synchronization, please set up a following CRON command line (every hour suggested): 
<pre><b>0 */1 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/cron.php</b></pre>

In order to enable load current SSL orders status, please set up a following cron command line (every 4 hours suggested): 
<pre><b>1 */4 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/certificateStatsLoader.php</b></pre>

In order to send customers notifications of expiring services and create renewal invoices for services that expire within the selected number of days, set the following command line cron (once a day suggested):
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/notifier.php</b></pre>

In order to send a certificate to the client when the SSL order changes to active status, set the following command line cron (every 3 hours suggested):
<pre><b>0 3 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/certificateSender.php</b></pre>

In order to synchronize the WHMCS product prices with the API product prices, set the following command line cron (every 3rd day suggested):
<pre><b>0 0 */3 * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIPriceUpdater.php</b></pre>

_**[Release 2.3.0]**_ In order to synchronize certificate details in WHMCS with the certificate details in API, set the following command line cron (once a day suggested):
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateDetailsUpdater.php</b></pre>
