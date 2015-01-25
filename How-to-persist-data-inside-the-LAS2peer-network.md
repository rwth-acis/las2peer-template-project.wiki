The p2p infrastructure of LAS2peer provides a distributed data storage architecture. To ensure data consistency when nodes add or leave the network, all data are reproduced and stored redundant on multiple nodes.

**To keep data across node restarts, a node must not change it's id! This is guaranteed by setting the node id launch paramter. Otherwise a node will generate a random node id per start.**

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

Second step is to open the Envelope:

`env.open(Agent owner);`

Next step is to update or set it's content by calling:

`env.updateContent(yourSerializableInstance);`

Then you close the Envelope with:

`env.addSignature(Agent owner);`

`env.store();`

`env.close();`
