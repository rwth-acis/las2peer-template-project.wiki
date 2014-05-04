Work in Progress!

*This tutorial will guide you through the process of starting your first LAS2peer network. It is highly recommended that you read the step by
step [[First Service|Step-By-Step_First-Service]] tutorial first to have an idea of how to build your service. This tutorial builds up on it.
It is split into two parts: The first part explains the build up of a LAS2peer instance, giving you some insight into how you can configure
your node. The second part deals with starting a LAS2peer node with the [[L2pNodeLauncher]].*  

### Build-Up of a LAS2peer Instance  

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
Now that you have configured your node, you can start it with the 'start_network' script in your ' bin' folder.
All you have to know is a port that you can open at your machine. If you want to join an existing network, you need to know the address and
port of one participant.  


You need to add parameters to the last line of the script, according to the following schema:

    [..] i5.las2peer.tools.L2pNodeLauncher -s [PORT] ['-'|IP] [optional: additional commands  and / or 'interactive']

The [PORT] determines, at which port your node should be started. The second parameter indicates, whether a new network shall be started ('-')
or if the node shall join an existing network. In that case, you need to add the IP and port here. After this, you can add additional parameters
from the L2pNodeLauncher. If you add 'interactive', the launcher will enter the interactive mode after the node's startup (see the
[[L2pNodeLauncher]] tutorial for more information on this topic).

As an example, you could do the following:  

1) Start a new network with your node starting at port 9001:  

    [..] i5.las2peer.tools.L2pNodeLauncher -s 9001 -

2) Add an additional node to your network at port 9002 and enter the interactive mode:  

    [..] i5.las2peer.tools.L2pNodeLauncher -s 9002 YOUR_IP:9001 interactive

Each started node will continue to run if the last command is not the 'shutdown' command.

You can stop the complete run using 'Ctrl-C' at any point.

You can find detailed log files for each node in the directory 'log/' afterwards.

To end this tutorial, here is a list of commands that can be executed at a node in interactive mode to start and use the service we developed
in the tutorials (please note that you might have to slightly adjust the names according to the ones you chose):

* uploadStartupDirectory
* startService('i5.las2peer.services.myNewService.MyNewServiceMainClass','someNewPass')
* registerUserAgent('UserA','userAPass')
* invoke('i5.las2peer.services.myNewService.MyNewServiceMainClass','validateLogin','')
* invoke('i5.las2peer.services.myNewService.MyNewServiceMainClass','exampleMethod','What a beautiful service!')

The result should look something like this ([open in new window](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki/assets/img/starting-a-LAS2peer-network/command-line-screenshot.png)):  

![calculateRectangleAreaInvokeCmd](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki/assets/img/starting-a-LAS2peer-network/command-line-screenshot.png)

For more information about the L2pNodeLauncher and its usage, please visit the [[L2pNodeLauncher Tutorial|L2pNodeLauncher]].  
