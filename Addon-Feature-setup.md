Review next points to finalize the Installation/Setup process.

1. Check the ‘Allow To Use CSR Generator’ box to enable clients to generate a CSR code with the built-in CSR generator.

2. Move on to the ‘Technical Contact’ section or check the ‘Use Administrative Contact Details’ box instead to use the administrator as a technical contact and click on ‘Save’. In that case, your fixed technical contacts will be added to all orders. We do not suggest that option.

3. The last step is setting up a CRON job in order to synchronize the ‘Next Due Date’ of the WHMCS services with the expiration date of the ordered SLL certificates. To do that, follow the path: ‘WHMCS’ → ‘Addons’ → ‘GGSSL WHMCS’ →
‘Configuration’.

4. Automatic processing of renewal orders - if option enabled the WHMCS system would create new order and invoice, once invoice paid the system would send original order to renewal with exactly same data. If disabled the system creates new order and invoice, once paid WHMCS would sent configuration email to customer to submit CSR and order details.