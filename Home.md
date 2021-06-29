Welcome to the sblogic wiki!

The purpose of this project is to locally test Java servlets and RESTful services on Oracle WebLogic. The RESTful services are created using Spring Boot.

The best place to start is the README and pulling all the code into Eclipse. The project is managed/configured by Maven, so any IDE will work. It is currently building on Java 11 however it builds and runs fine with Java 8. When switching JDKs, update the POM.XML file appropriately.

Install Oracle WebLogic. For this, you will need to create an Oracle developer account. There are 3 downloads available but I found the generic installer to work the best. This is the largest of the 3 downloads. It includes the server and two example domains. For best results, use the same Java JDK version for both building this project and running WebLogic.
