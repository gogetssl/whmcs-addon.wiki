## Product Creation
1. It is mandatory to add products with the ‘SSL CENTER WHMCS’ addon rather than in the traditional way via "Products/Services"
2. Go to ‘Addons’ → ‘SSL CENTER WHMCS’.
3. Proceed to the ‘Products Creator’ tab.

![alt text](https://www.gogetssl.com/media/images/whmcs-product.png "Product Configuration")

4. In this tab, you will find two sections: ‘Single Product Creator’ and ‘Multiple Product Creator’. The former will allow you to add a single product to a selected product group. The latter will generate products for all certificates
available in GoGetSSL in the chosen group.

![alt text](https://www.gogetssl.com/media/images/whmcs-product3a.png "Product Configuration")

5. After you have added the products, open the ‘Products Configuration’ tab, verify
the configuration, and set the status to ‘Enabled’ to make it visible in your store.

### Re-sync products (starting at 3.0.5)
**Products Creator → Re-sync products** reloads the list of products and brands from the GoGetSSL API. Use it when new products (e.g. AutoInstall SSL plans) are not listed.

### Wildcard SANs (starting at 2.8.6)
Enable **Enable Wildcard SANs** per product to sell wildcard SAN items (FLEX). See [Flex SSL](https://github.com/gogetssl/whmcs-addon/wiki/FLEX-SSL).

### SAVE ALL Products (starting at 2.4.4. version)
It is possible to save all product changes using one "Save all products" button, instead of saving one by one. Please note, if you update more then 30-40 products the request may fail due to WHMCS SQL limits, in that case, update products using 15-20 batches.

![alt text](https://www.gogetssl.com/media/images/whmcs-product3.png "Save All")

### Custom validation messages (starting at 2.4.4. version; since 2.9.3 "Processing SSL message" and "Issued SSL message", see [Guide Messages](https://github.com/gogetssl/whmcs-addon/wiki/Guide-Messages))
You can add individual validation guide messages for each product helping your end-customers to validate orders. It supports HTML tags to style the messages.

![alt text](https://www.gogetssl.com/media/images/whmcs-product4.png "Validation Guide")

