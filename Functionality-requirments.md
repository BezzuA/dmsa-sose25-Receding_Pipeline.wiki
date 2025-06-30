## Requirements
### User and Account Management

#### FR-001: User Registration

- **Unique Identifier**: FR-001
- **Name of the Requirement**: User Registration
- **Short Description**:  
  The system must allow new users to create an account by providing necessary personal and contact information (e.g., name, email address, password).
- **Priority**: High
- **Actors/Roles**: Prospective users (car owners, charging station owners)

#### FR-002: Charging Station Management

- **Unique Identifier**: FR-002
- **Name of the Requirement**: Charging Station Management
- **Short Description**:  
  Users can create, edit, view, and delete their private charging stations within the platform.
- **Priority**: High
- **Actors/Roles**: Charging station owners

#### FR-003: Offer Charging Station

- **Unique Identifier**: FR-003
- **Name of the Requirement**: Offer Charging Station
- **Short Description**:  
  Charging station owners can offer their stations for use during a freely selectable time period and price.
- **Priority**: High
- **Actors/Roles**: Charging station owners

#### FR-004: Search for Available Stations

- **Unique Identifier**: FR-004
- **Name of the Requirement**: Search for Available Stations
- **Short Description**:  
  Car owners can search for available charging stations based on a selected time interval and view the results on a map.
- **Priority**: High
- **Actors/Roles**: Car owners

#### FR-005: Book Charging Station

- **Unique Identifier**: FR-005
- **Name of the Requirement**: Book Charging Station
- **Short Description**:  
  Users can book a free charging station within a specified time window at the listed price. Booked slots become unavailable to others.
- **Priority**: High
- **Actors/Roles**: Car owners

#### FR-006: View Booking Statistics

- **Unique Identifier**: FR-006
- **Name of the Requirement**: View Booking Statistics
- **Short Description**:  
  Owners can view reports showing how often each of their charging stations was booked and at what price.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners

#### FR-007: Cancel Charging Process

- **Unique Identifier**: FR-007
- **Name of the Requirement**: Cancel Charging Process
- **Short Description**:  
  Charging station owners must be able to cancel a charging process currently in progress.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners

#### FR-008: Payment Handling

- **Unique Identifier**: FR-008
- **Name of the Requirement**: Payment Handling
- **Short Description**:  
  The system must process payments for booking confirmations and handle refunds if necessary.
- **Priority**: High
- **Actors/Roles**: Car owners, charging station owners

#### FR-009: Authentication

- **Unique Identifier**: FR-009
- **Name of the Requirement**: Authentication
- **Short Description**:  
  The platform must authenticate users during login using credentials provided during registration.
- **Priority**: High
- **Actors/Roles**: All users

#### FR-010: Display Charging Stations on Map

- **Unique Identifier**: FR-010
- **Name of the Requirement**: Display Charging Stations on Map
- **Short Description**:  
  The platform must visually display all available charging stations on a map interface.
- **Priority**: Medium
- **Actors/Roles**: Car owners

