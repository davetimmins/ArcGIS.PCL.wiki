Operations are basically the method calls for a resource at a REST endpoint. So if you want to perform a buffer operation you call the `Buffer` gateway method.

In order to call an operation you will need a request type and a response type.

The request type must inherit from `CommonParameters` and implement the `IEndpoint` interface.

The reponse type must implement `IPortalResponse` though there is a built in class `PortalResponse` which you can reuse in most scenarios.

