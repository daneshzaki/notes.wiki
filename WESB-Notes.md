### Mediation Module
* The building block of WebSphere ESB (WESB) solutions is a Mediation Module
* One mediation module generates 4 JEE staging projects: App, EJBClient, EJB, Web
* One mediation module = one EAR

### Bindings and SMO
* The services to be exposed are Exports
* The services to be invoked are Imports
* Bindings are protocols such as SOAP/HTTP, SOAP/JMS, SCA, JMS/EJB, WebSphere Adapters
* An interface corresponds to one export or import
* A mediation flow could either be a request or response flow
* SMO = SDO + context + header
* SMO = Body (payload), Header (protocol info), Context (data specific to the logic of the flow e.g. Operation name)
* Mediation primitives are the smallest building blocks of a mediation module (Message Logger, DB Lookup, XSLT)
* CBE - Common Base Event has a root tag called Situation