# UseCase
<img width="739" height="571" alt="Måler UseCase drawio" src="https://github.com/user-attachments/assets/85391906-5f74-4844-84ab-44403e801d0e" />

1️⃣ Users

Stores system users.

Primary Key: UserId

Attributes:

FirstName

LastName

Email (UNIQUE)

PasswordHash (encrypted password)

Role (newUser, regularUser, Admin)

Notes:

Email should be unique.

Password should be stored as a hash (not plaintext).

Role can be ENUM or separate Role table if system grows.

2️⃣ Buildings

Stores physical buildings.

Primary Key: BuildingId

Attributes:

Address

Relationship:

One Building → Many Rooms

3️⃣ Rooms

Represents rooms inside buildings.

Primary Key: RoomId
Foreign Key: BuildingId → Buildings

Relationships:

One Room → Many Devices

One Room → Many PlantMonitors

Each Room belongs to exactly one Building

4️⃣ Devices

Represents physical sensor devices located in rooms.

Primary Key: DeviceId
Foreign Key: RoomId → Rooms

Relationships:

One Device → Many DeviceMeasurements

Each Device belongs to exactly one Room

5️⃣ DeviceMeasurements

Stores historical environmental readings from devices.

Primary Key: MeasurementId
Foreign Key: DeviceId → Devices

Attributes:

Temperature

Humidity

Co2

TimeOfMeasurement

Relationship:

Many Measurements per Device

Why separate table?
This allows:

Historical tracking

No overwriting old measurements

Proper normalization

6️⃣ PlantMonitors

Represents plant water monitoring devices in rooms.

Primary Key: MonitorId
Foreign Key: RoomId → Rooms

Attributes:

WaterLevel (0, 25, 50, 75, 100)

Relationship:

One Room → Many PlantMonitors

Note: BuildingId was removed to avoid redundancy (it can be derived through Room). 

<img width="1011" height="623" alt="image" src="https://github.com/user-attachments/assets/2c111a9b-60d4-46b0-98fc-aa82276535ee" />


# Flowchart

