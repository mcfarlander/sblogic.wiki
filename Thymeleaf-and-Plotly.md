Thymeleaf is included with the project to provide a simple UI mechanism. See the POM.XML for the version being used. These are one-off views and are not currently in a standard Thymeleaf container.

All HTML files are in /resources/templates.
All HTML-fragment files are in /resources/templates/fragments.
All JavaScript, CSS and images are in /resources/static.

The header fragment is a simple DIV for navigation. It does not load CSS. 

The footer fragment loads all the JavaScript files and has a standard copyright notice.

To generate the map, the Plotly Javascript library is used. 
