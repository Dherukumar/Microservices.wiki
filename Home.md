**#Components of microservice**
1. Discovery server
2. Discovery client
3. API Gateway
4. Config server

**#Discovery server**
* Step 1.Create a Spring boot application using Spring boot Initializer 
* Step 2.Add Netflix Eureka server and Spring cloud dependency in application
* Step 3.Annotate the Springboot main class as @EnableEurekaServer
* Step 4.Edit Application.properties file with the mentioned below properties 
    server.port=8761
    spring.application.name=discovery-service
    eureka.client.fetchRegistry=false
    eureka.client.register-with-eureka=false.

