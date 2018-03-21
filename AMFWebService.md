**Overview**

This module is for third party software the output could be json or xml

**Prerequisite**

**Pre-requisit**

[[AMFDetectRightFilter]], [[AMFDetectRightFilter with memcached|AMFDetectRightFilterMemcached]], [[AMFWURFLFilter]] or [[AMFWURFLFilter with memcached|AMFWURFLFilterMemcached]] must be configured and loaded. And the parmeter RestMode must be true.

**Configuration**

On httpd.conf:

<pre style="display: inline-block;">
<Location /WS/*>
   SetHandler modperl
   PerlResponseHandler Apache2::AMFWebService*
   Allow from all
</Location>
</pre>

**Syntax  to access to the webservice**

To have the wurfl capabilities as xml of some device you need to do this get:

<pre style="display: inline-block;">
GET http://<host>:<port>/WS/?<type=xml>&amf=<user_agent>
</pre>

To have the wurfl capabilities as json of some device you need to do this get:

<pre style="display: inline-block;">
GET http://<host>:<port>/WS/?type=json&amf=<user_agent>
</pre>

To have some capability you can add the capabilityListExample:

<pre style="display: inline-block;">
GET http://<host>:<port>/WS/?type=json&amf=<user_agent>&capabilityList=<capabiliy 1, capability 2, etc>
</pre>

**Cache-Control**

If you use proxy to access to the AMFwebservice, is suggested to use AMFWSCacheControl. With this paramerer all proxy cache in middle don’t send many request to webservice. The syntax is:

<pre style="display: inline-block;">
PerlSetEnv AMFWSCacheControl max-age=2592000
</pre>
