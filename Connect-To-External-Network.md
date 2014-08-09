In this tutorial, you will learn how to setup your LAS2peer node to connect to an external LAS2peer network (that is,
connecting to a node that might reside behind some firewall in another network than the one your node belongs to).  

1. Configure your router to open to ports for your node:
You need to open a UDP and TCP port at your router, since a LAS2peer node uses both at the same time. Please refer to the manual of your router
manufacturer for more information on how this works for your router, but the result should look something like this:

![Exemplary Router Configuration](assets/img/open_ports.png "Exemplary Router Configuration")  
 This example shows the configuration for a node you want to start at port 9011.