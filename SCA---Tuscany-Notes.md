Service Component Architecture (SCA) is a model for building services. It provides capabilities to compose services and include dependencies called References. Apache Tuscany is an open source implementation of the SCA 1.x and 2.x standards. 

By following the "Getting Started with Tuscany" exercise, the following key points are learnt:

 o   Remotable annotation is used to make an interface publicly available as part of a WSDL port

 o   Reference annotation is used to inject a reference instance

 o   Property annotation is used to inject a configuration property value  

 o   Composite file is created to contain the details of the service assembly. It contains:

§  The root of the file is Composite

§  Class names of service implementations

§  Class names of references

§  URIs of services

§  Properties to be injected

§  Binding types

Further reading: http://tuscany.apache.org/sca-java-architecture-guide.html 

 

 