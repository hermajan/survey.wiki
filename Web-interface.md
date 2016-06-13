Web interface is used for answering questions from users and storing responses from users. It was written in languages <abbr title="HyperText Markup Language">HTML</abbr>, <abbr title="Cascading Style Sheets">CSS</abbr>, JavaScript and Java. For nicer output is used a web framework [Bootstrap](https://getbootstrap.com/).

## Instalation
To access the web interface, a user must first download `survey_web.war` archive with the web interface from [Releases](https://github.com/hermajan/survey/releases). Then it is needed to upload content of the archive to the [Apache Tomcat](https://tomcat.apache.org/) server to the `webapps` folder. After uploading a user must start the Tomcat server with script `bin/startup.sh` (on Linux) or `bin/startup.bat` (on Windows).

## Usage
Opening file `index.html` in a web browser with URL of server starts web interface. There Survey loads list of available questionnaires on the page and the user can select which the questionnaire wants to fill in.
![Home page](https://github.com/hermajan/survey/blob/master/doc/web_home.png)

For selected questionnaire, application loads the `survey.xml` file with questions and renders them to the user in a browser in the form on a web page. There the user will fill in answers in given questionnaire.
![Questionnaire page](https://github.com/hermajan/survey/blob/master/doc/web_questionnaire.png)

Once the user fills in answers and submits them application sends <abbr title="Asynchronous JavaScript and XML">AJAX</abbr> request with answers to the server where the questionnaire is processed through the <abbr title="JavaServer Pages">JSP</abbr> scriptlet. Filled answers are stored on the server in `responses.xml` file. Then application shows the message about saving responses.
![Response page](https://github.com/hermajan/survey/blob/master/doc/web_response.png)

Also web interface runs on [https://hermajan.net/survey/index.html](https://hermajan.net/survey/index.html).