* Spring is a framework that follows the dependency injection principle
* It advocates use of POJO over EJB so application servers are not a must to run Spring components
* The core Spring modules are Beans, Core, Context and Expression Language. 
* The other modules include Data Access/Integration, Web (MVC/Remoting), AOP, Aspects, Instrumentation 
* POJOs are listed as Beans in a Beans.xml file, they are loaded (instantiated) using an ApplicationContext (e.g. FileSystemXmlApplicationContext, ClassPathXmlApplicationContext, WebXmlApplicationContext:) or BeanFactory class
* Bean entry in Beans.xml should have an id and a class e.g. 
`<bean id="helloWorld" class="com.wipro.HelloWorld">
		<property name="message" value="Hello World!" />
</bean>`
* Scope can be set for singleton to return only one instance of a bean all the time, Prototype always returns a new instance of the bean 
* The BeanPostProcessor interface defines callback methods that can be implemented for instantiation logic, dependency-resolution logic etc. 
* Bean inheritance can be defined in the Beans.xml file 
* Dependency Injection also called as Wiring helps decouple the implementation classes from the application code. 
* The Spring framework handles the instantiation and providing of impl classes at runtime
* The implementing classes are defined in the Beans.xml file



