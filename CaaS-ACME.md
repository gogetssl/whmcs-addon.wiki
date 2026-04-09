# Never Worry About Expiring SSLs Again - Automate with ACME

Managing SSL certificates shouldn’t be a hassle. With [Sectigo ACME](https://www.gogetssl.com/sectigo/acme-caas/) (Automatic Certificate Management Environment) automation, you can eliminate manual installations, reduce human error, and ensure your certificates never expire.

It is now available in our WHMCS module starting with version 3.0.0.

## Module Setup

### STEP 1 - Renewal settings
On the module's dashboard, scroll down to Renewal Settings (Subscription billing). Here you will have two settings:
* Create automatical renewal invoice
* Send expiration notifications

<img width="614" height="680" alt="whmcs-settings-caas-01" src="https://github.com/user-attachments/assets/52e02df1-cba1-4869-bc22-fc5725d4865e" />

The subscription for the ACME CaaS product will never end when you enable the Autotical renewal invoice creation. The client can stop auto-renewal on the order page. 

### STEP 2 - Product creation
1. Go to Products Creator in the Module
2. Setup new product
3. Auto Setup. Set "Automatically setup the product as soon as the first payment is received"
4. Enable SANs
5. Pricing. Set it to "Monthly/One-time" and keep the price at 0.00. (!) We will set pricing on the next steps

<img width="952" height="742" alt="2026-04-09_10-53-40" src="https://github.com/user-attachments/assets/ade0d8a0-0b94-4092-a794-e0062b34b355" />

### Step 3 - Product configuration
1. Go to Product configuration in the Module
2. Find your CaaS/ACME product
3. Configurable Options SAN -> Click "Edit prices"
     - Maximum Allowed. Set 255. 
     - One Time/Monthly. Set your own price. On the sample we use 79$
4. Configurable Options Wildcard SAN -> Click "Edit prices"
     - Maximum Allowed. Set 2550. 
     - One Time/Monthly. Set your own price. On the sample we use 79$
     - **Important NOTE(!).** To validate a wildcard domain via the ACME protocol, the client must have DNS control over the server; only a few clients have it set, so be careful selling it. For Single domains, ACME will create a validation file at http://<YOUR_DOMAIN>/.well-known/acme-challenge/<TOKEN> without issue. 
5. Included Single SANs and Included Wildcard SANs. This setting says how many SANs are included in the base product. We suggest keeping 0. Of course, you can set the default number of included SANs and charge higher prices. 
6. Status -> Enable product
7. Click "Save" button

<img width="1068" height="1084" alt="whmcs-settings-caas-02" src="https://github.com/user-attachments/assets/7a161acb-6393-4d66-b8b3-8e05e6837e2f" />

### We are done. The product is set and will work automatically. 

## Product enrollment 

### STEP 1 - Purchase
1. Select the product
2. Set the number of Single SANs and Wildcard SANs

<img width="887" height="510" alt="2026-04-09_11-39-35" src="https://github.com/user-attachments/assets/838c6369-16ac-4e27-917e-896ea9519337" />

3. Checkout
4. Make Payment

### STEP 2- Enrollment
1. Click "Configure Now"

<img width="855" height="690" alt="2026-04-09_11-45-21" src="https://github.com/user-attachments/assets/01acd7e8-c7ee-4d7c-91f7-23efb66b5736" />

2. Add your domains 
3. Click "Submit Configuration"
