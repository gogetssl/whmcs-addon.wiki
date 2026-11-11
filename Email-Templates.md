## Email templates

The addon creates its email templates when it is activated or upgraded. You can edit them in WHMCS → System Settings → Email Templates (*Product/Service Messages*).

### Customisations are kept on upgrade
Since **3.2.0**, upgrades only create templates that are **missing**. Existing templates, including your changes, are never overwritten. To get the latest default wording for a template, delete it and deactivate/activate the addon: the template is then created again.

### Standard SSL
| Template | When it is sent |
|---|---|
| SSLCenter - Configuration Required | After the order is created; asks the client to configure the certificate. |
| SSLCenter - Send Certificate | When the certificate is issued (certificateSender cron) or with *Send Certificate* / *Resend Certificate*. The template used can be changed in the addon settings. Besides the WHMCS service merge fields it gets `{$domain}` (the certificate's domain; filled by every sender since 3.5.1), `{$ssl_certyficate}` (CA bundle) and `{$crt_code}` (certificate). |
| SSLCenter - Service Expiration | Expiration notifications (notifier cron). |
| SSLCenter - Renewal | When a renewal invoice created by the addon is paid. |
| SSLCenter - Reissue | Reminder to reissue a multi-year subscription certificate, once per certificate within its last 30 days. See [Customer notifications](https://github.com/gogetssl/whmcs-addon/wiki/Customers-notifications#reissue-reminder). |

### Automatic cPanel Installation
| Template | When it is sent |
|---|---|
| SSLCenter - Certificate Installed | The certificate was installed on the client's cPanel account. |
| SSLCenter - Validation Warning | Automatic validation has not succeeded after the validation file was uploaded. |
| SSLCenter - DNS Validation Switched to Email | DNS validation did not complete and the order was switched to email validation. |
| SSLCenter - Auto Reissue Failed | The automatic reissue before expiry failed. |
| SSLCenter - Renewal Invoice | A renewal invoice was created. |
| SSLCenter - Renewal Started | The renewal was started. |
| SSLCenter - Renewal Complete | The renewal was completed. |
| SSLCenter - Certificate Autorenewed | The certificate was renewed automatically. |
| SSLCenter - Certificate Expired | The certificate expired (active orders check cron). |
| SSLCenter - Certificate Revoked | The certificate was revoked. |

### CaaS/ACME
| Template | When it is sent |
|---|---|
| SSLCenter - ACME Subscription Configuration | After the order; contains the configuration link. |
| SSLCenter - ACME Subscription Expiration | Before the subscription expires. |
| SSLCenter - ACME Subscription Renewal | Confirmation after the renewal invoice is paid (subject "ACME Subscription Renewed"). |

### Translating templates
Use WHMCS's built-in per-language email templates (*Email Templates → template → language*).
