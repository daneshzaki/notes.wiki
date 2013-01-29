WebSphere Registry and Repository comes enabled with a default profile called Governance Enablement Profile (GEP) that comes with lifecycle models, roles, governance policies etc that can be customized. The following are the key capabilities of WSRR:

**Publishing**: Artifacts that can be published are WSDL, XML, XSD, WS-Policy, SCA modules, documents. Concept is a term to represent an object without a concrete representation. The published objects can be queried and retrieved using the web console or the Eclipse plug-in. 

**Service Metadata Management**: WSRR can be used to define/modify service metadata. The metadata that can be modified are:
* 	Properties (key-value pairs) e.g. Author name, location etc.
* 	Classifications (categories) 
* 	Relationships (dependencies) - useful while doing impact analysis of services and components. 

**Impact Analysis**: Selecting "Include entities that depend on this entity" from the Impact Analysis tab will display the artifacts dependent on the selected service/object.

**Governance**: WSRR comes with a default service lifecycle consisting of the following states: Created, Model, Assemble, Deploy, Manage and Retired. This lifecycle can be customized (in the Configuration Perspective). All the lifecycle states can be governed through WSRR. Selecting "Make Governable" checkbox for a service, makes it governable. The state of the service from the lifecycle states mentioned above can be selected. The service can be transitioned from one state to another. Governance policies are configured in the Configuration Perspective

**Dynamic Lookups**: WSRR provides dynamic endpoints on service lookup

**Notifications**: WSRR can send notifications when a service or object changes. Notifications are configured in the Configuration Perspective

**Reuse**: The web UI can be used to search for services that are available. These can be reused accordingly.

> Version used: WSRR 7.0
