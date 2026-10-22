## Order placement process

> Since 3.1.0 clients configure certificates on the module's **SSL Configuration** page (*Configure Now*): install type (Automatic cPanel Installation or manual), domain, CSR (generated automatically or own CSR), validation method, contacts and SANs. See [Automatic cPanel Installation](https://github.com/gogetssl/whmcs-addon/wiki/Automatic-cPanel-Installation#client-flow-new-orders). After configuration, the certificate is managed on the [Certificate Page](https://github.com/gogetssl/whmcs-addon/wiki/Certificate-Page). The steps below show the classic WHMCS configuration.

You must set up all products with the option: "Automatically setup the product as soon as the first payment is received" to make SSL addon automation works properly

### Steps

1. Select and purchase the service with the certificate.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new.png "Order")

2. After settling the payment, click on the configuration link that you will receive in your email box, or proceed directly to the product and click on ‘Configure Now’.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new2.png "Order")

3. Fill in the data for the ordered certificate.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new3.png "Order")

4. Paste your CSR or use WHMCS Online CSR Generator. To do that, click on ‘Generate CSR’, then fill in the form and click on ‘Submit’.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new4.png "Order")

5. To proceed, press ‘Click to Continue’.
6. Now, choose the verification method.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new5.png "Order")

7. If the ordering process has been successful, you should receive the ‘Configuration Complete’ notification upon doing so. Now click on ‘Back to Service Details’
8. Complete the validation process for your SSL certificate. 
8. Once SSL is issued, you will see details of your issued certificate.

![alt text](https://www.gogetssl.com/media/images/whmcs-ssl-new6.png "Order")


