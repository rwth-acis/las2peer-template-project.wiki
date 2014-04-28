A service is represented in LAS2Peer as a special type of an agent.  A service sends and receives messages as any other participating agent in the LAS2Peer network.  Similar to the other agents in the network (for ex. [User Agents](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/Adding-User-Agents)), each service is identified by a unique number (called ID).  Each agent also owns a key pair of asymmetric encryption consisting of a public and private key for the chosen encryption algorithm.

This tutorial serves as a basic guide for service developers that need to create services on a LAS2Peer network.
The following class represents a very simple service.
 ```java
 package i5.las2peer.services.myService;
 import i5.las2peer.api.Service;
 public class MyService extends Service {
    public String theOnlyMethod() {
      return "The Service is working";
    }
 }
 ```
 This tutorial serves as a tutorial for **deploying** services on the LAS2Peer Network and hence the complexity of a service is kept pretty easy here.

#### Starting a Service by generating a new Service Agent

One way to start a service agent is to call the method `start(String serviceClass)` on a running node. This method takes a class name to start as a service and generates a new agent with a random pass phrase. 
Calling the example service on a running LAS2Peer node using the method `start(String serviceClass)` looks like this :

    1 : Node -1 > start('i5.las2peer.services.myService.MyService')

#### Starting a Service using a service XML Description File

Starting a service using an XML description file is another way to start a service.  One big difference of starting a service using its XML description file, is that you only compute the encryption keys once before the service starts for the first time.  Here, a pass phrase must also be set for the service.

In order to store a service agents' information in the XML file you need to run the following command on the command line.


    java -cp "pathtoLas2PeerLib\*" i5.las2peer.tools.ServiceAgentGenerator <Service Class> <Passphrase>

For example a command could look like that:

    java -cp "C:\Documents\LAS2peer-Sample-Service\lib\*" i5.las2peer.tools.ServiceAgentGenerator i5.las2peer.services.myService.MyService ServicePassphrase

Refer to [Storing Agents in XML Description Files](https://github.com/mohamedalsherif/LAS2peer-WebSample-Service/wiki/Storing-Agents-in-XML-Description-Files) to understand how the agents should be stored in a project.




If the method [uploadStartupDirectory](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands) or [uploadStartupDirectory(String directory)](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands) were already called and the XML description file was uploaded to the global storage of the LAS2Peer network, a call to the method `startService (String serviceClass, String agentPass)` on a running LAS2Peer node starts the service.  For example a call to this method could look like this 

    1 : Node -1 > startService('i5.las2peer.services.myService.MyService','ServicePassphrase')

If the XML description file is not yet uploaded to the global storage of the LAS2Peer network, a call to the method `startServiceXml (String file, String passphrase)` has to take place on a running LAS2Peer node.
For example a call to this method could look like this 

    1 : Node -1 > startServiceXml('C:\Documents\agent-myService.xml','ServicePassphrase')

#### Starting a Service in another Java Services' Method

We assume here that the service agent is already uploaded to the global storage of the LAS2Peer network.
To get the ServiceAgent (i5.las2peer.security.ServiceAgent) instance of the given service, a reference to the current LAS2Peer Node (i5.las2peer.p2p.Node) is needed. To get the reference of the LAS2Peer Node in a service the method `getActiveNode()` must be called.

    Node node = this.getActiveNode();

The method `getServiceAgent (String serviceClass)` returns the ServiceAgent reference of the given service class.

    ServiceAgent serviceAgent = node.getServiceAgent('i5.las2peer.services.myService.MyService');
    
The following statements unlocks the private key of the service agent and starts the service on this running node.

    serviceAgent.unlockPrivateKey('ServicePassphrase');
    node.registerReceiver(serviceAgent);

If the service agent is not uploaded to the global storage of the LAS2Peer network, the static method `generateNewAgent (String forService, String passPhrase)` could be called to generate a new service agent.

The [TutorialProjectService](https://github.com/rwth-acis/LAS2peer-Tutorial-Project) contains a service method that takes a service name and a passphrase and starts an already known service on the running node.