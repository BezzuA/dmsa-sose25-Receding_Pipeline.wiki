## Architecture design

![uml](https://github.com/user-attachments/assets/554a9402-dfb8-44d1-a4b1-881ad636ef9a)


- **Entity Relationships**:
  - A `User` owns multiple `ChargingStations`.
  - Each `ChargingStation` can create multiple `StationOfferings`.
  - `Users` can make `Bookings` for `StationOfferings`.
  - `Bookings` may trigger `Payments`.
  - `Users` receive system `Notifications`.
  - `Roles` are assigned to `Users`.

- **Entity Boundaries**:
  - DDD aggregates are designed to ensure transactional consistency within `Booking`, `Payment`, and `ChargingStation`.


### Component Diagram: Microservice Architecture

#### Microservices

| Microservice | Description | Entities |
|--------------|-------------|----------|
| **User Service** | Handles user registration, authentication, profile updates. | `User`, `Role` |
| **Station Service** | Manages charging station lifecycle and offerings. | `ChargingStation`, `StationOffering` |
| **Booking Service** | Enables searching, booking, and cancelling offerings. | `Booking` |
| **Payment Service** | Handles payment initiation, confirmation, and refunds. | `Payment` |
| **Notification Service** | Sends notifications triggered by system events. | `Notification`, `NotificationType` |


### Component Interaction

1. **Booking a Station**:
   - User queries available offerings via Station Service.
   - User books a slot via Booking Service.
   - Booking Service contacts Payment Service to process payment.
   - Upon success, Booking Service triggers Notification Service to confirm booking.

2. **Offering a Station**:
   - Station owner creates a station and defines offerings via Station Service.

3. **User Registration**:
   - User signs up through User Service.
   - Notification Service sends confirmation email.
