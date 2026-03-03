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

<img width="1536" height="1024" alt="ChatGPT Image Mar 3, 2026, 02_00_28 PM" src="https://github.com/user-attachments/assets/996e1767-4e11-4bbf-84ef-23c2e884be11" />
<img width="1011" height="623" alt="image" src="https://github.com/user-attachments/assets/2c111a9b-60d4-46b0-98fc-aa82276535ee" />



# Flowchart

