1. Navigate **[here](https://github.com/settings/developers)** and create your own oAuth app. 
2. There, `Homepage URL` should look like this: `http://localhost:1500/` **<- you can choose any port**
3. `Authorization callback URL` should look the same as `Homepage URL`
4. Then, copy two required fields from your oAuth app: `clientID` & `clientSecret`
5. Clone GitPals repository and open it via your IDE
6. Navigate to a file called `application.properties` located at `src/main/resources/application.properties`
7. Make it look like this:

```
server.port = 1500 (you can set it to whatever you want, it should be the same as you specified on the oAuth page)
security.basic.enabled = false

# if you have your own mongodb database hosted online (like MongoDB cluster or Heroku), uncomment the next line and paste your mongodb uri
# spring.data.mongodb.uri = uri

# if you don't have your own db, proceed to the next step

# here you paste your clientID & clientSecret from your oAuth app
security.oauth2.client.clientId=clientID
security.oauth2.client.clientSecret=clientSecret

# leave as it is
security.oauth2.client.accessTokenUri=https://github.com/login/oauth/access_token
security.oauth2.client.userAuthorizationUri=https://github.com/login/oauth/authorize
security.oauth2.client.clientAuthenticationScheme=form
security.oauth2.resource.user-info-uri=https://api.github.com/user
security.oauth2.resource.prefer-token-info=true

spring.jackson.serialization.indent_output=true
```

8. If you don't have your own mongodb uri, you should do the following in order to work on GitPals on your PC:
If you don't have mongodb installed on your pc, download it **[here](https://docs.mongodb.com/manual/installation/#mongodb-community-edition-installation-tutorials)**
If it is installed, do the following - using your command prompt type this command:
`mongod --dbpath=PATH`, where `PATH` is any path on your PC where you want the db to be located
for instance, I use `mongod --dbpath=D:\database`

Finally, you can start the app with the main file `src/main/java/com/moople/gitpals/MainApplication/MainApplication.java` and open `localhost:/PORT` in your browser, where `PORT`is what you specified in `application.properties` and `oAuth page on GitHub`

Executing file - GitPals/src/main/java/com/moople/gitpals/MainApplication.java

Service folder contains classes that act as a logic part of the project. Service classes manipulate with the database and user's input, therefore, services execute such operations as publishing your project, writing comments, filling information about yourself in the dashboard, searching, etc. Both Web version and API use services to access the database.

Controller folder contains files that connects user's requests with the service files. For instance, user sends a request to get a list of projects with specific requirement (like C++ or Java), therefore, controller class will request service class to give the user that information. Again, service files do all the heavy business, controller simply tells service what exactly the user wants.

Model folder contains files that have information about each object (document schemas), like User, Project, Comment, Notification, etc. Each of those files describe themselves (like User class has fields like username, list of created projects and so on. Same procedure is true for each class located in this folder)