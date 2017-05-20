Before download and install the project, be sure you are aware of its structure reading [this](https://github.com/civicreactor/Meals-on-Wheels/wiki/Architecture) and [this](https://github.com/civicreactor/Meals-on-Wheels/wiki/Modules).

# Pre-Requirements
Be sure you have the following software installed on your machine:

* [Maven 3.0](https://maven.apache.org/)
* Java 8
* [Npm](https://en.wikipedia.org/wiki/Npm_(software))
* Git Client


# Front End
TODO

# Back End
1. Go in the server/meals-on-wheels folder and run the following command:

   `mvn clean && mvn package`

2. If you get BUILD SUCCESSFUL message then go one folder further, it's called target/ and run the following command:

   `java -jar target/meals-on-wheels-0.0.1.jar`

   Well Done! Meals on Wheels back-end is up and running on your machine.

3. Connect to the following urls to see the endpoint documentation and manage the in-memory database as well.

   To use swagger and see the documentation open the following URL:
   http://localhost:8080/meals-on-wheels/swagger-ui.html


   To connect to the DB, open the following URL (see application.properties for credentials):
   http://localhost:8080/meals-on-wheels/console/login.jsp


