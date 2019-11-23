The renewal process has multiple options and settings, here is the description of each function and process.

## SSL Addon settings
### Visible "Renew" button in ClientArea
The Renew button will be visible for both "One-time" and "Recurring" orders in the Client area within 90-days of SSL expiration date, NOT earlier. 

![alt text](https://gogetssl-cdn.s3.eu-central-1.amazonaws.com/github/whmcs_renew_button.png "Renew Button")

### Automatic processing of renewal orders
The order will be sent to the renewal process with EXACTLY the same data as the original order. No extra configuration is required by the end-customer. The customer would have to configure order again if option disabled. 

### Renew - New Order
The SSL addon would create a new renewal order if the option is selected. IF the order not selected the Addon would use the same order to renew the SSL, in that case, all control under expiring SSL will be lost and data will be overwritten by the new order. 

### Auto Setup
All products within WHMCS should use two options ONLY. All other options are not suggested and may cause SSL addon working improperly
* Automatically setup the product as soon as the first payment is received;
* OR Automatically setup the product as soon as an order is placed.

### Renewal workflow
* Once the button "Clicked" by the customer the WHMCS would generate New invoice to pay with the "Payment Pending" status.
* Once invoice paid  



