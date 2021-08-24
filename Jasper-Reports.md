A sample Jasper Reports REST endpoint is available at /api/jasper. It will create a list of data points and add them to a sample report. It will then use the response object to download the report an an Excel file.

The sample report is in /src/resources folder. It can be viewed and edited with a Jasper Reports plugin. If using the Eclipse plugin, you will need to compile the report template and republish the application.

The controller has several export settings set. Removing space between columns and rows will produce a clean spreadsheet.