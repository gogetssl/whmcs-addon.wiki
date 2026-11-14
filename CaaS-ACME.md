## Never Worry About Expiring SSLs Again - Automate with ACME

Managing SSL certificates shouldn’t be a hassle. With [Sectigo ACME](https://www.gogetssl.com/sectigo/acme-caas/) (Automatic Certificate Management Environment) automation, you can eliminate manual installations, reduce human error, and ensure your certificates never expire.

It is now available in our WHMCS module starting with version 3.0.0.

ACME Client installation manuals: [GoGetSSL Knowledge-Base](https://www.gogetssl.com/wiki/acme-kb/)

## Module Setup

### STEP 1 - Renewal settings
On the module's dashboard, scroll down to Renewal Settings (Subscription billing). Here you will have two settings:
* Create automatic renewal invoice
* Send expiration notifications

<img width="614" height="680" alt="whmcs-settings-caas-01" src="https://github.com/user-attachments/assets/52e02df1-cba1-4869-bc22-fc5725d4865e" />

The subscription for the ACME CaaS product will never end when you enable automatic renewal invoice creation. The client can stop auto-renewal on the order page. 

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
     - Maximum Allowed. Set 255. 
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
4. That's it. All done. In just 5-30 seconds, all ACME EAB credentials will be available.

### Order Details
Once the order is completed, the client will receive the details for the next order.

<img width="811" height="917" alt="acme-details" src="https://github.com/user-attachments/assets/d4dd80bd-67d5-4918-9399-71c6d09c2900" />

* Order status 
* Product name
* ACME account ID 
* EAB MAC ID  
     - Required to set up ACME Client
* EAB MAC key 
     - Required to set up ACME Client
* Server URL 
     - Required to set up ACME Client
* Subscription expire date 
     - The date when the subscription will be extended for another 1-year IF Auto-renewal not canceled 
* Auto-renewal  
     - IF enabled, the plugin will generate a renewal invoice and extend the subscription for another year
* Domains
     - Domain name
     - Type (Single/Wildcard)
     - Status (Active/Removed)
     - Date Added 
     - Remove button
* Total SANs
     - Single Domains: 2/5
          - The first number is used for domains
          - The second number is the total purchased domains (available slots)
     - Wildcard Domains: 2/4
          - The first number is used for Wildcard domains
          - The second number is the total purchased domains (available slots)
     - Both Types: 4/9
          - The first number is the total domains used (Single + Wildcard)
          - The second number is the total purchased domains (available slots)
* Action buttons
     - Add Domain
          - Add new domains if there are FREE SLOTS available
     - Buy more domains
          - Purchase more domains (slots) for the subscription, using the WHMCS Upgrade/Downgrade functionality
     - Stop auto-renewal
          - IF Disabled, the subscription will be active till expiration, and no renewal will be available
     - Cancel subscription
          - Cancellation of subscription. The funds will be returned if canceled within 30 days from the order date

## Renewal 
The logic of a subscription product is a never-ending product; the client sets up their ACME client once and no reissues, no new setups, just a payment, similar to domain names. 

You have to enable "Create automatic renewal invoice" in Subscription Orders (Plugin settings). 
There is another setting, "Days before expiry", which triggers WHMCS to generate a renewal invoice (0, 3, 7, 10, 14, 21, 31). It is basically when the renewal invoice will be generated. We suggest 14-21 days.

**Important (!)**
* IF the renewal invoice is not paid, the subscription will be terminated on the last day, with no option to reactivate. 
* Even if Admin sets auto-renewal in the WHMCS Plugin, the client may stop Auto-Renewal from the order page. 

## Email templates

For the subscription product the addon creates 3 email templates (see [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates)):
* **SSLCenter - ACME Subscription Configuration**: sent after the order, with the configuration link
* **SSLCenter - ACME Subscription Expiration**: sent before the subscription expires
* **SSLCenter - ACME Subscription Renewal**: confirmation after the renewal invoice is paid (subject "ACME Subscription Renewed")

## API credentials

CaaS/ACME uses GoGetSSL API v2 with the same login and password as the rest of the addon (see [API Configuration](https://github.com/gogetssl/whmcs-addon/wiki/API-Configuration)). No separate API v2 credentials are needed.
