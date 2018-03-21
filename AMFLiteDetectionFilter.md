**Overview**

The AMFLiteDetection is suggested to use for solution that not need  exactly the type of device, but only if is a mobile, if is a tablet and if has a touch screen. Is not require a Device Repository


The modules does this three steps:

*load AMF parameters from httpd.conf
*load data additinal parameter from apachemobilefilter.org online service (is free)
*and waiting for a useragent

[[File:AMFLiteDetectionFilter_arch.png‎|center|500px]]

**AMFLiteDetectionFilter**

The first step is to define the AMFMobileHome this is important for AMF because is used to store the information downloaded on line.

In httpd.conf of Apache you define this parameter:
<pre style="display: inline-block;">
PerlSetEnv AMFMobileHome /home/AMF
</pre>

where AMFMobileHome must be writeable.
**On Line Update**
On Startup of Apache the AMFLiteDetectionFilter update from apachemobilefilter.org the parameters, if the update is failed the AMF take the last file downloaded.
For disable this option:
<pre style="display: inline-block;">
PerlSetEnv AMFDownloadParamURL false
</pre>

**Settings for production environment**

To increase performance on DeviceDetection is suggested to use the directive AMFProductionMode (default is false). In this mode the device has been detected only  the first time that access on web server. In this mode the performance will be higher. The syntax is:
<pre style="display: inline-block;">
PerlSetEnv AMFProductionMode true
</pre>

**Virtual Host**
If you have multiple virtual hosts and you need different configuration of AMF for each host remember to set this configuration in httpd.conf:
<pre style="display: inline-block;">
PerlOptions +Parent 
</pre>

Define to use AMFLiteDetectionFilter

<pre style="display: inline-block;">
PerlTransHandler +Apache2::AMFLiteDetectionFilter
</pre>

**AMF capabilities**

AMF_IS_MOBILE (BOOLEAN)

AMF_IS_TABLET (BOOLEAN)

AMF_IS_TOUCH (BOOLEAN)

AMF_DEVICE_MOBILE_OS (STRING)

AMF_DEVICE_MOBILE_OS_VERSION (STRING)
