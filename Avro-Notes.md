Apache Avro provides schemas for JSON entities. The schemas are defined in JSON format and can be used in multiple languages including Java, using the APIs provided. 

The schema is defined in a .avsc file in a JSON format. The contents of the schema are similar to an XML schema but the representation is in JSON. An example of an Avro schema is listed below:

`{"namespace" : "com.daneshzaki",`
`"type": "record",`
`"name": "Customer",`
`"fields":[`
	`{"name": "Name", "type": "string"},`
	`{"name": "CustomerID",  "type": "string"},`
	`{"name": "Address", "type": ["string", "null"]}`
 `]`
`}`

Avro provides tools to generate classes from the .avsc schema file. The generated classes can be imported in code and used as objects. e.g. `new User(); user.setName("Danesh");` etc. 

Objects can also be instantiated in code without generating code. In this case, the objects will be considered generic, and the attributes can be stored as name-value pairs e.g. `user1.put("name","Danesh");`

Avro also provides classes to serialize objects to files and deserialize them to JSON.

