There are a couple methods to add a domain to a WebLogic server. The screen captures step_1_add_server.png, step_2_add_server.png, and step_3_add_server.png show the steps when using Eclipse.

On step 1, you must select the wlserver directory. When you do that, the Java home entry will automatically populate with the JDK path used when installing WebLogic.

On step 2, there are two buttons, one for selecting known domains and another for launching a wizard to create a new domain. It is recommended to create a new domain for SBLOGIC with the wizard. After, use the known domains button to select your newly created domain.

When done, the Server Runtime Environments will list the Oracle WebLogic Server. This will be the base directory (also known as ORACLE_HOME) in the global preferences (see step 3).

Note the debug/deploy setting screen capture. In the global preferences, set the publishing mode as a virtual application. When this is set correctly, you will be able to debug your code within Eclipse.



