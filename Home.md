# Shortener

The Shortener is a service that stores short links associated with long links.

## Start from compiled file 

To start app from compiled file: 
1. [Download](https://drive.google.com/open?id=0B2iSjXb7l6Evc3pjY1VEaXd2YlU) compiled file 
2. java -jar shortener-0.0.2.jar

## To start from code: 
1. Clone repository:
```
    git clone https://github.com/PlatonovLex/shortener.git
```
2. Move to the "shortner" directory
``` 
    cd shortener/
```
3. Start maven build 
```
    sh mvnw package
```
If the assembly is successful, you will see:
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
4. Move to the target directory
```
    cd target/
```
5. Start application with java
```
java -jar shortener-0.0.2.jar
```
If app start successfully you will see:
```
[2017-08-20 19:04:35.453] [INFO ] org.springframework.boot.context.embedded.tomcat.TomcatEmbeddedServletContainer:start(201): Tomcat started on port(s): 8080 (http)
[2017-08-20 19:04:35.467] [INFO ] ru.platonov.shortener.ShortenerApplication:logStarted(57): Started ShortenerApplication in 30.297 seconds (JVM running for 33.24)
```

## Application usage 

1. Open http://localhost:8080/ in your web browser
If you saw the Swagger documentation page, then you did it right   

![StartPage](https://github.com/PlatonovLex/wikkiResources/blob/master/start.png)
2. You can register account with the Swagger-ui, or with your rest-client

![Create Account](https://github.com/PlatonovLex/wikkiResources/blob/master/account.png)

To open a request form you should click on the figure 1. Next, if you want to select default request model, then you should click on figure 2. And finally click "try it out!" to send request.

3. Register link

![Register link](https://github.com/PlatonovLex/wikkiResources/blob/master/register.png)

In order to take advantage of the functionality to add links and statistics, you must authorize. Click on the icon (figure 1). Next, enter the data from item 1 into the form. After that you can continue to use.

After registering the link, you will get short

To use a short link, just copy it into your browser's address bar.

4. Statistic

![Statistic](https://github.com/PlatonovLex/wikkiResources/blob/master/statistic.png)

You can brows only your own statistic

## Used technologies
* program language - java 8
* server - embedded tomcat 
* framworks: 
* spring: MVC, boot, test, security, jpa. 
* Validation: hibernate-validator
* ORM: hibernate 
* DB: h2
* Log: log4j over slf4j 
* testing: testNg
* documentation: swagger
* project management: Maven 
* IDE: idea 