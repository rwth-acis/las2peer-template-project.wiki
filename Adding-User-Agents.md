In order to invoke service methods on the P2P Network one needs to register user agents to the P2P network.  An agent is identified by a unique number, his ID.  For storing data and sending messages, each agent owns a key pair for asymmetric encryption consisting of a private and a public key for the chosen encryption algorithm.  In order to generate user agents' keys, one needs to call the UserAgentGenerator class of the i5.las2peer.tools package with the required arguments.

There are different ways to register user agents using the UserAgentGenerator class.  One approach would be storing the agents' information in an xml file and loading the xml file after the node starts.  These xml files are loaded using the  [uploadStartupDirectory](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands) command and consequently, those agents that are stored in the startup folder, get registered in the network.  The function  [uploadStartupDirectory(String directory)](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands)  can be used if the xml files are stored in a different directory.
In order to store an agents' information in the xml file you need to run the following command on the command line.

    java -cp "pathtoLas2PeerLib\*" i5.las2peer.tools.UserAgentGenerator <Password> <LoginName (Optional)> <Email (Optional)>

For example a command could look like that:

    java -cp "C:\Documents\LAS2peer-Sample-Service\lib\*" i5.las2peer.tools.UserAgentGenerator userAPass "UserA" 

Refer to [Storing Agents in XML Description Files](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/Storing-Agents-in-XML-Description-Files) to understand how the agents should be stored in a project.

#### Adding User Agents using the interactive command line
Another way would be creating the agents after the node started by either calling the UserAgentGenerator 
in a java service code or on the command line.  Here you do not need to have an xml file storing an agents' information.  On an open node with an interactive command line you need to execute the following commands in order to add a user agent.

The following command stores a UserAgent with the Password "Pass" in a variable "usr".

    usr=i5.las2peer.security.UserAgent.createUserAgent("Pass")

The following two commands are _optional_.  The second command gives the user agent a login name.  Users are not required to have a login name and hence this step is optional.  Before changing an agents name, its private key needs to be unlocked.

    usr.unlockPrivateKey("Pass")
    usr.setLoginName("OptionalUserName")

The following command registers the user Agent to the P2P network.  Here the `unlockPrivateKey` method gets executed internally, if it was not yet called.

	registerUserAgent(usr,"Pass")	

#### Adding User Agents in a Java Service Method

In order to create a User agent (i5.las2peer.security.UserAgent) in a Service Code, the same methods that were invoked on the command line will be called here too.

    UserAgent userAgent = UserAgent.createUserAgent("Pass");
    userAgent.unlockPrivateKey("Pass");
    userAgent.setLoginName("Name");

These statement are explained in detail in the previous section.  After the user agent is successfully created one needs to add it to the current running node.  To get a reference of the current node (i5.las2peer.p2p.Node) in a service class (a class that extends i5.las2peer.api.Service), the function `getActiveNode()` needs to be called.  

    Node node = this.getActiveNode();

Finally the function `storeAgent(Agent)` is called to add the User Agent to the Nodes' known agents. This function does not register the User Agent to this node.  

    node.storeAgent(userAgent);

In order to register the User Agent to the current node, a call to the function `registerReceiver(MessageReciever)` has to take place.  Calling this function registers the given User Agent to this node.  One User Agent is allowed to be registered in a running node (using `registerReceiver`), but a node can store the information of multiple user Agents (using `storeAgent(userAgent)`).

    node.registerReceiver(userAgent);

The [Las2Peer Tutorial Project](https://github.com/rwth-acis/LAS2peer-Tutorial-Project) Project contains a service method that stores a user agent to the running node.