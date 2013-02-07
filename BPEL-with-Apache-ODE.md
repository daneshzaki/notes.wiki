**Important Points:**

1. Apache ODE installs as a WebApp inside a Servlet container/app server such as Tomcat

1. Install/unzip Tomcat and place ODE.war inside the WebApps folder and run Tomcat. Tomcat will explode ODE as a directory

1. In the BPEL Designer plugin for Eclipse, the ODE home should be configured to point to the ODE WebApps directory

1. Simple Hello World process is created that copies the input to the output using an Assign activity

1. A Hello World Service is created during the BPEL project creation

1. The following are configured and changed: port, SOAP binding, address 

1. The Hello World Service is now Hello World Process Service

1. A BPEL deployment descriptor is created with inbound interfaces selected from available ports and related Config

1. Add (deploy) the project to the Apache ODE runtime (from the Servers tab)

1. The BPEL process can be tested by running the Hello World service artifacts WSDL using the Web Services Explorer

> For details: http://www.eclipse.org/bpel/users/pdf/HelloWorld-BPELDesignerAndODE.pdf

**BPMN vs BPEL**
* BPMN is used to model processes at a higher level; when the audience is business users or non-technical people. 
* BPEL is more preferable to implement integrations and service orchestrations. The audience for BPEL modeling is architects and technical people.

> Reference: http://redstack.wordpress.com/2011/01/15/what-bpm-adds-to-soa-suite/