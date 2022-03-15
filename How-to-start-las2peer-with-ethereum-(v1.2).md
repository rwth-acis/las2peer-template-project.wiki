# This tutorial is intended for Windows 10 users!

# Tools needed
Windows 10 users need to have the Docker Desktop App installed.

# Starting the las2peer network with ethereum
Make sure you have Docker properly installed using the following commands: `docker --version` `docker-compose --version`.
Make sure you have installed Node, we will need the **node package manager** later.
Also you may want to make sure that your PowerShell Execution Policy is set up right. Open Windows PowerShell as administrator and type the following command: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`

Let's start by downloading the ethcompose.yml file from this [repository](https://github.com/rwth-acis/las2peer-ethereum-cluster/tree/docker-compose-eth/docker-compose-files) in our workspace directory (or just any directory of your choice). After you download this file run the following command to start the ethereum network: `docker-compose -f .\ethcompose.yml up`.
Then you can see the following Volume being created in the Docker Desktop App:

<img width="742" alt="DockerVolume" src="https://user-images.githubusercontent.com/38585407/158406949-32fb3e07-9fb9-43de-8365-be45b627bf63.PNG">

Next, clone the following GitHub repository: [https://github.com/rwth-acis/las2peer-registry-contracts](https://github.com/rwth-acis/las2peer-registry-contracts). When done, navigate to the directory, open it in Windows PowerShell install all the dependencies with `npm install` afterwards run the following command: `./node_modules/.bin/truffle migrate`. If everything runs successfully you should see the deployed smart contracts with their addresses, transaction hashes, etc.

Now we have to clone the las2peer git repository: [https://github.com/rwth-acis/las2peer](https://github.com/rwth-acis/las2peer)
In order to connect the las2peer network to the Ethereum blockchain navigate to the directory you cloned the las2peer repository in and open Windows PowerShell then type the following command:

`java --add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED -cp "core/src/main/resources/;core/export/jars/*;restmapper/export/jars/*;webconnector/export/jars/*;core/lib/*;restmapper/lib/*;webconnector/lib/*" i5.las2peer.tools.L2pNodeLauncher --service-directory service --node-id-seed 1 --ethereum-mnemonic "differ employ cook sport clinic wedding melody column pave stuff oak price" startWebConnector interactive "node=getNodeAsEthereumNode()" "registry=node.getRegistryClient()" "n=getNodeAsEthereumNode()" "r=n.getRegistryClient()"`. 

For Linux users the **semicolons(;)** must be replaced with **colons(:)** .

After the command was executed we can start my_new-service from the [las2peer-template-project](https://github.com/rwth-acis/las2peer-template-project). Navigate to the _.\las2peer-template-project\my_new_service\export\jars directory_, copy the file inside and place it to _.\las2peer\core\lib_ directory. Then start the service by executing the following command: `startService("i5.las2peer.services.serviceName.ServiceName@1.0.0")`.

To make sure everything runs properly, check the frontend: `http://localhost:8080` If the fingerprint is green, then our node is connected to the blockchain. 

<img width="483" alt="Frontend-GreenFingerprint" src="https://user-images.githubusercontent.com/38585407/158426987-04c3d0f5-76a2-47c8-93da-1c9f4543c5af.PNG">



# Useful tips
* Delete the .\build directory from the _las2peer-registry-contracts_ before every migartion.
* The running network can be shut down with `docker-compose -f .\ethcompose.yml down` and then you can go to the three dots of the volume in Docker Desktop and remove it.













