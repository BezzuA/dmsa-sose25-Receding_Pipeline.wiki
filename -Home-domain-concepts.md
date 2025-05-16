### Description of the domain concepts (domain model)

![SIS - Park and Charge Platform - t](https://github.com/user-attachments/assets/96a8c94d-9034-4e98-b170-9bf3e5ee4fc8)

#### 1. User Management Context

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

#### 2. Booking Context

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

#### 3. Payment Context

**Entities**:
- `Payment`: Represents financial transactions tied to bookings.
- `User` and `Booking` (references): Contextual data for traceability.

**Responsibilities**:
- Handles initiation, confirmation, and refund of payments.
- Stores payment history and status.

**Integration**:
- Exposes an **Open Host Service (OHS)** interface consumed by Booking.
- Read-only access by Statistics via **ACL**.

#### 4. Charging Context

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

#### 5. Statistic Context

**Entities**:
- Aggregates views of `ChargingStation` usage and `Payment` summaries.

**Responsibilities**:
- Produces reports such as "How often was station X booked?" or "Total revenue earned".
- Designed for read-only use (CQRS-style separation).

**Integration**:
- Uses **Anticorruption Layer (ACL)** to safely pull and transform data from Booking, Charging, and Payment.
- Shares analytical outputs but doesn't influence other contexts.

![SIS - Park and Charge Platform - Context mapping](https://github.com/user-attachments/assets/ae692fb0-b9fa-4cd7-8f12-9b364e3a06e3)