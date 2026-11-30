# Student Management System

## Project Overview

The Student Management System is a Java-based web application developed as part of a college practical project. The purpose of this project is to demonstrate the implementation of CRUD (Create, Read, Update, Delete) operations using the Spring Boot framework and MySQL database.

The system allows users to manage student records efficiently through REST APIs, including adding, updating, viewing, and deleting student information.

---

## Objective

The objectives of this project are:

- To understand the fundamentals of Spring Boot.
- To implement RESTful web services.
- To perform database operations using Spring Data JPA.
- To establish connectivity between a Java application and MySQL database.
- To follow a layered architecture using Controller, Service, and Repository patterns.

---

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- IntelliJ IDEA
- Postman (for API testing)

---

## Features Implemented

- Add Student Record
- View All Students
- View Student By ID
- Update Student Information
- Delete Student Record
- Database Persistence using MySQL

---

## Project Structure

```
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── service
│   │   ├── repository
│   │   ├── entity
│   │   └── StudentManagementApplication
│   └── resources
│       └── application.properties
```

---

## Database Configuration

Configure the following properties in the `application.properties` file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## Running the Project

### Clone the Repository

```bash
git clone https://github.com/Imrishav20/student-management.git
```

### Open Project

Open the project in IntelliJ IDEA.

### Configure Database

1. Create a MySQL database.
2. Update database credentials in `application.properties`.

### Run Application

Execute the main Spring Boot application class:

```java
StudentManagementApplication.java
```

The application will start on:

```text
http://localhost:8080
```

---

## Sample API Endpoints

### Create Student

```http
POST /students
```

### Get All Students

```http
GET /students
```

### Get Student By ID

```http
GET /students/{id}
```

### Update Student

```http
PUT /students/{id}
```

### Delete Student

```http
DELETE /students/{id}
```

---

## Learning Outcomes

Through this project, the following concepts were learned and implemented:

- Spring Boot application development
- REST API creation
- Dependency Injection
- Spring Data JPA
- Database connectivity using MySQL
- Layered software architecture
- Maven project management
- API testing using Postman

---

## Student Information

**Name:** Rishav Raj    
**Course:** B.Tech Computer Science Engineering  
**Institute:** Indian Institute of Information Technology (IIIT) Sonepat

---

## Declaration

This project was developed as part of academic coursework for learning and understanding backend application development using Spring Boot and MySQL.

---

## Repository Link

GitHub Repository:  
https://github.com/Imrishav20/student-management
