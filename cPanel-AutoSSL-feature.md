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

![git_cpanel_auto_06b](https://github.com/gogetssl/whmcs-addon/assets/36668842/17a05b45-f490-45fc-a3be-6d6fceead67b)

* After ordering and paying for the certificate, proceed to the certificate configuration

![git_cpanel_auto_07b](https://github.com/gogetssl/whmcs-addon/assets/36668842/0324d51c-cbd8-48cd-85c7-5bc8f09c28d9)


![git_cpanel_auto_08b](https://github.com/gogetssl/whmcs-addon/assets/36668842/303cff59-8bb6-43fc-b3d7-dc3e9731b4c0)

* In this tab, you can select the appropriate domain from cPanel; if you do not have any cPanel service, this step will be skipped

![git_cpanel_auto_09](https://github.com/gogetssl/whmcs-addon/assets/36668842/d64bc44a-7e86-4803-a7f5-e09d8d06043f)

* After selecting the domain, complete the data and click "Continue"

![git_cpanel_auto_10a](https://github.com/gogetssl/whmcs-addon/assets/36668842/172a0e8b-9e7f-4108-a31d-d8ff04a6c630)

* If you choose the Custom domain option, you will be able to generate a CSR with any domain, but you must remember that in such a situation, automatic validation and certificate installation will not work correctly

* Now select your verification method and click "Continue"

![git_cpanel_auto_11](https://github.com/gogetssl/whmcs-addon/assets/36668842/83c4805a-4f95-47e9-af2e-0768c244222d)

* Remember that for automatic certificate validation to work properly, you must select the HTTP, HTTPS, or DNS verification method; if you choose the EMAIL method, you will have to validate the certificate manually

* Once the configuration is complete, you should receive a success message

![git_cpanel_auto_12](https://github.com/gogetssl/whmcs-addon/assets/36668842/e694b73a-6b4d-45a2-b105-3fe74dd83c55)

* Sometimes, after completing the configuration, it may happen that the certificate will not be validated immediately; in such a situation, we recommend waiting a few minutes and clicking the Revalidate button; then everything should be fine

![git_cpanel_auto_13](https://github.com/gogetssl/whmcs-addon/assets/36668842/7f91b764-c168-4af2-83d6-6a0cb2b205e9)

* Now all you have to do is wait for the certificate installation cron to install the certificate in cPanel

* If you don't want to wait, you can use the Install Certificate button; this button is only available when the certificate status is Active

![git_cpanel_auto_14](https://github.com/gogetssl/whmcs-addon/assets/36668842/671aaea0-ee2f-4aa3-bf67-d7d87e5aa502)

* You can check all operations on the certificate in the admin panel in WHMCS in the Orders and Logs tabs, which we described earlier
* In the Orders tab, you can also see the "Set as installed" and "Set as verified" buttons - these buttons are only used to change the status in WHMCS; if you press the "Set as installed" button, it does not mean that the certificate will actually be installed in cPanel. This button was added just in case you install certificates outside of cPanel
* Also, please remember that Cron will try to install certificates only for orders with the PENDING INSTALLATION status. If a certificate has already been validated and does not have the PENDING INSTALLATION status, click the Set as verified button
