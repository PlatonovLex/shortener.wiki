# Shortener

The Shortener is a service that stores short links associated with long links.

## Start from compiled file 

To start app from compiled file: 
1. [Download](https://drive.google.com/open?id=0B2iSjXb7l6Eval9jSmFRM1QzSUE) compiled file 
2. java -jar shortener-0.0.1.jar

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
java -jar shortener-0.0.1.jar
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
3. You shou
