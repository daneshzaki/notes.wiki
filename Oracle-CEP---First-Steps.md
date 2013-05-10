An Oracle CEP application consists of the following components:

* Adapters receive event data and forward them to Channels
* Channels queue up event data for the Processors or event processing agents
* Processors receive events from channels and process them using the query language. They may generate new events.
* Beans listen on output channels and execute the user code they contain. They are usuallu POJOs that can talk to JMS queues, web services, db etc. They get triggered when a new event is generated on the output channel. Event Beans are use Oracle CEP Event API and are managed by Oracle CEP
* Oracle CEP Visualizer is a like an admin console for the CEP server. It is by default available at localhost:9002/wlevs
* The output of the HelloWorld example can be seen in Oracle CEP Visualizer under domain/server/services/consoleoutput