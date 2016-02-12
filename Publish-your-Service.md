# Deploy

To publish your service in a network, you need to have access to at least one node in the network; we assume that they are properly set up (with an node id seed specified), see [[Starting A LAS2peer Network|Starting-A-LAS2peer-Network]] and [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]]. On the first node that should run your service, follow these steps:

* Copy the service jar and its dependencies to the node's `services` folder.
* Generate a new service agent with the service version you want to start, using the [[Agent Generator Scripts|Using-The-Agent-Generator-Scripts]].
* Upload it to a node (see [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]]).
* Start the service as described in [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]].

Now, the service is available in the whole network. If the capacity of one node is not enough, you can run it on multiple nodes following these steps on each additional node:

* Copy the service jar and its dependencies to the node's `services` folder.
* Start the service as described in [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]].

# Versioning

Please use the [[Semantic Versioning|http://semver.org/]] scheme to version your service. Increase the version number each time you update your service and follow the steps above to deploy it.

This has the advantage that services and frontends using your service will not break if your service changes its API.