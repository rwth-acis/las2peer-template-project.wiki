Work in Progress!

*This tutorial will guide you through the process of starting your first LAS2peer network. It is highly recommended that you read the step by
step [[First Service|Step-By-Step_First-Service]] tutorial first to have an idea of how to build your service. This tutorial builds up on it.
It is split into two parts: The first part explains the build up of a LAS2peer instance, giving you some insight into how you can configure
your node. The second part deals with starting a LAS2peer node with the [[L2pNodeLauncher]].*  

### Build-Up of a LAS2peer instance  

##### The 'bin' Folder
After having successfully completed the first tutorial, you have a complete LAS2peer instance that is ready to run. 
It should look something like this:  

![calculateRectangleAreaInvokeCmd](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki/assets/img/starting-a-LAS2peer-network/project-structure.png)

To give you an insight into the configuration of a LAS2peer instance,
let us take a look at the different folders:  

##### The 'bin' Folder
This folder contains a start script and two agent generator scripts.

##### The 'etc' Folder

##### The 'startup' Folder

##### The 'lib' Folder

##### The 'log' Folder

##### The 'service' Folder  


### Starting a LAS2peer Node / Network    
All you have to know is a port that you can open at your machine.
If you want to join an existing network, you need to know the address and port of one participant.

The L2pNodeLauncher is LAS2peer's tool to start (and to a certain degree manage) a LAS2peer node.
Please use the helper script located at **bin/start_network.sh(/bat)**, which starts the L2pNodelauncher.  

You can add parameters to the last line of this script, according to the following examples:  

1) start a new network with  

    [..] i5.las2peer.tools.L2pNodeLauncher -s 9001 - interactive

2) add an additional node with  

    [..] i5.las2peer.tools.L2pNodeLauncher -s 9002 IP_OF_THE_FIRST_MACHINE:9001 interactive

3) If you want to directly execute test methods at the nodes just put their names as additional parameters
to the script like  

    [..] i5.las2peer.tools.L2pNodeLauncher -s 9003 - uploadStartupDirectory startService('i5.las2peer.services.servicePackage.ServiceClass','SampleServicePass')

Each started node will continue to run if the last command executed via command line does not give a "shutdown" command.

You can stop the complete run using "Ctrl-C" at any point.

You can find detailed log files for each node in the directory "log/" afterwards.

For more information about the L2pNodeLauncher, please visit the [[L2pNodeLauncher Tutorial|L2pNodeLauncher]].  
