# Shortener

The Shortener is a service that stores short links associated with long links.

1. Basic architecture
The service have two parts: configuration and user.

1.1. Configuration part
The configuration part is invoked using REST calls with JSON payload and is used for:
<p>
a) Opening of accounts<br>
b) Registration of URLs in the 'Shortener' service<br>
c) Displaying stats<br>

a) Opening of accounts
<table>
    <tr>
        <td>HTTP method</td>
        <td>POST</td>
    </tr>
    <tr>
    	<td>URI</td>
    	<td>/account</td>
    </tr>
    <tr>
    	<td>Request type</td>
    	<td>application/json</td>
    </tr>
    <tr>
    	<td>Request body</td>
    	<td>JSON object with the following parameters:   
    		<li>AccountId (String, mandatory)</li>
			Example: { AccountId : 'myAccountId'}
		</td>
    </tr>
    <tr>
    	<td>Reponse type</td>
    	<td>application/json</td>
    </tr>
    <tr>
    	<td>Reponse</td>
    	<td>We distinguish the successful from the unsuccessful registration. 
    		Unsuccessful registration occurs only if the concerned account ID already exists. The parameters are as follows:
  			<li>success: true | false</li>
  			<li>description: Description of status, for example: account with that
				ID already exists</li>
  			<li>password: Returns only if the account was successfully created.
				Automatically generated password length of 8 alphanumeric
				characters</li>
				Example {success: 'true', description: 'Your account is opened', password: 'xC345Fc0'}</td>
    </tr>
<table>

b) Registration of URLs
<table>
    <tr>
        <td>HTTP method</td>
        <td>POST</td>
    </tr>
    <tr>
    	<td>URI</td>
    	<td>/register</td>
    </tr>
    <tr>
    	<td>Request type</td>
    	<td>application/json</td>
    </tr>
    <tr>
    	<td>Request Headers</td>
    	<td>Authorization header with Basic authentication token</td>
    </tr>
    <tr>
    	<td>Request body</td>
    	<td>JSON object with the following parameters:   
    		<li>url (mandatory, url that needs shortening)</li>
    		<li>redirectType : 301 | 302 (not mandatory, default 302)</li>
			Example: {
				url: 'http://stackoverflow.com/questions/1567929/website-safe-data-
				access-architecture-question?rq=1', redirectType : 301
			}
		</td>
    </tr>
    <tr>
    	<td>Reponse type</td>
    	<td>application/json</td>
    </tr>
    <tr>
    	<td>Reponse</td>
    	<td>Response parameters in case of successful registration are as follows::
  			<li>shortUrl (shortened URL)</li>
				Example: { shortUrl: 'http://short.com/xYswlE'}
		</td>
    </tr>
<table>

c) Retrieval of statistics
<table>
    <tr>
        <td>HTTP method</td>
        <td>GET</td>
    </tr>
    <tr>
    	<td>URI</td>
    	<td>/statistic/{AccountId}</td>
    </tr>
    <tr>
    	<td>Request Headers</td>
    	<td>Set Authorization header and authenticate user</td>
    </tr>
    <tr>
    	<td>Reponse type</td>
    	<td>application/json</td>
    </tr>
    <tr>
    	<td>Reponse</td>
    	<td>The server responds with a JSON object, key:value map, where the key is the registered URL, and the value is the number of this URL redirects.. Example:
    		<br>{
				<br>'http://myweb.com/someverylongurl/thensomedirectory/: 10, 'http://myweb.com/someverylongurl2/thensomedirectory2/: 4, 'http://myweb.com/someverylongurl3/thensomedirectory3/: 91,
			<br>}
		</td>
    </tr>
<table>

1.2. Redirecting
<p>
Redirecting the client on the configured address with the configured http status.

## Start from compiled file 

To start app from compiled file: 
1. [Download](https://drive.google.com/open?id=0B2iSjXb7l6EvaW5EcWVXSEFBd3M) compiled file 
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