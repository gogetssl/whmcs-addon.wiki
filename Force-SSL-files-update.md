## Force SSL files update

on 30th May 2020, the Sectigo's AddTrust External CA Root expired, which caused many issues. In order to fix issues, it may require to re-install chain files. WHMCS stores all files within own SQL database and we are publishing SQL request to put all ACTIVE certificates to Processing. 

WHMCS would re-upload all the latest files, once customers would visit their order via the Client area, the same time Automated CRON would do all updates on its own.

<pre>UPDATE tblsslorders SET configdata = REPLACE(configdata,
'\"ssl_status\":\"active\"', '\"ssl_status\":\"processing\"')
WHERE configdata LIKE '%ssl_status\":\"active\"%';</pre>

Rear more about the [issue](https://www.gogetssl.com/news/23.html).