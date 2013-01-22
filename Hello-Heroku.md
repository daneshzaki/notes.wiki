Steps for building a Hello World application with Heroku using Java

1. Install Heroku Toolbelt - this provides Heroku command line client (for deploying on Heroku), Foreman (for running ProcFiles) and Git (for storing on code repository).

2. Create a Java class: from the HelloWorld example, a class with an embedded server is created

3. Create a pom.xml for Maven listing Jetty as a dependency. and build using Maven `mvn package`.

4. Set the port and run the class. The server should be running on localhost:<Port>

5. ProcFile: is a file used for deploying to Heroku. It contains details of the Dyno (a basic unit of composition in Heroku) module to be run and the Java command. For the HelloWorld example, the contents would be: 
`web:    java -cp target/classes:target/dependency/* HelloWorld`

6. Upload app to git `init` `add` `commit`

7. Deploy to Heroku `heroku create`, `git push`

8. Start one dyno instance on Heroku using the command - `heroku ps:scale web=1`

9. Visit the app using `heroku open` 

10. Heroku Logs can be seen by giving the command `heroku logs`

> Reference: Hello World Article at Heroku DevCenter: https://devcenter.heroku.com/articles/java