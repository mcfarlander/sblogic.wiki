The Oracle WebLogic Server can be downloaded from https://www.oracle.com/middleware/technologies/fusionmiddleware-downloads.html

For best results, get the generic installer. This is approximately 600 megs and is the largest of the three downloads on that page. This includes the server, all the tooling and two example domains.

The download comes as an executable jar. Before installing, make sure the install will be using your preferred version of Java (8 or 11). Once installed, switching to a different Java version is possible, but difficult. It involves touching a number of files and setting the the updated path to Java.

Run the installer with java -jar path_to_downloaded_installer.jar

This will launch the wizard that will walk you through the rest of the process. You will be able to optionally install additional tools and the examples.

WebLogic is a full J2EE platform server.