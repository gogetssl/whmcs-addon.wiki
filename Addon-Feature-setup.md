### Review next points to finalize the Installation/Setup process.

### Cron job
Please check the [Cron Jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs) section for more details

### Logs Settings
Option to Force STOP logging any module activity

### Renewal Settings
Please check the [Renewal](https://github.com/gogetssl/whmcs-addon/wiki/Renewal-Process) section for more details

### Allow To Use CSR Generator
![alt text](https://www.gogetssl.com/media/images/whmcs-csr.png "CSR settings")

Check the ‘Allow To Use CSR Generator’ box to enable clients to generate a CSR code with the built-in CSR generator. In that case, The Private key will be stored on WHMCS with the option to download it via the client area. You can also set the default country. The "Use Profile Data for CSR" option will use most data for the CSR from the customer's profile. 

### Send Certificate Email Template
Using that section you can select the e-mail template from the list to send issued SSL certificate to the customer.

### Client Area Orders Summary
* Option to show/hide SSL order summary in the client area
* List of pages with visible sidebar. Enter a list of pages separated by a comma, if you leave the field sidbear empty it will be visible on each page. (for example clientareaproducts,clientareaproductdetails,clientareainvoices)

![alt text](https://gogetssl-cdn.s3.eu-central-1.amazonaws.com/github/whmcs_summary.png "SSL addon summary")

### Validation Settings
Option to disable E-mail Domain validation method keeping only HTTP/HTTPS and DNS CNAME

### Technical Contact
Check the ‘Use Administrative Contact Details’ box to use the administrator as a technical contact. You can also enter your fixed technical contacts to be added to all orders. We do not suggest that option.