Administration Form provides the ability to add/remove users, services, adjust calendar and other settings to run QSystem

Access to the Administration Form requires the following:
1. Access to the MySQL database.  In Openshift we require you to port forward to the MySQL database using the OC tools.
2. A local copy of the compiled QSystem application.
3. You will need to adjust the qsystem.properties file to include:
* http-protocol-post = 80
* web-service-url = https://<project URL>/<office-name>/qsystem
4. Add the local environment variables for the following:
* SET MYSQL_SERVICE=localhost
* SET MYSQL_USER=<get from secrets>
* SET MYSQL_PASSWORD=<get from secrets>
* SET MYSQL_DATABASE=<get from secrets>
5. The go to the dist folder and run this command: java -cp QSystem.jar;lib/* ru.apertum.qsystem.client.forms.FAdmin -d -ide


