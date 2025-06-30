# Park and Charge Platform

## Summary

The *Park and Charge Platform* is a smart city application scenario designed to connect electric car owners with private charging station providers. Users can register, offer their stations for rent, search for available slots, and book charging sessions. The system ensures exclusive bookings, real-time availability, and visibility of station locations on a map. It is built using a microservice architecture grounded in Domain-Driven Design (DDD), and incorporates architectural patterns like service discovery, central configuration, and circuit breaking.

**Key Patterns Used**:
- Microservices
- Domain-Driven Design (DDD)
- RESTful APIs
- Service Discovery
- Circuit Breaker
- Centralized Configuration

**Main Technologies**: Java 21, Spring Boot, Spring MVC, Spring Data JPA, Spring Cloud Config, Eureka, Resilience4j, Docker, H2/PostgreSQL.

---

## Application Scenario Description

The application supports a *Park and Charge* use case in a smart mobility context. The main goal is to allow users to offer and book private EV charging stations through a centralized digital platform. The platform handles account management, charging station availability, bookings, payment handling, and statistical reporting.

Core Functionalities:
- User registration and authentication
- Charging station creation, offering, and cancellation
- Booking with time and pricing management
- Payment processing and refund capability
- Usage statistics and visual station location mapping

## Tools and Technologies Used

| Technology              | Purpose                                                        |
|--------------------------|----------------------------------------------------------------|
| **Java 21**              | Backend programming language                                   |
| **Spring Boot**          | Microservice framework                                         |
| **Spring MVC**           | RESTful web service creation                                   |
| **Spring Data JPA**      | ORM and data persistence                                       |
| **H2 / PostgreSQL**      | In-memory database for testing / relational DB for production  |
| **Spring Cloud Config**  | Centralized configuration service                              |
| **Eureka Server**        | Service discovery and registration                             |
| **Resilience4j**         | Circuit breaker for service resilience                         |
| **Lombok**               | Boilerplate code reduction                                     |
| **Docker**               | Containerization and service isolation                         |
| **Postman / Swagger**    | API testing and documentation                                  |

## Team members
- Yanal Al Halabi
- Konstantin Smirnov
- Anna Bezuhla
- Sarvar Abdurakhimov
- Averest Osman