## Class diagram
![Updated_Class_Diagram](https://github.com/user-attachments/assets/ee91a042-9f95-4e59-8b89-87375bd3c7a4)

#### User

* **Attributes**:

  * `userId`: UUID
  * `name`, `email`, `password`: Authentication info
* **Enum**: `Role { OWNER, CAR_USER }`
* **Relationships**:

  * `1..*` Users can **own multiple Charging Stations**
  * `1..*` Users can **make multiple Bookings**

#### Charging (Station)

* **Attributes**:

  * `stationId`: UUID
  * `name`, `ownerId`, `pricePerMinute`, `latitude`, `longitude`, `availableFrom`, `availableUntil`
* **Relationships**:

  * Each station is **owned by one User** (`ownerId`)
  * A station can have **many Bookings** over time

#### Booking

* **Attributes**:

  * `bookingId`: UUID
  * `userId`: UUID
  * `stationId`: UUID
  * `startTime`, `endTime`, `totalPrice`
* **Relationships**:

  * Each Booking is **linked to one User** (`userId`)
  * Each Booking is for **one Charging Station** (`stationId`)


## Domain-Driven Design

### **Bounded context**
![SIS - Park and Charge Platform - Copy of Bounded context v2(1)](https://github.com/user-attachments/assets/a32284a1-1410-492d-85d0-b86adb2bde45)

### 1. User Management Context

**Entities**:
- `User`: Identifies a platform participant.
- `Role`: Defines the permissions and access levels of users.
- `Notification`: Manages messages sent to users (e.g., confirmation, password reset).

**Responsibilities**:
- Handles user registration, authentication, and profile updates.
- Manages user roles and their permissions.
- Sends and tracks system notifications.

**Notes**:
- Acts as an upstream supplier to Booking and Notification systems.
- Tightly coupled with Notification via **Partnership (SK)** in the context map.

### 2. Booking Context

**Entities**:
- `Booking`: Represents a reservation for a charging station.
- `User` (reference): For customer identity in booking actions.

**Responsibilities**:
- Manages the booking lifecycle (reserve, cancel, complete).
- Ensures a station is locked during a booked time slot.

**Integration**:
- Depends on Charging (for availability), Payment (for fees), and User Management (for user data).
- Acts as a **Customer (CUS)** to User Management and Charging.
- Conforms (**CF**) to Payment’s public API.

### 3. Payment Context

**Entities**:
- `Payment`: Represents financial transactions tied to bookings.
- `User` and `Booking` (references): Contextual data for traceability.

**Responsibilities**:
- Handles initiation, confirmation, and refund of payments.
- Stores payment history and status.

**Integration**:
- Exposes an **Open Host Service (OHS)** interface consumed by Booking.
- Read-only access by Statistics via **ACL**.

### 4. Charging Context

**Entities**:
- `ChargingStation`: Represents a real-world EV station.
- `StationOffering`: Defines available time slots and pricing.
- `User` (reference): Owner of the station.

**Responsibilities**:
- Allows station registration and offering creation.
- Provides availability search to Booking.

**Integration**:
- Acts as a **Supplier (SUP)** to Booking and Statistics.
- Booking is a **Customer (CUS)** of Charging.

### 5. Statistic Context

**Entities**:
- Aggregates views of `ChargingStation` usage and `Payment` summaries.

**Responsibilities**:
- Produces reports such as "How often was station X booked?" or "Total revenue earned".
- Designed for read-only use (CQRS-style separation).

**Integration**:
- Uses **Anticorruption Layer (ACL)** to safely pull and transform data from Booking, Charging, and Payment.
- Shares analytical outputs but doesn't influence other contexts.


### Context mapping
---
![SIS - Park and Charge Platform - Context mapping(1)](https://github.com/user-attachments/assets/2b68886e-a9f8-4b18-972d-05f1cf8b101b)

| Source         | Target         | Pattern |
|----------------|----------------|---------|
| Booking        | User Management| CUS     |
| Booking        | Charging       | CUS     |
| Booking        | Payment        | CF      |
| Payment        | Booking        | OHS     |
| User Management| Booking        | SUP     |
| Charging       | Booking        | SUP     |
| Charging       | Statistic      | ACL     |
| Payment        | Statistic      | ACL     |
| Booking        | Statistic      | ACL     |


## Tactical Design
![SIS_case-study](https://github.com/user-attachments/assets/1762f124-3f59-4054-a02d-e28866a2554a)

### User Management
| Component              | Elements / Notes                                 |
|------------------------|--------------------------------------------------|
| **Entities**           | User, Role                                       |
| **Value Objects**      | Password, EmailAddress                           |
| **Aggregate Root**     | User                                             |
| **References**         | Role                                             |
| **Services**           | UserRegistrationService (create, validate, update) <br> AuthenticationService |
| **Repositories**       | UserRepository (CRUD) <br> RoleRepository (lookup by ID) |

### Booking
| Component              | Elements / Notes                                 |
|------------------------|--------------------------------------------------|
| **Entities**           | Booking                                          |
| **Value Objects**      | BookingDateTime, BookingStatus                   |
| **Aggregate Root**     | Booking                                          |
| **References**         | User, ChargingStation                            |
| **Services**           | BookingService (create, validate, coordinate with Charging & Payment) |
| **Repositories**       | BookingRepository (save/load by userId)          |

#### Payment
| Component              | Elements / Notes                                 |
|------------------------|--------------------------------------------------|
| **Entities**           | Payment                                          |
| **Value Objects**      | Money (Amount, Currency), PaymentStatus (enum)   |
| **Aggregate Root**     | Payment                                          |
| **References**         | User, Booking                                    |
| **Services**           | PaymentService (initiate, confirm, refund)       |
| **Repositories**       | PaymentRepository                                |

### Charging
| Component              | Elements / Notes                                 |
|------------------------|--------------------------------------------------|
| **Entities**           | ChargingStation, StationOffering                 |
| **Value Objects**      | Location (latitude, longitude), PowerRating, ConnectorType, availableFrom/Until |
| **Aggregate Root**     | ChargingStation                                  |
| **References**         | User                                             |
| **Services**           | StationManagementService (register, update, remove) <br> OfferingService (create, update, cancel) |
| **Repositories**       | ChargingStationRepository, StationOfferingRepository |

### Statistic
| Component              | Elements / Notes                                 |
|------------------------|--------------------------------------------------|
| **Entities**           | Statistic                                        |
| **Value Objects**      | -                                                |
| **Aggregate Root**     | Statistic                                        |
| **References**         | ChargingStation, Booking, Payment                |
| **Services**           | StatisticService (generate reports, usage stats) |
| **Repositories**       | StatisticRepository                              |


## Domain Exploration

![image](https://github.com/user-attachments/assets/b628baa2-0040-4a0f-ac2a-240fdf9c0197)
![image](https://github.com/user-attachments/assets/a753192b-ab3f-47c1-895c-e845de0f96cd)
![image](https://github.com/user-attachments/assets/de9d646e-1b1d-4da5-a880-6d0b170ae6c8)
![image](https://github.com/user-attachments/assets/a7de8840-ddc4-487a-a771-72664f146e59)
![image](https://github.com/user-attachments/assets/f4a0e5e9-58c5-4b63-b3ac-f07d6a94894c)




