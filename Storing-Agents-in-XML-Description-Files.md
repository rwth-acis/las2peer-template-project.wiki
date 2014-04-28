This tutorial explains the usage of the agent generator scripts located in the 'bin' folder of this project.  
Agents can be persisted in an XML description file, having the benefit that they can be for example uploaded automatically at a node's startup
(using `uploadStartupDirectory`, see also the [L2PNodeLauncher Commands](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki/L2pNodeLauncher-Commands)).  

There are two types of agent generators. One is the 'UserAgentGenerator' and the other one is the 'ServiceAgentGenerator'.

#### Generating a user agent

To generate a user agent, you need to adjust the last three parameters of the last line of your 'start_UserAgentGenerator' script:
  
	[..] i5.las2peer.tools.UserAgentGenerator [desired pass phrase] [desired user (login) name] [desired mail address]
	
While the last two parameters are optional, you have to provide a pass phrase. Please note, that you have to put your parameters in
quotes, if you use blanks in them.

The output looks something like this:  


```
<las2peer:agent type="user">
        <id>2191391394947202766</id>
        <publickey encoding="base64">[..]</publickey>
        <privatekey encrypted="AES" keygen="[..]">
                <salt encoding="base64">[..]</salt>
                <data encoding="base64">[..]</data>
        </privatekey>
        <login>[..]</login>
        <email>[..]</email>
</las2peer:agent>
```

This needs to be stored in an `.xml` file and given a name that starts with `agent-`.  


#### Generating a service agent

To generate a service agent, you need to adjust the last two parameters of the last line of your 'start_ServiceAgentGenerator' script:
  
	[..] i5.las2peer.tools.ServiceAgentGenerator [your service class] [your service pass phrase]
	
Please note, that the service class must exactly match your service's main class (e.g. the one that extends 'service').  

The output looks something like this:  


```
<las2peer:agent type="service" serviceclass="[..]">
   <id>[..]</id>
        <publickey encoding="base64">[..]</publickey>
        <privatekey encrypted="AES" keygen="[..]">
                <salt encoding="base64">[..]</salt>
                <data encoding="base64">[..]</data>
        </privatekey>
</las2peer:agent>

```

This needs to be stored in an `.xml` file and given a name that starts with `agent-`.
