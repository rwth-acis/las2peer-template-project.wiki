This is a list containing the most used commands in the L2pNodeLauncher Class. These commands can be either excuted 
when starting the Node or after the Node has been started. The commands can be copied from this list 
into the commandline with appropiate arguments.

`uploadStartupDirectory`

uploads the contents of startup directory to the global storage of the LAS2Peer Network.

`uploadStartupDirectory('C:\folder')`

uploads the contents of any folder directory to the global storage of the LAS2Peer Network.

`registerUserAgent('UserA','userAPass')`

registers a user that is already uploaded to the global storage of the LAS2Peer Network.

`startHttpConnector`

start the HTTP connector at the standard port (8080)

`startHttpConnector('8081')`

start the HTTP connector at a specific port

`startService('i5.las2peer.services.servicePackage.ServiceClass','SampleServicePass')`

starts a service with a known agent 

`startService('i5.las2peer.services.servicePackage.ServiceClass')`

starts a service ..
    
`invoke('i5.las2peer.services.servicePackage.ServiceClass','testMethod2','xyz')`

function testMethod2 in the service ServiceClass takes one string parameter (use a "-" as separator to pass multiple parameters in the last argument of this call)

`unregisterCurrentAgent`

does exactly what it says. registerUserAgent can be called after calling this method

`waitALittle`

waites for 5 seconds and is used for ex. if previous operations require some time to load

`findService('i5.las2peer.services.servicePackage.ServiceClass')`

looks for the service 'i5.las2peer.services.servicePackage.ServiceClass' in the p2p Network and determines whether it exists..

`findAgent('3393190940551702251')`

looks for the given agent with the given agent Id in the p2p Network.

`shutdown`

closes the current node

`getServiceMethods('i5.las2peer.services.servicePackage.ServiceClass')`

returns all services methods' signatures in the specified class

`interactive`

should be executed as a login argument when starting the L2PNodeLauncher and enables an interactive console

`getLocalNodeInfo`

returns some node information contained in an xml format document

`getInfoOfKnownNodes`

tries to get node information about all known (neighbor) nodes

`getNetInfo`

gets information about other nodes (probably neighbours in the ring)