Here is a list of all available CRON jobs used by our SSL Add-on.

1. In order to enable automatic synchronization, please set up a following CRON command line (every hour suggested): 
<pre><b>0 */1 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/cron.php</b></pre>

2. In order to enable load current SSL orders status, please set up a following cron command line (every 4 hours suggested): 
<pre><b>1 */4 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/certificateStatsLoader.php</b></pre>

3. In order to send customers notifications of expiring services and create renewal invoices for services that expire within the selected number of days, set the following command line cron (once a day suggested):

<pre><b>0 0 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/notifier.php</b></pre>

4. In order to send a certificate to the client when the SSL order changes to active status, set the following command line cron (every 3 hours suggested):

<pre><b>0 3 * * * php -q /var/www/whmcs/modules/addons/GGSSLWHMCS/cron/certificateSender.php</b></pre>
