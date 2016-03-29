The p2p infrastructure of las2peer provides a distributed data storage architecture. To ensure data consistency when nodes add or leave the network, all data are reproduced and stored redundant on multiple nodes.

**To keep data across node restarts, a node must not change it's id! This is guaranteed by setting the node id launch paramter `--node-id-seed` . Otherwise a node will generate a random node id per start. See [[L2pNodeLauncher Commands|L2pNodeLauncher-Commands]]**

Any Java object with the Serializable interface can be stored inside the network. Each object (called Envelope) is identified by an unique id. The developer is free to use any String as identifier. A good practice is to start with the service or application name and attach a finer grained application internal id.

The content of envelopes is encrypted with it's owners (any Agent object) keys. In most cases the ServiceAgent should be used as owner.

## Fetching data from the network

To fetch an object from the network you have to fetch it's covering Envelope object first by calling:

`Envelope env = getContext().getStoredObject(Class<?> YourSerializable.class, String identifier);`

Next step is to open the Envelope object by calling:

`env.open(Agent owner);`

Then you can extract your Serializable data object with:

`YourSerializable data = env.getContent(YourSerializable.class);`

## Persisting data inside the network

To upload data you start with creating the capsulating Envelope object by calling:

`Envelope env = Envelope.createClassIdEnvelope(new YourSerializable(), String identifier, Agent owner);`

The last parameter adds the Agent `owner` as reader. You can add more readers by calling:

`env.addReader(Agent reader);`

Second step is to open the Envelope:

`env.open(Agent owner);`

**Please note that the owner instance has to be unlocked!**

Next step is to update or set it's content by calling:

`env.updateContent(yourSerializableInstance);`

Add a signature to the Envelope. This will grant exclusive writing access to the `owner`. If no signature is provided, all readers can overwrite the Envelope.

`env.addSignature(Agent owner);`

Then you close the Envelope with:

`env.store();`

`env.close();`

## Group access

If you want several Agents to share an Envelope object, you can use a GroupAgent as owner of an Envelope.

First you create a GroupAgent with:

`GroupAgent group = GroupAgent.createGroupAgent(Agent[] members);`

Unlock it using an unlocked member:

`group.unlockPrivateKey(Agent member);`

Store it in the node:

`getContext().getLocalNode().storeAgent(group);`

Then you can use this Agent as owner for fetching and storing like shown above.

**The GroupAgent has to be unlocked to open an Envelope!**
