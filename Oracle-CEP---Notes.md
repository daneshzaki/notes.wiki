An Oracle CEP application consists of the following components:

* Adapters that receive event data and forward them to Channels
* Channels that queue up event data for the Processors or event processing agents
* Processors that receive events from channels and process them using the query language. They may generate new events.
* Beans that listen on output channels and execute the user code they contain. They are usually POJOs that can talk to JMS queues, web services, db etc. They get triggered when a new event is generated on the output channel. Event Beans use Oracle CEP Event API and are managed by Oracle CEP
* Oracle CEP Visualizer is a like an admin console for the CEP server. It is by default available at localhost:9002/wlevs
* The output of the HelloWorld example can be seen in Oracle CEP Visualizer under domain/server/services/consoleoutput

**EPN Assembly File**
* EPN (Event Processor Network) Assembly File contains details of the events registered, adapters, processors, channels
* The event repository inside the EPN Assembly File contains the types of events registered
* Values can be set to properties in adapters by providing a tag such as the following:
`<wlevs:instance-property name="message" value="HelloWorld - random no:"/>`

**Configuration Files**
* Configuration Files contain the CQL queries that can be executed by Processors
* Configuration Files can be changed at runtime


**Events**
* Events are tuples i.e. records in database tables. Queries can be executed against them

**Exchanging Data with External Sources**  
Event data can be received and sent to 
* Relational databases
* Caches inside an EPN
* JMS destinations
* HTTP Pub-sub
* Other external sources using custom adapters: for extracting records from Oracle NoSQL db, write a custom class using the Oracle NoSQL Java API (oracle.kv)
