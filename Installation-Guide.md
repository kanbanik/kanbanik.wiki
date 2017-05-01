# How to Install and Run Kanbanik

There are three ways how to install kanbanik:
* Install from docker
* Using built WAR file
* From sources

# Install from docker
Kanbanik is now available also as a docker container: https://hub.docker.com/r/jelkosz/kanbanik/
To install it, run the following commands (works on Linux):
* create a directory for mongodb to store the data, e.g.: `mkdir -p /data/localdb`
* set the proper selinux policy on it: `chcon -Rt svirt_sandbox_file_t /data/db`
* create a network for mongodb and kanbanik to talk on: `docker network create --driver bridge kanbanik_nw`
* get the mongodb: `docker pull mongo`
* run mongo: `docker run -d -v /data/localdb:/data/db --network=kanbanik_nw --name mongodbserver mongo`
* get the kanbanik: `docker pull jelkosz/kanbanik`
* run kanbanik: `docker run -d --network kanbanik_nw -p 8080:8080 -e MONGODB_HOST='mongodbserver' jelkosz/kanbanik`

Now you will be able to access kanbanik on the 8080 port of localhost.

# Install Using WAR file
* Install MongoDB (2.2.0 or higher)
* Run MongoDB on default port (27017)
* Install java
* Install a java web server of your choice (e.g. jetty, tomcat, etc.).
* Download the kanbanik-application-<version>.zip from the download section
* Unpack the application
* Deploy the kanbanik.war file into the web server. For example on jetty just drop the war file into jetty/webapps folder.

# Changing the MongoDB connection settings
By default, Kanbanik will try to login to mongo instance with the following settings:
server: 127.0.0.1
port: 27017
db name: kanbanikdb
credentials: without authentication

If you need to change any of this settings, it can be done only in web.xml. To do it, you need to edit the web.xml inside the WAR archive in the kanbanik-application.war/WEB-INF/web.xml
The following options are there:

| Param | Description | Default Value | 
| ----- | ----------- | ------------- | 
| mongoServer | Server where the MongoDB instance is running | 127.0.0.1 | 
| mongoPort | Port on which MongoDB is listening | 27017 | 
| mongoDBName | The name of the DB in the MongoDB instance. Should not make sense to change it. | kanbanikdb |  
| mongoAuthenticationRequired | If should try to authenticate against MongoDB | false | 
| mongoUser | The user name used to connect to MongoDB - ignored when mongoAuthenticationRequired is false | empty | 
| mongoPassword | The password used to connect to MongoDB - ignored when mongoAuthenticationRequired is false | empty | 

# Install From Sources
Preconditions:
* JDK 1.6 or higher properly installed and set up
* maven2 o higher properly installed and set up
* If you want to execute also the tests during the build, than a MongoDB instance with no authorization running on default port on the same machine as the build is executed

If you have all the preconditions fulfilled, than:
* First you need to checkout the sources: 
```
git clone https://github.com/kanbanik/kanbanik.git
```
* Open a console and cd to the 
```
<kanbanik-root>/kanbanik-parent directory
```
* Type 
```
mvn clean install
```
  * If you want to skip the tests, than 
```
mvn clean install -DskipTests
```
* This will take a while at the first time, as maven will need to download lots of dependencies.
* If successfully finished, you should find the final WAR in kanbanik-web: 
```
<kanbanik-root>/kanbanik-web/target/kanbanik.war
```
* If yes, you can use this WAR file to deploy to the kanbanik-runtime (Install Using the Runtime) or to your own environment (Install Using WAR file)

# First Login
After you have successfully installed Kanbanik, you will need to log in. The default credentials are:
* **Username:** admin
* **Password:** admin