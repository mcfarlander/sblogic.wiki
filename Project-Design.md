The project is designed using Spring Boot/Spring MVC.

Building and dependency control is accomplished using Maven. See the POM.XML file for the details. The project is bundled as a WAR file.

Application definition and initialization: org.djohnson.sblogic

Controllers: org.djohnson.sblogic.controller
Models: org.djohnson.sblogic.model
Services: org.djohnson.sblogic.service

Log4J is configured in the file /resources/application.properties. In general, all properties are set here. There is a single profile that is deployed to WebLogic.
