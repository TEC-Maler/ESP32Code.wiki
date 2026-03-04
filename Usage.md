# UseCase
* A UseCase diagram is used to show how the different "actors" interact with the project in the form of the users, database etc.   
* It gives a visual representation of how the program pars interact with eachother aswell.
---
<img width="739" height="571" alt="Måler UseCase drawio" src="https://github.com/user-attachments/assets/85391906-5f74-4844-84ab-44403e801d0e" />  

# ER-Diagram
* An ER-Diagram shows how the database is structured and how the different tables relate to eachother.
<img width="1011" height="623" alt="image" src="https://github.com/user-attachments/assets/2c111a9b-60d4-46b0-98fc-aa82276535ee" />

## 📊 Database Structure Overview

<details>
<summary><strong>👤 Users</strong></summary>

### Purpose

Stores all system users.

### Primary Key

* `UserId`

### Attributes

* `FirstName`
* `LastName`
* `Email` (**UNIQUE**)
* `PasswordHash` (encrypted password)
* `Role` (newUser | regularUser | Admin)

### Constraints & Notes

* `Email` must be unique.
* `PasswordHash` should store a salted hash (never plaintext).
* `Role` can be:

  * ENUM constraint, or
  * Separate `Roles` table if scalability is needed.
* No direct relationships to other tables (unless extended later).

</details>

---

<details>
<summary><strong>🏢 Buildings</strong></summary>

### Purpose

Represents physical buildings.

### Primary Key

* `BuildingId`

### Attributes

* `Address`

### Relationships

* **1 : N → Rooms**

  * One building can contain multiple rooms.
  * Each room belongs to exactly one building.

### Notes

* Keep `Address` atomic (street, postal code, city separated if needed).
* Can be extended with:

  * BuildingName
  * CreatedDate
  * OwnerId (FK to Users)

</details>

---

<details>
<summary><strong>🚪 Rooms</strong></summary>

### Purpose

Represents rooms located inside buildings.

### Primary Key

* `RoomId`

### Foreign Keys

* `BuildingId` → Buildings

### Relationships

* **N : 1 → Buildings**
* **1 : N → Devices**
* **1 : N → PlantMonitors**

### Notes

* A room must belong to one building.
* Room could optionally include:

  * RoomName
  * FloorNumber
  * Size

</details>

---

<details>
<summary><strong>📡 Devices</strong></summary>

### Purpose

Represents environmental sensor devices placed in rooms.

### Primary Key

* `DeviceId`

### Foreign Keys

* `RoomId` → Rooms

### Relationships

* **N : 1 → Rooms**
* **1 : N → DeviceMeasurements**

### Notes

* Each device belongs to exactly one room.
* Device metadata could be added:

  * SerialNumber
  * InstallationDate
  * Status (Active/Inactive)

</details>

---

<details>
<summary><strong>📊 DeviceMeasurements</strong></summary>

### Purpose

Stores historical environmental measurements recorded by devices.

### Primary Key

* `MeasurementId`

### Foreign Keys

* `DeviceId` → Devices

### Attributes

* `Temperature`
* `Humidity`
* `Co2`
* `TimeOfMeasurement`

### Relationships

* **N : 1 → Devices**

  * Many measurements per device.

### Notes

* Allows full historical tracking.
* Should index:

  * `DeviceId`
  * `TimeOfMeasurement`
* Consider constraints on valid value ranges (e.g., Temperature ≥ -50).

</details>

---

<details>
<summary><strong>🌱 PlantMonitors</strong></summary>

### Purpose

Represents plant water-level monitoring devices placed in rooms.

### Primary Key

* `MonitorId`

### Foreign Keys

* `RoomId` → Rooms

### Attributes

* `WaterLevel` (0 | 25 | 50 | 75 | 100)

### Relationships

* **N : 1 → Rooms**

  * Many plant monitors per room.

### Notes

* `WaterLevel` should use:

  * CHECK constraint, or
  * ENUM type.
* `BuildingId` is intentionally NOT included
  (it can be derived via Room → Building).

</details>

---

# 🔗 Relationship Summary

* **Building 1 → N Rooms**
* **Room 1 → N Devices**
* **Device 1 → N DeviceMeasurements**
* **Room 1 → N PlantMonitors**

# Flowchart
<img width="862" height="342" alt="Project App" src="https://github.com/user-attachments/assets/0ecd371c-9639-41eb-98d2-0e5ce689204f" />

# potential design
<img width="1061" height="751" alt="Markup" src="https://github.com/user-attachments/assets/c885b2f4-a9be-48a9-96a0-ec4337a0483c" />



