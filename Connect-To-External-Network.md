In this tutorial, you will learn how to setup your LAS2peer node to connect to an external LAS2peer network (that is, connecting to a node that might reside behind some firewall in another network than the one your node belongs to).  

####1. Configure your router to open the ports for your node:
You need to open a UDP and TCP port at your router, since a LAS2peer node uses both at the same time. Please refer to the manual of your router manufacturer for more information on how this works for your router, but the result should look something like this:

![Exemplary Router Configuration](assets/img/open_ports.png "Exemplary Router Configuration")  
This example shows the configuration for a node you want to start at port 9011. You can also just enable UPnP at your router, but please be aware of the (general) security threads this can cause.  

####2. Add the needed libraries to your project's "lib" folder:
You need the following three libraries, which you can just download from some open source repository and then put them into the "lib" folder.
Do not replace any existing libraries and please download the exact version as stated below, since the underlying FreePastry library that realizes LAS2peer's network functionality does not work with newer versions.  
 
```
commons-jxpath-1.1.jar http://www.java2s.com/Code/JarDownload/commons-jxpath/commons-jxpath-1.1.jar.zip
commons-logging-1.2.jar http://mirror.synyx.de/apache//commons/logging/binaries/commons-logging-1.2-bin.zip
sbbi-upnplib-1.0.4.jar http://www.java2s.com/Code/JarDownload/sbbi/sbbi-upnplib-1.0.4.jar.zip
```  

####3. Add a property file to your project:
Please create a file called "pastry.properties" in your node's main directory. It should contain the following:  

```
nat_network_prefixes = 127.0.0.1;10.;192.168.
nat_search_policy = prefix
probe_for_external_address = true
firewall_test_policy = always
nat_handler_class = rice.pastry.socket.nat.sbbi.SBBINatHandler
```  

This configuration should be sufficient for all commonly configured home networks. LAS2peer will automatically use this file, you don't have to point it to it somehow.  

####4. Start your node and enjoy:
This is it. You now can join an external network. As an reminder, if you want to join an existing network, you have to change the following in your start script.  
```[..] -s 9011 - [..]``` to ```[..] -s 9011 myBootstrapNode:andItsPort [..]```  
Please be aware that if you have disabled UPnP, you will see an error at your node startup called "UPNPResponseException". This does not affect your node in any way, if you have configured your port forwarding correctly in step 1. Please also note that it can take a considerable amount of time until your node is fully started, up to 2 minutes are normal, so don't Ctrl+C it too fast;-).
