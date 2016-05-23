## Instalation
To access the web interface, a user must first download `survey_web.war` archive with the web interface from [Releases](https://github.com/hermajan/survey/releases). Then it is needed to upload it to the [Apache Tomcat](https://tomcat.apache.org/) server.


## Running
Opening file `index.html`in a web browser starts web interface. There the user can select which the questionnaire wants to fill in. 

In selected questionnaire application loads the XML file with questions and renders them to the user in a browser using HTML, CSS and JavaScript in the form on a web page. There the user will fill answers in given questionnaire. After answering the application sends AJAX request with answers to the server where the questionnaire is processed through the JSP scriptlet. Filled answers are stored on the server in `responses.xml` file.

