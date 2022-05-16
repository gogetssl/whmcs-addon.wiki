## Starting at the 2.7.0 version we offer FLEX SSL support.
Here is a manual on how to create such products.

### Important!
1. DigiCert, Thawte, and GeoTrust FLEX products allow the selection of one (1) and the same method for all SAN items. That is the CA limitations, however, they plan to update the logic within Q3 2022.
2. It is possible to use EMAIL and DNS/CNAME validation methods for Wildcard domains (*.domain.tld) according to the latest CA/B Forum rules.

## Step one
1. Create a new product using the SSL addon "Products Creator".Make sure, the product supports the FLEX feature (Check supported products at the end of the page)

![flex-step-1](https://user-images.githubusercontent.com/36668842/168560628-fa327c49-80b8-4d44-8e60-00f90f2c4ab3.jpg)

## Step two
1. Go to "Products Configuration"
2. Click "Generate" Configurable Options Wildcard SAN

![flex-step-2](https://user-images.githubusercontent.com/36668842/168560652-71a419e4-82aa-4e73-b22b-4552e91c4580.jpg)

## Step three
1. Click "Edit Prices" for Configurable Options SAN and enter pricing per each additional SAN item.
2. Click "Edit Prices" for Configurable Options Wildcard SAN and enter pricing per each additional SAN item.
3. Enter the amount of Included Single SANs items in the default product price
4. Enter the amount of Included Wildcard SANs items in the default product price
5. Select "Automatically setup the product as soon as the first payment is received" option for "Auto Setup" 
6. We suggest using "Recurring" option for "Payment Type" 
7. Click "Enable" for Status to make the product available

![flex-step-3](https://user-images.githubusercontent.com/36668842/168560665-116879a4-dbf4-498a-be9c-208524bdf34b.jpg)

## Supported products on 16.05.2022
<html>
<table>
  <tr>
    <th>CA</th>
    <th>Product name</th>
    <th>Product ID</th>
    
  </tr>
  <tr>
    <td>GoGetSSL®</td>
    <td>Multi-Domain SSL</td>
    <td>68</td>
  </tr>
 <tr>
    <td>GoGetSSL®</td>
    <td>Multi-Domain Wildcard SSL</td>
    <td>139</td>
  </tr>
<tr>
    <td>GoGetSSL®</td>
    <td>Secure Domain SSL</td>
    <td>185</td>
  </tr>
<tr>
    <td>DigiCert</td>
    <td>Basic OV</td>
    <td>173</td>
  </tr>
<tr>
    <td>DigiCert</td>
    <td>Multi-Domain SSL</td>
    <td>180</td>
  </tr>

<tr>
    <td>DigiCert</td>
    <td>Secure Site</td>
    <td>41</td>
  </tr>
<tr>
    <td>DigiCert</td>
    <td>Secure Site PRO</td>
    <td>42</td>
  </tr>
<tr>
    <td>DigiCert</td>
    <td>Secure Site Wildcard</td>
    <td>84</td>
  </tr>
<tr>
    <td>GeoTrust</td>
    <td>QuickSSL Premium</td>
    <td>26</td>
  </tr>
<tr>
    <td>GeoTrust</td>
    <td>QuickSSL Premium SAN</td>
    <td>12</td>
  </tr>
<tr>
    <td>GeoTrust</td>
    <td>TrueBusinessID</td>
    <td>27</td>
  </tr>
<tr>
    <td>GeoTrust</td>
    <td>TrueBusinessID SAN</td>
    <td>30</td>
  </tr>
<tr>
    <td>GeoTrust</td>
    <td>TrueBusinessID SAN Wildcard</td>
    <td>25</td>
  </tr>
<tr>
    <td>Thawte</td>
    <td>SSL 123</td>
    <td>36</td>
  </tr>
<tr>
    <td>Thawte</td>
    <td>SSL Web Server Multi-Domain Wildcard</td>
    <td>24</td>
  </tr>
<tr>
    <td>Thawte</td>
    <td>Web Server SSL</td>
    <td>35</td>
  </tr>
<tr>
    <td>Sectigo</td>
    <td>UCC OV Wildcard SSL</td>
    <td>128</td>
  </tr>
<tr>
    <td>Sectigo</td>
    <td>UCC DV Wildcard SSL</td>
    <td>120</td>
  </tr>
<tr>
    <td>Sectigo</td>
    <td>PositiveSSL Multi-Domain Wildcard</td>
    <td>99</td>
  </tr>

<tr>
    <td>Sectigo</td>
    <td>PositiveSSL Multi-Domain Wildcard (3 SAN)</td>
    <td>63</td>
  </tr>
<tr>
    <td>Sectigo</td>
    <td>Multi-Domain Wildcard SSL</td>
    <td>100</td>
  </tr>

</table>
