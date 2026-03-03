# UseCase
<img width="739" height="571" alt="Måler UseCase drawio" src="https://github.com/user-attachments/assets/85391906-5f74-4844-84ab-44403e801d0e" />

# ER-Diagram
### Table 1: Users
#### UserId(PK, Unqiue) FirstName, LastName, Email, Password(encrypted), Role(newUser, regularUser or Admin).
### Table 2: Rooms
#### RoomId(PK, Unique), BuildingId(FK), DeviceId(FK, can be empty).
### Table 3: Devices
#### DeviceId(PK, Unique), Temperature, Humidity, Co2, TimeOfMeasurement.
### Table 4: Buildings
#### BuildingId(PK, Unique), Address.
### Table 5: PlantMonitors
#### MonitorId(PK, Unique), BuildingId(FK), RoomId(FK), WaterLevel(0/25/50/75/100).

Rooms->Devices is one-to-many  
Rooms->PlantMonitors is one-to-many  
Buildings->Rooms is one-to-many  

<img width="1011" height="623" alt="image" src="https://github.com/user-attachments/assets/2c111a9b-60d4-46b0-98fc-aa82276535ee" />

<details> <summary><strong>👤 Users</strong></summary>  

## Purpose
### Stores all system users.

* Primary Key: UserId  
### Attributes  
* FirstName  
* LastName  
* Email (UNIQUE)  
* PasswordHash (encrypted password)  
* Role (newUser | regularUser | Admin)  

### Constraints & Notes

* Email must be unique.
* PasswordHash should store a salted hash (never plaintext).
* Role can be:
  * ENUM constraint, or Separate Roles table if scalability is needed.
  * No direct relationships to other tables (unless extended later).

</details>

# Flowchart

