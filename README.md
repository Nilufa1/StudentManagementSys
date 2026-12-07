# Spring Boot CRUD Operations

This repository contains a Spring Boot application that demonstrates basic CRUD (Create, Read, Update, Delete) operations using a `Student` entity.

## Features

- **Create:** Add new students to the database.
- **Read:** Retrieve and view student information.
- **Update:** Modify existing student details.
- **Delete:** Remove students from the database.

## Technologies Used

- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Lombok

## Requirements

- Java 17 or higher
- Maven 3.8.1 or higher
- MySQL 8.0 or higher

## Getting Started

### Project Structure

```text
firstSpringProject
│
└── src
    └── main
        ├── java
        │   └── com
        │       └── example
        │           └── firstSpringProject
        │               ├── controller
        │               │   └── StudentController.java
        │               ├── exception
        │               │   └── ResourceNotFoundException.java
        │               ├── model
        │               │   └── Student.java
        │               ├── repository
        │               │   └── StudentRepository.java (interface)
        │               ├── services
        │               │   ├── StudentService.java (interface)
        │               │   └── StudentServiceImpl.java
        │               └── FirstSpringProjectApplication.java
```

### Clone the Repository

```bash
git clone git@github.com:itsindrajput/firstSpringProject.git

cd firstSpringProject
```

### Configure the Database

Update the `application.properties` file located in `src/main/resources` with your MySQL database configuration:

```properties
spring.application.name=firstSpringProject

spring.datasource.url=jdbc:mysql://localhost:3306/studentsdb?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update
```

### Build and Run the Application

Use the following Maven command to start the application:

```bash
mvn spring-boot:run
```

### API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/students` | Create a new student. |
| GET | `/students` | Retrieve all students. |
| GET | `/students/{id}` | Retrieve a specific student by ID. |
| PUT | `/students/{id}` | Update an existing student's information. |
| DELETE | `/students/{id}` | Delete a student by ID. |

## Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request with your improvements.

## Blog

Check out my blog post on performing CRUD operations with Spring Boot using IntelliJ IDEA Community Edition:

[How to Perform CRUD Operations with Spring Boot in IntelliJ IDEA Community](https://itsindrajput.hashnode.dev/how-to-perform-crud-operations-with-spring-boot-in-intellij-idea-community)

## Output / Showcase

<p float="left">
  <img src="./images/localHost.png" width="49%" height="310"/>
  <img src="./images/postman.png" width="49%" height="310"/>
</p>

<p>
  <img src="./images/Code.png"/>
</p>
