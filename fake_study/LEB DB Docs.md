# Database Schema Documentation

## Tables and Relationships

### 1. **`lab_type`**

This table stores the types of labs.

|Column|Type|Attributes|
|---|---|---|
|`TypeID`|`int`|Auto-increment, Primary Key|
|`TypeName`|`varchar(255)`|Not Null|

---

### 2. **`role`**

This table defines different roles for users.

|Column|Type|Attributes|
|---|---|---|
|`RoleID`|`int`|Auto-increment, Primary Key|
|`role`|`varchar(25)`|Not Null|

---

### 3. **`users`**

This table stores information about users, linking them to a specific role.

|Column|Type|Attributes|
|---|---|---|
|`UserID`|`int`|Auto-increment, Primary Key|
|`FirstName`|`varchar(25)`|Not Null|
|`LastName`|`varchar(25)`|Not Null|
|`Email`|`varchar(255)`|Unique, Not Null|
|`Phone`|`varchar(10)`|Not Null|
|`Password`|`varchar(255)`|Not Null|
|`RoleID`|`int`|Foreign Key (references `role.RoleID`)|

- **Constraints**:
    - Email must be unique.
    - `RoleID` is nullable and references the `role` table.

---

### 4. **`labs`**

This table holds the details of labs including the manager, analyst, location, and type.

|Column|Type|Attributes|
|---|---|---|
|`LabID`|`int`|Auto-increment, Primary Key|
|`LabName`|`varchar(255)`|Not Null|
|`EquipmentManager`|`int`|Foreign Key (references `users.UserID`)|
|`Location`|`varchar(255)`|Nullable|
|`type_id`|`int`|Foreign Key (references `lab_type.TypeID`)|
|`LabAnalyst`|`int`|Foreign Key (references `users.UserID`), On Delete Set Null|

- **Constraints**:
    - `EquipmentManager` and `LabAnalyst` reference the `users` table.
    - `type_id` references the `lab_type` table.

---

### 5. **`equipment`**

This table stores information about lab equipment.

|Column|Type|Attributes|
|---|---|---|
|`EquipmentID`|`int`|Auto-increment, Primary Key|
|`EquipmentName`|`varchar(255)`|Not Null|
|`Description`|`text`|Nullable|
|`LabID`|`int`|Foreign Key (references `labs.LabID`)|
|`Quantity`|`int`|Not Null|
|`StatusID`|`varchar(10)`|Nullable|

- **Indexes**:
    - `LabID` indexed for faster lookups.

---

### 6. **`messages`**

This table stores messages exchanged between users.

|Column|Type|Attributes|
|---|---|---|
|`MessageID`|`int`|Auto-increment, Primary Key|
|`SenderID`|`int`|Foreign Key (references `users.UserID`)|
|`RecipientID`|`int`|Foreign Key (references `users.UserID`)|
|`MessageContent`|`text`|Nullable|
|`Timestamp`|`timestamp`|Default CURRENT_TIMESTAMP|

- **Indexes**:
    - `SenderID` and `RecipientID` indexed for faster lookups.

---

### 7. **`samples`**

This table stores information about samples related to a specific lab.

|Column|Type|Attributes|
|---|---|---|
|`SampleID`|`int`|Auto-increment, Primary Key|
|`SampleName`|`varchar(255)`|Not Null|
|`Description`|`text`|Nullable|
|`LabID`|`int`|Foreign Key (references `labs.LabID`)|
|`Quantity`|`int`|Not Null|

- **Indexes**:
    - `LabID` indexed for faster lookups.

---

### 8. **`requests`**

This table stores requests made by users for lab equipment or samples.

|Column|Type|Attributes|
|---|---|---|
|`RequestID`|`int`|Auto-increment, Primary Key|
|`UserID`|`int`|Foreign Key (references `users.UserID`)|
|`LabID`|`int`|Foreign Key (references `labs.LabID`)|
|`RequestDate`|`timestamp`|Default CURRENT_TIMESTAMP|
|`Details`|`text`|Nullable|
|`Status`|`varchar(10)`|Nullable|
|`StartTime`|`timestamp`|Nullable|
|`EndTime`|`timestamp`|Nullable|
|`EquipmentID`|`int`|Foreign Key (references `equipment.EquipmentID`)|
|`SampleID`|`int`|Foreign Key (references `samples.SampleID`)|

- **Indexes**:
    - `UserID`, `LabID`, and `SampleID` indexed for performance.

---

### 9. **`LabReports`**

This table stores lab reports generated after requests are completed.

|Column|Type|Attributes|
|---|---|---|
|`ReportID`|`int`|Auto-increment, Primary Key|
|`RequestID`|`int`|Foreign Key (references `requests.RequestID`), On Update Cascade, On Delete Cascade|
|`ReportTimestamp`|`timestamp`|Default CURRENT_TIMESTAMP|
|`Path`|`varchar(255)`|Not Null|

- **Indexes**:
    - `RequestID` indexed for faster lookups.

---

### 10. **`reservations`**

This table stores equipment reservations made by users.

|Column|Type|Attributes|
|---|---|---|
|`ReservationID`|`int`|Auto-increment, Primary Key|
|`UserID`|`int`|Foreign Key (references `users.UserID`)|
|`RequestID`|`int`|Foreign Key (references `requests.RequestID`)|
|`EquipmentID`|`int`|Foreign Key (references `equipment.EquipmentID`)|
|`ReservationDate`|`timestamp`|Default CURRENT_TIMESTAMP|
|`StartTime`|`timestamp`|Nullable|
|`EndTime`|`timestamp`|Nullable|

- **Indexes**:
    - `UserID`, `RequestID`, and `EquipmentID` indexed for performance.

---

## Indexes

- **Users Table**: Indexed by `RoleID`.
- **Requests Table**: Indexed by `UserID`, `LabID`, and `SampleID`.
- **Equipment Table**: Indexed by `LabID`.
- **Labs Table**: Indexed by `EquipmentManager` and `type_id`.
- **Messages Table**: Indexed by `SenderID` and `RecipientID`









![[LEMS.png]]