## API Configuration

The addon connects to GoGetSSL with your API credentials.

1. Log in to your GoGetSSL account and open **Reseller Modules → API settings** ([GoGetSSL API settings](https://my.gogetssl.com/en/user/api/)).

![API settings](https://gogetssl.com/media/images/whmcs-api-gen3.png "API settings")

2. Generate an **API password**. The login is the same as for your GoGetSSL account.
3. In WHMCS, go to **Addons → SSLCENTER WHMCS → Configuration**.
4. Enter the **Login** (the email address of your GoGetSSL account, not the API Partner Code) and the API **Password**.
5. Click **Test Connection**. With correct data you see *Connection established*.
6. Click **Save**.

These two fields are all the addon needs. The features that use GoGetSSL API v2 ([CaaS/ACME](https://github.com/gogetssl/whmcs-addon/wiki/CaaS-ACME), [AutoInstall SSL](https://github.com/gogetssl/whmcs-addon/wiki/AutoInstall-SSL), S/MIME, code signing and X9 PKI certificates) use the same login and password: there are no separate API v2 credentials to enter.

![API settings](https://gogetssl.com/media/images/whmcs-api-gen4.png "API settings")

Saving the configuration resets the stored API session, so new credentials are used immediately.

If you see *"Check your username and password"* on certificate pages, the API password has expired or changed. Generate a new one and save it here.
