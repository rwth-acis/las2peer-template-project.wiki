Services in las2peer should reuse code and communicate with each other. This is done by method invocations.

If possible, the method will be executed on the local node. Otherwise, another node in the network will be employed to handle the call.

If you want to call the method with the current context's main agent as calling agent, use

`Object invokeServiceMethod("i5.las2peer.services.exampleService.ServiceClass", "myMethod", (int) param1, (String) param2, ...)`

The current service agent can also be used as executing entity to handle service-related requests:

`Object invokeInternally(String service, String method, Serializable... parameters)`

Do not use `ìnvokeInternally` for user-related actions as this will bypass las2peer's permission system.
