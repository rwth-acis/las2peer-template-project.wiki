
There are different ways to register user agents using the UserAgentGenerator class.  
One approach would be storing the agents' information in an xml file and loading the xml file after the node starts.  
These xml files are loaded using the [uploadStartupDirectory](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands) command
and consequently, those agents that are stored in the startup folder, get registered in the network.  
The function [uploadStartupDirectory(String directory)](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands)
can be used if the xml files are stored in a different directory.
In order to store an agents' information in the xml file you need to run the following command on the command line.

    java -cp "pathtoLas2PeerLib\*" i5.las2peer.tools.UserAgentGenerator <Password> <LoginName (Optional)> <Email (Optional)>

For example a command could look like that:

    java -cp "C:\Documents\LAS2peer-Sample-Service\lib\*" i5.las2peer.tools.UserAgentGenerator userAPass "UserA" 

Refer to [Storing Agents in XML Description Files](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/Storing-Agents-in-XML-Description-Files) to understand how the agents should be stored in a project.

















This tutorial explains which steps are needed to create an agent and store its information in an XML description file.
An example of creating a user agent will be illustrated in detail.  Creating and storing different kind of agents is basically the same procedure.  The class names and parameter list differs between each different kind of agent.

Creating a user agent XML file descriptor one needs to run the following command on the command line.
We assume here that the required libraries to start LAS2Peer are all stored in the given lib path.

    java -cp "C:\Documents\LAS2peer-Sample-Service\lib\*" i5.las2peer.tools.UserAgentGenerator userAPass "User A" usera@mail.com

The following output shows what is returned after executing the previous command.

