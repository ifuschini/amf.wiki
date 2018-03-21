If you want to test AMF quickly just add this few rows on httpd.conf file on your Apache Web Server:

**[[Lite Detection|AMFLiteDetectionFilter]]**
<pre style="display: inline-block;">
PerlSetEnv AMFMobileHome /home/AMF
PerlTransHandler +Apache2::AMFLiteDetectionFilter
</pre>

**[[DetectRight as Device Repository|AMFDetectRightFilter]]**
<pre style="display: inline-block;">
PerlSetEnv AMFMobileHome /home/AMF
PerlSetEnv CacheDirectoryStore /tmp
PerlTransHandler +Apache2::AMFDetectRightFilter
</pre>

**[[AMFWURFLFilter|WURFL as Device Repository]]**
<pre style="display: inline-block;">
PerlSetEnv AMFMobileHome /home/AMF
PerlSetEnv WURFLNetDownload true
PerlSetEnv DownloadWurflURL http://downloads.sourceforge.net/wurfl/wurfl-latest.zip
PerlSetEnv CacheDirectoryStore /tmp
PerlTransHandler +Apache2::AMFWURFLFilter
</pre>

**Setup on Line**

use the on line configuration tool:

http://www.apachemobilefilter.org/setuponline/
