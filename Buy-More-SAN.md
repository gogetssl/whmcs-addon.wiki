### Feature to "Buy More SAN items" for Multi-Domain/SAN SSL certificates
Follow the instructions to allow your customers to purchase additional SAN items. 

1. Go to Addons -> SSL CENTER WHMCS -> Product configuration
2. Find Multi-domain/SAN product

![alt text](https://www.gogetssl.com/media/images/whmcs-product-setup.png "Buy more SAN")

3. Enable: "Enable SANs"
4. Click Configurable Options SAN -> "Generate" button (the page will reload)
5. Click Configurable Options SAN -> "Edit prices"
5. Set pricing

![alt text](https://www.gogetssl.com/media/images/whmcs-san-prices.png "Buy more SAN")

6. Click "Save changes"
7. Find "Included Single SANs" field and enable a number of SAN items included in the product by default.
8. Go to the end of the page and click "Save"

Now, your clients can purchase SAN SSL certificates with additional SAN items.

![alt text](https://www.gogetssl.com/media/images/whmcs-configure.png "Buy more SAN")

## Upgrade existing order
Your customers may purchase more SAN items using the Upgrade option, please note, it is possible to purchase more SAN items when SSL is issued and active ONLY. 

![alt text](https://www.gogetssl.com/media/images/whmcs-product-upgrade.png "Buy more SAN")

1. Click "Upgrade/Downgrade Options"
2. Select the number of SAN items to purchase

![alt text](https://www.gogetssl.com/media/images/whmcs-upgrade-san.png "Buy more SAN")

3. Click "Continue"
4. A new invoice will be generated. After the payment, the service will be modified accordingly. To add additional SAN domains, you should run the "Reissue" action of the certificate.