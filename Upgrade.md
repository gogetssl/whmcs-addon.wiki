## Upgrading the addon

1. **Back up** your WHMCS files and database.
2. Download the [latest release](https://github.com/gogetssl/whmcs-addon/releases) and extract it.
3. Upload and overwrite the `modules` folder (and `feeds` if present) in your WHMCS root directory.
4. Open WHMCS → System Settings → Addon Modules. WHMCS runs the addon's upgrade automatically: database tables and missing email templates are created.
5. Read the entries for the versions you skipped in `release_notes.txt` (in the package). Lines marked **[!]** need an action, for example a new cron job.
6. Check that all [CRON jobs](https://github.com/gogetssl/whmcs-addon/wiki/CRON-Jobs) shown on the addon's Configuration page are set up.

### What is kept
* Addon settings, products, orders and logs.
* **Email templates:** since 3.2.0, existing templates are never overwritten. See [Email Templates](https://github.com/gogetssl/whmcs-addon/wiki/Email-Templates).
* **Translations and text changes** in `langs/overrides/` (both module folders): these files are not part of the package. See [Translation](https://github.com/gogetssl/whmcs-addon/wiki/Translation).
* Deactivating the addon no longer deletes its tables and templates (since 3.1.7).

### Upgrading from 1.x (GGSSLWHMCS)
Version 2.0.0 renamed the module from GGSSLWHMCS to SSLCENTERWHMCS. Install the current version next to the old module, activate it, then use **Data & Configuration Migration → Migrate** on the addon's Configuration page. It copies the settings and moves products and services to the new module. Recreate the cron jobs with the new paths afterwards.
