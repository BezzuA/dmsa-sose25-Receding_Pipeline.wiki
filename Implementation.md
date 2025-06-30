## Technologies

| Technology            | Purpose                                                                                      | Rationale for Use                                                                 |
|------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Java 21**            | Primary programming language for implementing business logic.                               | Ensures modern language features and compatibility with Spring Boot 3+.            |
| **Spring Boot**        | Framework for building microservices.                                                       | Provides rapid setup, dependency injection, REST API support, and service layering. |
| **Spring Web (MVC)**   | Enables creation of RESTful web services.                                                   | Essential for exposing microservice endpoints in a clean, testable way.            |
| **Spring Data JPA**    | ORM for database operations.                                                                | Simplifies repository-layer implementation using annotations and queries.           |
| **H2 / PostgreSQL**    | Databases for development and production.                                                   | Lightweight H2 used for dev/testing; PostgreSQL planned for production readiness.   |
| **Spring Cloud Config**| Centralized configuration management.                                                       | Allows consistent configuration across microservices.                               |
| **Eureka Server**      | Service discovery for microservices.                                                        | Facilitates dynamic resolution of service endpoints.                               |
| **Resilience4j**       | Implements circuit breakers.                                                                | Improves system fault tolerance during service outages.                             |
| **Lombok**             | Reduces boilerplate code (getters/setters, constructors).                                  | Enhances readability and maintainability.                                           |
| **Docker**             | Containerizes each microservice.                                                            | Ensures consistent deployment and portability across environments.                  |
| **Postman** / **Swagger UI** | API testing and documentation.                                                      | Used for manual validation and demonstration of endpoints.                          |

## Solution Architecture

The Park and Charge Platform is designed as a microservice-based system using Domain-Driven Design (DDD) and follows a bounded context structure. Each context is isolated into a service with its own models, logic, and database schema.

### Services
| Microservice         | Domain Responsibility                |
|----------------------|---------------------------------------|
| `user-service`       | Manages user accounts and roles       |
| `charging-service`   | Manages charging station lifecycle    |
| `booking-service`    | Handles station bookings              |
| `payment-service`    | Manages payments and refunds          |
| `statistic-service`  | Generates usage and revenue reports   |