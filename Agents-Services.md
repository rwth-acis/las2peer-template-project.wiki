Since all acting entities in LAS2peer are represented as agents, a service is no different.
For a basic understanding, think of a service agent as the recipient of a (service) method invocation,
called by a user agent for example (see also the tutorial on [[Users|Agents-Users]]).  


The following class represents a small service.  
(For information on how your project structure should look like to compile this class, see the project's ReadMe.)

 ```java
 package i5.las2peer.services.myService;
 import i5.las2peer.api.Service;
 public class MyService extends Service {
    public String theOnlyMethod() {
      return "The Service is working";
    }
 }
 ```

#### Starting a service by generating a new service agent

One way to create a service agent is to call the method `startService(String serviceNameVersion)` on a running node.
This method takes a class name of the service to start and generates a new agent with a random pass phrase.
Calling the example service from above on a running LAS2peer node using the method `start(String serviceNameVersion)` looks like this:

    1 : Node -1 > startService('i5.las2peer.services.myService.MyService@1.0')

Note that an exact match with the service jar's version is required.

#### Starting a service using a service XML description file

Using a XML description file is another way to start a service. The difference of starting a service using its XML description file is,
that you only compute the encryption keys once and store them (encrypted) in a XML file.  Here, a pass phrase must also be set for the service.  

Refer to [[Using the Agent Generator Scripts|Using-The-Agent-Generator-Scripts]] to understand how the agents are persisted.

If the methods `uploadStartupDirectory` or `uploadStartupDirectory(String directory)` (see [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]])
were already called and the XML description file was uploaded to the global storage of the LAS2peer network, a call to the method `startService (String serviceNameVersion, String agentPass)`
on a running LAS2peer node starts the service.  For example a call to this method could look like this:

    1 : Node -1 > startService('i5.las2peer.services.myService.MyService@1.0.3-123','ServicePassphrase')

If the XML description file is not yet uploaded to the global storage of the LAS2Peer network, a call to the method
`startServiceXml (String file, String passphrase)` has to take place on a running LAS2peer node. For example a call to this method could look like this:

    1 : Node -1 > startServiceXml('C:\Documents\agent-myService.xml','ServicePassphrase')


#### Starting a service from within a service

Attention: Only for testing! Doing this in production is a bad idea since the core is responsible for deploying services!

We assume here that the service agent is already uploaded to the global storage of the LAS2peer network (for example via the `uploadStartupDirectory` command).
To get the ServiceAgent (i5.las2peer.security.ServiceAgent) instance of a given service, a reference to the current LAS2peer Node (i5.las2peer.p2p.Node) is needed.
To get the reference of the LAS2peer node in a service, the method `getContext().getLocalNode()` must be called.

    Node node = this.getActiveNode();

The method `getServiceAgent (ServiceNameVersion serviceNameVersion)` returns the ServiceAgent reference of the given service class.

    ServiceAgent serviceAgent = node.getServiceAgent(ServiceNameVersion.fromString('i5.las2peer.services.myService.MyService@1.0'));

The following statements unlocks the private key of the service agent and starts the service on this node.

    serviceAgent.unlockPrivateKey('ServicePassphrase');
    node.registerReceiver(serviceAgent);

If the service agent is not uploaded to the global storage of the LAS2peer network, the static method `ServiceAgent#createServiceAgent(ServiceNameVersion service, String passphrase)` could be called to generate a new service agent.
