1. SEI: Service endpoint interface is an interface that contains the method signatures of operations that are part of the web service

2. Service bean implementation class that implements the SEI with the operation functionality

3. A simple JAX-WS container for testing can be built by calling the publish method in javax.xml.ws.Endpoint with an address and the service implementation class

 