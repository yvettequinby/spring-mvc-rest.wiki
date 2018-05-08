# Overview
This project is a demo application for REST API services using Spring Boot and Spring MVC. The tech stack is:

* Java 8
* Spring Boot 2
* Spring 5
* Spring MVC
* Spring Data (JPA)
* Hibernate
* H2 Database
* Mapstruct
* Jackson / JSON
* Tomcat (embedded spring boot server)
* Lombok
* JUnit
* Mockito
* Swagger

# Requirements
* Maven
* Java 8

# How To Run
As a maven project, you simply need to execute the maven goal spring-boot:run, then navigate to localhost:8080 in your web browser.

If using an IDE, it is helpful to install plugins that support [Project Lombok](https://projectlombok.org/setup/overview),  [Spring Boot](https://spring.io/tools) and [Mapstruct](http://mapstruct.org/documentation/ide-support/). 

Mapstruct compiles generated classes at runtime. This can sometimes cause issues in an IDE. If having trouble running test classes in the IDE, do a compile first.

# How To Access REST API

Full Swagger documentation of the API can be accessed via a browser at http://localhost:8080/swagger-ui.html or (code readable) at http://localhost:8080/v2/api-docs.

[Postman](https://www.getpostman.com/) is a handy tool for testing REST APIs. Some examples of API calls are below.

GET http://localhost:8080/api/v1/customers

GET http://localhost:8080/api/v1/customers/1

POST http://localhost:8080/api/v1/customers
`{"firstName":"John","lastName":"Lennon"}`

PUT http://localhost:8080/api/v1/customers
`{"id":"1", "firstName":"Yoko","lastName":"Ono"}`

PATCH http://localhost:8080/api/v1/customers
`{"id":"1", "firstName":"Toko"}`

DELETE http://localhost:8080/api/v1/customers/1


