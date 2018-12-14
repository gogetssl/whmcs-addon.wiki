## Custom Icon 

In order to display custom product details icon on the Client Area product details
page:

1. Open the file:
your_whmcs/templates/your_template/clientareaproductdetails.tpl
2. Find the following line: <br>**<i class="fa fa-{if $type eq "hostingaccount" || $type =="reselleraccount"}hddo{elseif $type eq "server"}database{else}archive{/if} fa-stack-1x fainverse"></i&gt;**

3. Replace it with this code:<br>
**{if $customProductDetailsIcon }
<i class="fab fa-customexpeditedssl fa-stack-1x fa-inverse"></i>
{else}
<i class="fa fa-{if $type eq "hostingaccount" || $type
=="reselleraccount"}hdd-o{elseif $type eq
"server"}database{else}archive{/if} fa-stack-1x fa-inverse"></i>
{/if}**

4. And add the code on the top of the file:
{if $customSSLCenterAssetsURL}
 <link rel="stylesheet" href="{$customSSLCenterAssetsURL}/css/all2.min.css">
{/if}
<br><br>
5. File should look like below:

![](https://s3.eu-central-1.amazonaws.com/gogetssl-cdn/github/whmcs_additional_01.png)

In the result on the product details page custom icon will be displayed:

![](https://s3.eu-central-1.amazonaws.com/gogetssl-cdn/github/whmcs_additional_02.png)

## Custom Back button

In order to replace 'Back to Client Area' button on the complete certificate
configuration with 'Back to Service Details' button:

![](https://s3.eu-central-1.amazonaws.com/gogetssl-cdn/github/whmcs_additional_03.png)

1. Open the file:

**your_whmcs/templates/your_template/configuressl-stepone.tpl**


2. Find the following lines:
```
<form method="post" action="clientarea.php?action=productdetails">
<input type="hidden" name="id" value="{$serviceid}" />
<p><input type="submit" value="{$LANG.invoicesbacktoclientarea}"
class="btn btn-default" /></p>
</form>
```
3. Replace it with this code:
```
{if $customBackToServiceButton}
<a href="clientarea.php?action=productdetails&id={$serviceid}"
class="btn btn-default" role="button"> {$customBackToServiceButtonLang}
</a>
{else}
<form method="post" action="clientarea.php?action=productdetails">
<input type="hidden" name="id" value="{$serviceid}" />
<p><input type="submit"
value="{$LANG.invoicesbacktoclientarea}" class="btn btn-default" /></p>
</form>
{/if}
```

