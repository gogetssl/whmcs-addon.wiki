In order to display custom product details icon on the Client Area product details
page:

1. Open the file:
your_whmcs/templates/your_template/clientareaproductdetails.tpl
2. Find the following line:<br>
<i class="fa fa-{if $type eq "hostingaccount" || $type =="reselleraccount"}hddo{elseif $type eq "server"}database{else}archive{/if} fa-stack-1x fainverse"></i>
3. Replace it with this code:
{if $customProductDetailsIcon }
<i class="fab fa-customexpeditedssl fa-stack-1x fa-inverse"></i>
{else}
<i class="fa fa-{if $type eq "hostingaccount" || $type
=="reselleraccount"}hdd-o{elseif $type eq
"server"}database{else}archive{/if} fa-stack-1x fa-inverse"></i>
{/if}
And add the code on the top of the file:
{if $customSSLCenterAssetsURL}
 <link rel="stylesheet" href="{$customSSLCenterAssetsURL}/css/all2.min.css">
{/if}
File should look like below: