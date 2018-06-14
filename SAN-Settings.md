### SAN/Multi-Domain SSL Certificates

Using our WHMCS SSL addon you can sell Multi-Domain (SAN) SSL certificates. On that page, you will find manuals of setting up SAN items and table with default number of SAN items.

### SAN items per SSL
<html>
<table>
  <tr>
    <th>CA</th>
    <th>Product name</th>
    <th>Default number of domains&nbsp;<br>(domain from CSR is counted here)</th>
    <th>Maximum number of domains</th>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>Multi-Domain EV SSL</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>Multi-Domain SSL</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>Multi-Domain Wildcard SSL</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>PositiveSSL EV Multi-Domain</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>PositiveSSL Multi-Domain</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>PositiveSSL Multi-Domain Wildcard</td>
    <td>4*</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>UCC DV</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>UCC OV</td>
    <td>3</td>
    <td>250</td>
  </tr>
   <tr>
    <td>Comodo</td>
    <td>UCC OV Wildcard</td>
    <td>3</td>
    <td>250</td>
  </tr>
  <tr>
    <td>Comodo</td>
    <td>EnterpriseSSL Pro EV MDC</td>
    <td>3</td>
    <td>250</td>
  </tr>
   <tr>
    <td>GeoTrust</td>
    <td>QuickSSL Premium SAN</td>
    <td>5**</td>
    <td>5</td>
  </tr>
   <tr>
    <td>GeoTrust</td>
    <td>GeoTrust TrueBusinessID SAN</td>
    <td>5</td>
    <td>99</td>
  </tr>
  <tr>
    <td>GeoTrust</td>
    <td>GeoTrust TrueBusinessID EV SAN</td>
    <td>5</td>
    <td>99</td>
  </tr>
  <tr>
    <td>Symantec</td>
    <td>Symantec Secure Site</td>
    <td>1</td>
    <td>99</td>
  </tr>
  <tr>
    <td>Symantec</td>
    <td>Symantec Secure Site EV</td>
    <td>1</td>
    <td>99</td>
  </tr>
  <tr>
    <td>Symantec</td>
    <td>Symantec Secure Site Pro</td>
    <td>1</td>
    <td>99</td>
  </tr>
  <tr>
    <td>Symantec</td>
    <td>Symantec Secure Site Pro EV</td>
    <td>1</td>
    <td>99</td>
  </tr>
   <tr>
    <td>Thawte</td>
    <td>Web Server EV</td>
    <td>1</td>
    <td>99</td>
  </tr>
  <tr>
    <td>Thawte</td>
    <td>Web Server SSL</td>
    <td>1</td>
    <td>99</td>
  </tr>
  <tr>
    <td>GGSSL</td>
    <td>GGSSL Multi-Domain SSL</td>
    <td>3</td>
    <td>250</td>
  </tr>
</table>
<strong>*</strong> <i>Included: 3 Wildcard SAN + 1 Single domain from the CSR</i><br>
<strong>**</strong> <i>SAN items can be used as sub-domains of base-domain ONLY</i>
</html>

### Feature to "Buy More SAN items" for Multi-Domain SSL certificates
Follow the instructions, in order to allow your customers to purchase additional SAN items 

1. Go to Setup -> Products/Services
2. Edit the appropriate product
3. Go to the Upgrades tab and check the Configurable Options box (Tick this box to allow Upgrading/Downgrading of configurable options).

![alt text](https://my.gogetssl.com/assets/img/whmcs_buysan_01.png "Buy more SAN")

4. From now the "Upgrade/Downgrade Options" should be available on the product details page in the client area of the side panel.
<html><br></html>

![alt text](https://my.gogetssl.com/assets/img/whmcs_buysan_02.png "Buy more SAN")

5.An appropriate invoice will be generated once upgrade submitted. After payment, the service will be modified accordingly. In order to add additional SAN domains, you should run the "Reissue" action of the certificate. Please note, it is possible to modify SAN items only when SSL is Issued/Active.<html><br></html>
![alt text](https://my.gogetssl.com/assets/img/whmcs_buysan_03.png "Buy more SAN")