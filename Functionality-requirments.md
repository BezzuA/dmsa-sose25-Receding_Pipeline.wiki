## Requirements
### User and Account Management

#### FR-001: User Registration

- **Unique Identifier**: FR-001
- **Name of the Requirement**: User Registration
- **Short Description**:
   The system must allow new users to create an account by providing necessary personal and contact information (e.g., name, email address, password).
- **Priority**: High
- **Actors/Roles**: Prospective users (car owners, charging station owners)

#### FR-002: User Profile Management

- **Unique Identifier**: FR-002
- **Name of the Requirement**: User Profile Management
- **Short Description**:
   Users must be able to view and update their personal information, including contact details, password, and any preferences related to charging station usage.
- **Priority**: Medium
- **Actors/Roles**: Registered users

#### FR-003: Secure Authentication and Authorization

- **Unique Identifier**: FR-003
- **Name of the Requirement**: Secure Authentication and Authorization
- **Short Description**:
   The platform ensures that only authenticated users can access features. Role-based access control (e.g., Admin, Owner, General User) must be enforced to limit or grant system functionalities.
- **Priority**: High
- **Actors/Roles**: All registered users, system administrators

#### FR-004: Notification Management

- **Unique Identifier**: FR-004
- **Name of the Requirement**: Notification Management
- **Short Description**:
   The system sends notifications (email or in-platform messages) for key events such as successful registration, password changes, and other important account-related updates.
- **Priority**: Low (could be higher depending on messaging requirements)
- **Actors/Roles**: All registered users

### Charging Station Lifecycle

#### FR-005: Charging Station Registration & Maintenance

- **Unique Identifier**: FR-005
- **Name of the Requirement**: Charging Station Registration & Maintenance
- **Short Description**:
   Owners can register new charging stations with essential information (e.g., location, technical specs, capacity) and can modify or delete these stations.
- **Priority**: High
- **Actors/Roles**: Charging station owners

#### FR-006: Charging Station Status Monitoring

- **Unique Identifier**: FR-006
- **Name of the Requirement**: Charging Station Status Monitoring
- **Short Description**:
   The system must display the real-time status (in use / available) of charging stations to their respective owners.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners

#### FR-007: Charging Station Offering (Time & Price)

- **Unique Identifier**: FR-007
- **Name of the Requirement**: Charging Station Offering (Time & Price)
- **Short Description**:
   Charging station owners can offer a station for specified time intervals and set a fixed price for usage during those intervals, making the station bookable by other users.
- **Priority**: High
- **Actors/Roles**: Charging station owners

#### FR-008: Charging Station Technical Specifications

- **Unique Identifier**: FR-008
- **Name of the Requirement**: Charging Station Technical Specifications
- **Short Description**:
   Owners must be able to add or update technical information such as power rating (kW), connector type, or supported vehicle models, which can help users make informed decisions when searching.
- **Priority**: Low
- **Actors/Roles**: Charging station owners

### Search and Booking Process

#### FR-009: Search for Available Charging Stations

- **Unique Identifier**: FR-009
- **Name of the Requirement**: Search for Available Charging Stations
- **Short Description**:
   Users can search for charging stations based on location, time interval, and optional filters such as price range or connector type.
- **Priority**: High
- **Actors/Roles**: All registered users (car owners)

#### FR-010: Display Free Charging Stations on a Map

- **Unique Identifier**: FR-010
- **Name of the Requirement**: Display Free Charging Stations on a Map
- **Short Description**:
   The platform provides a map-based view, showing stations that are currently free or are available within a user-selected time window.
- **Priority**: Medium
- **Actors/Roles**: All registered users

#### FR-011: Timeslot Conflict Management

- **Unique Identifier**: FR-011
- **Name of the Requirement**: Timeslot Conflict Management
- **Short Description**:
   When an owner offers a station or a user attempts to book, the system must detect and prevent overlapping time intervals for the same station.
- **Priority**: High
- **Actors/Roles**: Charging station owners, booking users

#### FR-012: Book Charging Station

- **Unique Identifier**: FR-012
- **Name of the Requirement**: Book Charging Station
- **Short Description**:
   Users can reserve a station for a chosen time interval if it is free. Once booked, that timeslot becomes unavailable to all other users.
- **Priority**: High
- **Actors/Roles**: All registered users (car owners)

#### FR-013: Booking Confirmation and Notifications

- **Unique Identifier**: FR-013
- **Name of the Requirement**: Booking Confirmation and Notifications
- **Short Description**:
   After a successful booking, both the owner and the user must receive a confirmation. Any changes or cancellations must also trigger notifications to the relevant parties.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners, booking users

#### FR-014: Booking History and Review

- **Unique Identifier**: FR-014
- **Name of the Requirement**: Booking History and Review
- **Short Description**:
   The system keeps a record of all past bookings for each user and charging station. Users and owners can view and review their booking history for reference or dispute resolution.
- **Priority**: Medium
- **Actors/Roles**: All registered users

### Charging Process and Post-Usage

#### FR-015: Start & End of Charging Session

- **Unique Identifier**: FR-015
- **Name of the Requirement**: Start & End of Charging Session
- **Short Description**:
   The platform (or connected device) must allow the user to initiate and end the charging session within the booked time. Status should automatically update to “in use” or “free.”
- **Priority**: Medium
- **Actors/Roles**: Booking users, charging station owners

#### FR-016: Cancel Ongoing Charging Process

- **Unique Identifier**: FR-016
- **Name of the Requirement**: Cancel Ongoing Charging Process
- **Short Description**:
   The system permits either the station owner or the user currently charging to cancel a charging session in progress, subject to any applicable policies (e.g., penalties).
- **Priority**: Medium
- **Actors/Roles**: Booking user, charging station owners

#### FR-017: Usage Statistics for Owners

- **Unique Identifier**: FR-017
- **Name of the Requirement**: Usage Statistics for Owners
- **Short Description**:
   The platform provides statistics showing how often each station was booked, revenue generated, and other usage metrics. Owners can use these insights to optimize pricing and availability.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners

### Payment and Settlement (Optional Extension)

#### FR-018: Payment Calculation and Confirmation

- **Unique Identifier**: FR-018
- **Name of the Requirement**: Payment Calculation and Confirmation
- **Short Description**:
   The system must calculate the cost of a booking based on the offered price and time duration, then provide a payment summary to the user before final confirmation.
- **Priority**: Medium
- **Actors/Roles**: Booking user, charging station owners

#### FR-019: Transaction and Settlement Tracking

- **Unique Identifier**: FR-019
- **Name of the Requirement**: Transaction and Settlement Tracking
- **Short Description**:
   The system should keep records of all completed transactions for auditing, potential refunds, and financial reconciliation. Owners can see their revenue while users can see their expenses.
- **Priority**: Medium
- **Actors/Roles**: Charging station owners, booking users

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




