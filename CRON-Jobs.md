### Here is a list of all available CRON jobs used by our SSL Add-on.

The CRON checks SSL status for all "Active" certificates. We suggest to run it is once a day, no need to run more frequently, as active certs never change statuses often. 
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIDailyStatusUpdater.php</b></pre>

The CRON checks SSL status for all "Processing" certificates. We suggest to run it every 5 minutes.
<pre><b>/5 * * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIProcessingOrders.php</b></pre>

The CRON updates "[Client Area Orders Summary](https://github.com/gogetssl/whmcs-addon/wiki/Addon-Feature-setup#client-area-orders-summary)". We suggest to run once a day.
<pre><b>1 */4 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateStatsLoader.php</b></pre>

The CRON send customers notifications of expiring services and create renewal invoices for services that expire within the selected number of days(once a day suggested):
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/notifier.php</b></pre>

In order to send a certificate to the client when the SSL order changes to active status, set the following command line cron (every 3 hours suggested):
<pre><b>0 3 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateSender.php</b></pre>

In order to synchronize the WHMCS product prices with the API product prices, set the following command line cron (every 3rd day suggested):
<pre><b>0 0 */3 * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/APIPriceUpdater.php</b></pre>

The CRON requires to update Product settings in the SQL. We suggest running it is once a day.
<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/SSLCENTERWHMCS/cron/certificateDetailsUpdater.php</b></pre>
