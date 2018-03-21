**Overview**

This module has the goal to control what the Apache Mobile FIlter has detectet and what not, and which capabilities values send to the application.
We suggest not to use it in the same instance of production site.

[[File:AMFDeviceMonitor.jpg|center]]

**Configuration**

The configuration of this module is very simple:

<pre style="display: inline-block;">
<Location /admin/*>
   PerlSetOutputFilter DEFLATE
   SetHandler modperl
   PerlOutputFilterHandler Apache2::AMFWebService
   Allow from all
</Location>
</pre>
