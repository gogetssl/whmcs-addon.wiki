## About
This module is used for ordering, configuring, and automatically installing SSL certificates in cPanel
via GoGetSSL WHMCS SSL addon. For automatic certificate validation and installation to work correctly, you must use cPanel
services in WHMCS.

## Configuration & Installation
* Login to the server where your WHMCS is located
* Copy all files from the package to the server (in the WHMCS directory)
* Log in to the WHMCS admin panel
* Go to System Settings → Addon Modules
* Activate the SSLCENTER WHMCS module; if you already had it installed, you do not need
to do this
* Select appropriate permissions for this module to make it available in the Addons tab
* Now go to Addons → SSLCENTER WHMCS
* Full documentation for the standard SSLCENTER WHMCS module can be found [here](https://github.com/gogetssl/whmcs-addon/wiki)
* The new cron has been added to the module; add it to crontab for the certificate installation to work properly; cron runs once a day
`0 0 * * * php -q /home/dev24/public_html/dev/modules/addons/SSLCENTERWHMCS/cron/installCertificates.php`


* Check these options for proper work of the plugin

![git_cpanel_auto_02](https://github.com/gogetssl/whmcs-addon/assets/36668842/a60ecef1-11e3-4309-8337-74e5b027aa19)
* Two new tabs, Orders and Logs, have been added to the module
* In the Orders tab, you will find all SSL orders that have been placed since the installation of the current version of the module.

![git_cpanel_auto_03](https://github.com/gogetssl/whmcs-addon/assets/36668842/6041d9f5-258a-4c9e-90e6-1c0d64fcdc2f)

* In the Logs tab you will find logs regarding the validation and installation of certificates in cPanel.

![git_cpanel_auto_04](https://github.com/gogetssl/whmcs-addon/assets/36668842/fec9bd02-a62a-4205-a948-c2920b581bc5)

* Please remember that to use certificate installation in cPanel, a given client account in WHMCS must have an active cPanel service

## Flow

* Log in as a client to WHMCS
* You can check to be sure whether the client account has active cPanel services

![git_cpanel_auto_05](https://github.com/gogetssl/whmcs-addon/assets/36668842/81c6948f-ffd7-4636-b119-97f3783a4d30)

* Now you can proceed to ordering an SSL certificate

![git_cpanel_auto_06a](https://github.com/gogetssl/whmcs-addon/assets/36668842/71a1b424-14a1-4ce2-80d1-e50f8959944a)

* After ordering and paying for the certificate, proceed to the certificate configuration

![git_cpanel_auto_07](https://github.com/gogetssl/whmcs-addon/assets/36668842/b30ca106-a8ef-498a-911d-d8aa1e6ec25b)

![git_cpanel_auto_08](https://github.com/gogetssl/whmcs-addon/assets/36668842/a2c51dae-3b60-45a4-8c8f-0b9a1ec29dbf)

* In this tab, you can select the appropriate domain from cPanel; if you do not have any cPanel service, this step will be skipped

