 OVERVIEW
The Placement Management System is a backend application developed using Spring Boot and PostgreSQL. It is designed to manage student placement data efficiently by providing functionalities to store, retrieve, update, and delete student records.
This system helps in organizing placement-related information in a structured and automated way.

 FEATURES
 Add new student details
 View all student records
 Update student information
 Delete student data
 RESTful APIs (GET, POST, PUT, DELETE)
 Database integration with PostgreSQL.
 
TECHNOLOGIES USED
Java
Spring Boot
Spring Data JPA
PostgreSQL
Maven

PROJECT STRUCTURE 
Entity → Student class
Repository → JPA Repository interface
Service → Business logic
Controller → REST APIs
Main Class → Spring Boot application starter

HOW TO RUN 
Clone the repository
Open in Eclipse / STS
Configure PostgreSQL database (placement_db)
Run the main class
Test APIs using Postman

DATABASE 
Database Name: placement_db
Table: students

CONCEPTS USED 
Encapsulation → Data hiding using entity classes
Abstraction → Service layer hides implementation
Spring Boot Architecture
JPA Repository for database operations

PURPOSE 
The main goal of this project is to provide a simple and efficient system to manage student placement data and demonstrate backend development using Spring Boot.
