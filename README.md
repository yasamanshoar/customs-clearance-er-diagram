# Customs Clearance Management System – ER Diagram

## Project Overview

This project presents an Entity-Relationship (ER) diagram for a Customs Clearance Management System, designed using Microsoft SQL Server.

The database model represents the main entities involved in customs clearance operations, their attributes, primary keys, foreign keys, and relationships.

## Database Entities and Attributes

The database consists of six main entities:

### 1. Operator
Stores information about system operators.

- `OperatorID` (Primary Key)
- `FirstName`
- `LastName`
- `Username`
- `Password`
- `PhoneNumber`

### 2. Goods
Stores information about goods registered in the system.

- `GoodsID` (Primary Key)
- `OperatorID` (Foreign Key)
- `CategoryID` (Foreign Key)
- `GoodsName`
- `Description`
- `ProductBarcode`
- `ProductionDate`
- `ExpirationDate`

### 3. Category
Stores information about goods categories.

- `CategoryID` (Primary Key)
- `CategoryName`
- `Description`

### 4. Clearance Officer
Stores information about officers responsible for customs clearance procedures.

- `ClearanceOfficerID` (Primary Key)
- `FirstName`
- `Address`
- `LastName`
- `ContactNumber`

### 5. Customer
Stores customer information.

- `CustomerID` (Primary Key)
- `FirstName`
- `LastName`
- `Gender`
- `Age`
- `Address`
- `PhoneNumber`

### 6. Clearance
Stores records of customs clearance operations.

- `ClearanceID` (Primary Key)
- `ClearanceDate`
- `GoodsID` (Foreign Key)
- `ClearanceOfficerID` (Foreign Key)
- `CustomerID` (Foreign Key)
- `ClearanceTime`
- `OperatorID` (Foreign Key)

## Entity Relationships

The database includes the following One-to-Many (1:N) relationships:

| Relationship | Cardinality | Description |
|---|---|---|
| Customer – Clearance | 1:N | Each customer can have multiple clearance records. |
| Goods – Clearance | 1:N | Each item of goods can be associated with multiple clearance records. |
| Operator – Clearance | 1:N | Each operator can manage multiple clearance operations. |
| Operator – Goods | 1:N | Each operator can register multiple goods. |
| Clearance Officer – Clearance | 1:N | Each clearance officer can handle multiple clearance operations. |
| Category – Goods | 1:N | Each category can contain multiple goods. |

## ER Diagram

The following diagram illustrates the database structure, including entities, attributes, primary keys, foreign keys, and relationships.

![Customs Clearance Management System ER Diagram](images/customs-clearance-er-diagram.png)

## Tools & Technologies

- Microsoft SQL Server
- Database Design
- Entity-Relationship (ER) Modeling
- Relational Database Concepts

## Project Scope

This project focuses on designing a relational database structure for a Customs Clearance Management System. It demonstrates entity identification, attribute definition, primary and foreign key relationships, and database relationship modeling.
