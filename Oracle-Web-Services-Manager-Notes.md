Oracle Web Services Manager provides a policy framework to manage and secure web services. It allows companies to 
1. centrally define and store policies applied to the multiple web services using OEM and Mgmt Pack for SOA
1. locally enforce security and management policies through configurable agents
1. monitor runtime security events such as failed authentication or authorization

OWSM has the following security features:
* Authentication
* Authorization
* Encryption
* Integrity/non-repudiation
* SSL support
* Support for LDAP directories and Oracle Access Manager

OWSM Architecture
Agents intercept service requests from service client/consumer's request before it reaches the web service
Then execute policy interceptor pipeline containing policies to be executed e.g. security, addressing etc
OEM & Mgmt Pack for SOA is used to centrally manage and act on policies
Policy attachment: through JDeveloper at design time and OEM at runtime

References:
* https://blogs.oracle.com/wssi/entry/introduction_to_oracle_web_services
* http://www.oracle.com/technetwork/middleware/webservices-manager/owsm-11g-tech-wp-134065.pdf