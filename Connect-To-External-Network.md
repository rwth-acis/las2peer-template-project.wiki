In this tutorial, you will learn how to setup your LAS2peer node to connect to an external LAS2peer network (that is,
connecting to a node that might reside behind some firewall in another network than the one your node belongs to).  

####1. Configure your router to open the ports for your node:
You need to open a UDP and TCP port at your router, since a LAS2peer node uses both at the same time. Please refer to the manual of your router
manufacturer for more information on how this works for your router, but the result should look something like this:

![Exemplary Router Configuration](assets/img/open_ports.png "Exemplary Router Configuration")  
 This example shows the configuration for a node you want to start at port 9011. You can also just enable UPnP at your router, but please be
 aware of the (general) security threads this can cause.
 
####2. Add the needed libraries to your project's "lib" folder:
 You need the following three libraries, which you can just download from some open source repository and then put them into the "lib" folder.
 Do not replace any existing libraries and please download the exact version as stated below, since the underlying FreePastry library that
 realizes LAS2peer's network functionality does not work with newer versions.  
 
```
commons-jxpath-1.1.jar http://www.java2s.com/Code/JarDownload/commons-jxpath/commons-jxpath-1.1.jar.zip
commons-logging-1.2.jar http://mirror.synyx.de/apache//commons/logging/binaries/commons-logging-1.2-bin.zip
sbbi-upnplib-1.0.4.jar http://www.java2s.com/Code/JarDownload/sbbi/sbbi-upnplib-1.0.4.jar.zip
```  