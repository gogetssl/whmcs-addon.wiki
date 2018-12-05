After multiple requests to rename SSL addon from "GoGetSSL WHMCS" to keep service White Labeled we released new 2.0.0 Version of Addon. The new SSL addon name is **"SSL Center"**, in future there will be separate project website https://ssl.center with new SSL certificates and services.

Previous version 1.0.42 is the last and **discontinued**, however, all functionality and compatibility is the same in v2.0.0, but it requires **STRICT** migration steps:

1. Upload latest [1.0.42 version](https://github.com/gogetssl/whmcs-addon/releases/tag/v1.0.42) module to your WHMCS
2. Upload new [2.0.0 version](https://github.com/gogetssl/whmcs-addon/releases/tag/v2.0.0) to your WHMCS
3. Enable new SSLCENTER WHMCS Addon in Setup -> Addon modules
4. Click Configure Button for SSLCENTER and enable Access Control rules
5. Disable OLD GGSSL WHMCS Addon
6. Go to Addons -> SSLCENTER WHMCS and enter Login/API password, click TEST and Save.
7. Scroll to Data & Configuration Migration and click MIGRATE button
8. Remove old GGSSL WHMCS module from the environment (Delete).
9. Migartion done!

**We strongly recommend that you create a database backup before migrating data.**