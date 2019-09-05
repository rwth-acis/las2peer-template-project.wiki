# Overview
v8.0 of las2peer integrates Ethereum block-chain based decentralized service registry and discovery system. This mechanism enables the discovery of services in a network and secure verification of their integrity and origin. This latest infrastructure works on the concept of block-chain. It comprises of a decentralized service registry that is governed by the whole community so that the service releases can be authorized and services instances can be validated. Decentralized service is based on a private block-chain that allows the users to discover the services they need in a secured environment. The main components of decentralized service registry are Smart contracts, Register Gateway and Service Browser.  
This article is going to guide you on how to start your own las2peer network with ethereum.   

# Tools needed
For running your own las2peer network with ethereum you need to have **Docker** and **Docker-compose** installed on your system.  

# Starting the las2peer network with ethereum
After installing the docker and docker-compose, please check if its properly installed or not by using the following commands:  
`docker --version`  
`docker-compose --version`  
After verifying the installation, make sure that you have allocated atleast 4GB of RAM to the docker containers. This can be done via Docker Preferences under the Advanced tab. Now, your system is all ready to set up las2peer network.  
We start by pulling the following Docker images:  
1. `docker pull rwthacis/las2peer:latest`
2. `docker pull tjanson/go-ethereum:monitored-client`
3. `docker pull tjanson/go-ethereum:netstats`

`docker pull rwthacis/las2peer:latest` is the compiled, ready-to-run version of las2peer from the main [las2peer branch](https://github.com/rwth-acis/las2peer).  
`docker pull tjanson/go-ethereum:monitored-client` is an Ethereum client, modified to use a lower than usual mining difficulty.  
`docker pull tjanson/go-ethereum:netstats` is an Ethereum network status monitor.  
  
After successfully pulling the images, make a new directory by using `mkdir directory_name` and then navigate to the newly created directory. Now, to retrieve** the ready-to-run [docker-compose file](https://gist.githubusercontent.com/Arj-Shahid/b0d25e86b599a9979b1545db65928ec6/raw/1bab0b6031a6c05e4347894fd39636255a375e58/2-nodes.docker-compose.yml) we will use the following command:  
`wget https://gist.githubusercontent.com/Arj-Shahid/b0d25e86b599a9979b1545db65928ec6/raw/1bab0b6031a6c05e4347894fd39636255a375e58/2-nodes.docker-compose.yml`  

_**But first make sure that you have [wget](https://www.gnu.org/software/wget/) software package installed on your system._         
    
You can see that the new [docker-compose file](https://gist.githubusercontent.com/Arj-Shahid/b0d25e86b599a9979b1545db65928ec6/raw/1bab0b6031a6c05e4347894fd39636255a375e58/2-nodes.docker-compose.yml) is now present in your newly created directory. This file is the startup script that will run your own las2peer network. To start the network please use the following command:  
`docker-compose -f 2-nodes.docker-compose.yml up`    
You just have to wait for few minutes and the network will then be started and can las2peer network can then be viewed through [localhost](http://localhost:8080). Now you can enjoy the perks of this network by publishing/using the services. 
  
This network consists of two las2peer nodes and 2 ethereum nodes, since every las2peer node has an associated ethereum node. Therefore, altogether there are 5 container, 4 containers for **ethereum nodes and las2peer nodes** and one container for **ethereum-monitor**. Also, you can track the ethereum network status at localhost:3000.     
To stop the network you can just enter:  
`docker-compose -f 2-nodes.docker-compose.yml down`  

# Some helpful tips

If due to some technical reasons the network gets interrupted while starting then you can do the following:  
1. Check the containers that have been started by using, `docker ps -a`. This command displays all the containers (killed and active).
2. You can now kill the started containers by using, `docker kill [container_name]`
3. Or, if the containers were just created and not running then you can use the following command, `docker container prune` but please be carefull before using this command as this may remove all the stopped containers. Please have a look at the official [docker documentation](https://docs.docker.com/engine/reference/commandline/container_prune/) before using it.      

Lastly, if you want to see the logs of the container, you can use `docker logs [container_name]` command. 