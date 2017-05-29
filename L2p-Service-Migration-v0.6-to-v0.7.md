* rename i5.las2peer.webConnector.WebConnector.properties files to i5.las2peer.connectors.webConnector.WebConnector.properties

* organise imports, some classes/interfaces moved to api package
* replace AgentNotKnownException with AgentNotFoundException
* replace Service.getContext() with Context.get()
* replace fetchEnvelope with requestEnvelope
* replace ArtifactNotFoundException with EnvelopeNotFoundException
* replace Agent.getId() with Agent.getIdentifier()
* replace Agent.unlockPrivateKey with Agent.unlock()
* replace Context.get().getAgent(long) with Context.get().requestAgent(String), the retrieved agent is automatically unlocked using the current main agent
* replace createEnvelope(identifier, content, owner) with createEnvelope(identifier, owner) and setContent(content) call on the returned envelope instance
usual update or create structure looks like this:

Envelope env;

try {

  env = Context.get().requestEnvelope(identifier);

} catch (EnvelopeNotFoundException e) {

  logger.info("Envelope (" + identifier + ") not found. Creating new one. " + e.toString());

  env = Context.get().createEnvelope(identifier, owner);

}

// update envelope content

env.setContent(file);

// store envelope with new content

Context.get().storeEnvelope(env, owner);