```
C:\>java -cp "C:\Documents\LAS2peer-Sample-Service/lib/*" i5.las2peer.tools.UserAgentGenerator u
serAPass "User A" usera@mail.com
<las2peer:agent type="user">
        <id>2191391394947202766</id>
        <publickey encoding="base64">rO0ABXNyABRqYXZhLnNlY3VyaXR5LktleVJlcL35T7O
ImqVDAgAETAAJYWxnb3JpdGhtdAASTGphdmEvbGFuZy9TdHJpbmc7WwAHZW5jb2RlZHQAAltCTAAGZm9
ybWF0cQB+AAFMAAR0eXBldAAbTGphdmEvc2VjdXJpdHkvS2V5UmVwJFR5cGU7eHB0AANSU0F1cgACW0K
s8xf4BghU4AIAAHhwAAABJjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAJmPDjXXc5AIQ5g
nbkuxBfWbZBrYdB7929E/zTu/AcUqyDFsC6XmySku3WvVtl4RgpcHUtZoMfPbfihkmMn6BAYOzk3K61W
x8t0+2fmxtcJrRbP4RhuQ/M7XNFwDPAlHTLjq/cqHghc6TqN+7TJbRg3ryXXXcTiXvMAI+LsREiFy8lm
GYDowp91+YAeSNQ2cEonCM6zceSyEq4+B413p8ZWndXGj6vKv16ZOdW6O4tJ/YUd17aDByVfkP+GSYT5
I04ATKJck2dywnz2U03aBmCodkGtz5N6qujGudkWXbVYWJrZjmUCAU6A/8L+N1xH6DWt162BayE4dnBB
rVTVUQ9ECAwEAAXQABVguNTA5fnIAGWphdmEuc2VjdXJpdHkuS2V5UmVwJFR5cGUAAAAAAAAAABIAAHh
yAA5qYXZhLmxhbmcuRW51bQAAAAAAAAAAEgAAeHB0AAZQVUJMSUM=</publickey>
        <privatekey encrypted="AES" keygen="PBKDF2WithHmacSHA1">
                <salt encoding="base64">AoQyG/dCx45rHL7zyg1sRw==</salt>
                <data encoding="base64">3zGMeGGIlEjUt/1UpQC8KFlE1M+I/Dj6qYBr+BY8
cN5n0NPhEKD3jrVVQU9XcnToauvWy59RnsTmYTzcw22WlN/6NqMc6/F6fca3etpDS1tCAoyWoCYsXD0a
J7lgu4m4oJ2VD37d7zDNBFo9vaMCecP+W0o/zktvS8T3VQ4bHZx13gGXTNlhiDFSD+LdlKDQJJ5erASU
PXNZz8rtkmhBjWh6ZbVGF1hPdBF5E70vOzhe3PYsstWjqSQ5fsrbUTVIk9Dgy1N1G1xpmxs3ouM8ibaj
4T2ybI8s5gAGfdVhUbAL8g6kPmRbyCbsPorPMtrvDFih6QvJUCQYAxPLa79l5Ch32x4C1hYZA/1iwcrH
h9qC4x90n8vB06ZuLjB0U8bwNysMUFgNTR5B5PnI8JqvULKbzkfySYpYPA8tVcytUubveywfizfNRKEg
QV5T70jWOE6fKUXZIAbiiXJLLctL3mIQYWKEkJvG7H7o6OWERNBGe+u1FQAsTMdVuzF9pJXx+NVnjMNe
BAzJ4pkeNUOiiXBtQ/s2jG2pByN5erkMT2AaXGWN8rwuc4RfgJJr0oEC6FFRyNs0OUXGUA/mURzkCRfJ
M2Gyk3rvYoeTkCwwmvNR8gh06JtYhuuV8QXV0pdcmmv6W1Lp0s1sib/dCyihSvONwEsYZYQ7OF2C+SL5
WqP+CBu8Eohny+HPkwuSESqWx4ivXD4A66F7fyHhrbRGdjgq8GnkKU9whgCD4DKyonzdi7CEwWoPhHib
Ea9Umeak28OrnYGAqkQh8CdKTByrZeVraijNaTPKOw03yxsmP5lkaOLOw9JtSHraZFQ1nGfGvYC9hKbX
9z0jMHK07Jflgnbl0ksXTC1sJ/qCCJ5sHlkqfQOrNFabTyboash6y3tbTCxLFo9rhPPqJaeCX+TThyEa
f9F83OKoyC2x5Le/0xh9sKm4Doz8Kw0eya2AkouOH+kqGGSZ3Eiqz9rtdduBZWSYZ16NLpVwWYs9myy7
kWpQSFZK+9B0fyQ/t9xnghfmszKP+8dtfqe1ytLlhaijhlo7tdiQMm2qoFrbuAeg4PX+sMa7h7kjkYUn
PeQd/CBoffX62+wi3BOf6Mys+iGm9yfFvS9PcFYERLo6nxnOU6OZWWhnd/3JbOrjy3EGSvaAymODGDpg
2Xa6Nzyqgmz+wsdh7phg1kghUn8fHy8ADJXw6/d3xyW/MlfL1XWACVvNUWp2asWLH+pn2lxIEJ1tRK1N
gItJRNM6Nn7WZpo7va4vApOVuFGAFy7P3rlgNlx84hyFSfmS6/FEUfqcAwYpjfvWo7LTPKdH9N4rB5Ig
btVnTIRSooFWn+66G9iA3XE0HoRr2oKppoB0Piixu7FuIHBOPkZV165JX0TTPgleAm5xd1CGUdxeSuB0
SPMKmhpMYGD3b6SA/nFiQkNoTqhQQQNseZbmddNB2QBFqZ1SOEPrAjCe+kRZrN9wQErYrUos1W/mb2eV
huf+FGP+OPwHOLsbbCNKwPa3GoNoPU8/D7EaWO2Ft5TOjGliOWhht6c4XkPVIP+WLJr2uX5NMP3mTE1e
ny2arUNJpFWwSZNyNUY7Dg/Pk/xR2l61JoCGs0FEGHxNSj0FM8cID3lU4I+m7XZRUDd6OS/Q6Vks2GOM
ckqaSgdtUZ2YC7ZbqZ4jmvtNz7d+HDTWwytvrLQYsVUtbBDLghlsGbUXax4GeNMAK5BGDP9LwtrNc/Ox
6vtWLH9vtaCJSvLlw8rbxeAljkCkHO+/tYOlXHJbhFLIKok8eK8bmgVqxIqKyeUbKD3M4xfohi1T36zR
uElCkoOsk6SQV83ZrJkmzMvbD9nT0I+1bhNBmhh9x6vswwL3XhlmKnv5jBNV+n337SOKgyEv+A7p4M+5
088BVVz5trCvTTd/3SmU6ZgvDFBJwAzXHylSdJQ9vgwxgXuYTpylnlQdousMlzQ1NcDRHu/RP1tA123l
WFK/bVUgW5T4dd57i9JAQ14d</data>
        </privatekey>
        <login>User A</login>
        <email>usera@mail.com</email>
</las2peer:agent>
```

This XML generated file needs to be stored in an `.xml` file format and given a name that starts with `agent-`.  For example this user agent could be named `agent-User1.xml`.  Ideally those agent `.xml` files would be stored in the `startup` directory for them to be loaded using the [uploadStartupDirectory](https://github.com/rwth-acis/LAS2peer-WebSample-Service/wiki/L2pNodeLauncher-Commands) command, however this is not a requirement.  

A directory that contains agent's `.xml` description files, needs to contain a text file with the name `passphrases.txt`.  This file contains a mapping between each agent stored in this directory and its pass phrase.
The passphrases of a directory containing a user agent named `agent-User1.xml` and a service agent named `agent-serviceA.xml` could look like this :

```
agent-serviceA.xml;servicePass
agent-User1.xml;userPass
```
