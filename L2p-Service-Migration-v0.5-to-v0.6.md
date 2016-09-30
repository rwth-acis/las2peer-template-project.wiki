## REST services (BREAKING CHANGE)

### API

* From now on, REST services should inherit from the ``RESTService`` class. You should remove ``getRestMapping`` and ``debugMapping`` from your service class.

* Also, in the unit tests, the ``testDebugMapping`` can be removed.
Furthermore, the following lines can be safely removed:

  ``` java
  connector.updateServiceList();

  // avoid timing errors: wait for the repository manager to get all services before continuing
  try
  {
    System.out.println("waiting..");
  	Thread.sleep(10000);
  } catch (InterruptedException e)
  {
    e.printStackTrace();
  }
  ```

* The ``@Version`` annotation is deprecated and will be removed in future, since it's not used anymore (and was never used).

### Service paths

From now on, services are **determined by the first path segment**. That means, that services cannot share a common path prefix.

If you have two services running at ``/my/service1`` and ``/my/service2``, this is not possible anymore.

### Moved Swagger endpoint

The Swagger endpoint runs now at ``/service/swagger.json`` instead of ``/swagger.json`` and serves documentation for only one service.

### Service versions in URIs

A service version can optionally be specified in the URI. Read more about it [[here|REST-Mapper:-Service-API]].

## Service Agents

Starting a service has been made easier, read more about it [[here|Agents-Services]].
