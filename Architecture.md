## Microservices per Bounded Context

### Microservices

| Microservice         | Bounded Context    | Description                                                                 |
|----------------------|--------------------|-----------------------------------------------------------------------------|
| `user-service`       | User Management    | Handles registration, authentication, and role management.                 |
| `charging-service`   | Charging           | Manages the lifecycle of charging stations and offerings.                  |
| `booking-service`    | Booking            | Coordinates the booking of stations, status updates, and validations.      |
| `payment-service`    | Payment            | Processes payments for booked sessions. Supports confirmation and refunds. |
| `statistic-service`  | Statistic          | Aggregates data from bookings, payments, and stations for reporting.       |


### Inter-Service Integration
Integration was planned using the following Spring Cloud patterns:

- **Service Discovery**: via **Eureka Server**
- **Central Configuration**: via **Spring Cloud Config**
- **Circuit Breaker**: via **Resilience4j**