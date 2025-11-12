# User Service REST API

A Spring Boot REST API for managing user information with full CRUD operations.

## Project Structure

```
user-service/
├── src/
│   ├── main/
│   │   ├── java/com/example/userservice/
│   │   │   ├── controller/
│   │   │   │   └── UserController.java
│   │   │   ├── service/
│   │   │   │   └── UserService.java
│   │   │   ├── repository/
│   │   │   │   └── UserRepository.java
│   │   │   ├── model/
│   │   │   │   └── User.java
│   │   │   ├── exception/
│   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   └── UserServiceApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

## Technologies Used

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- Spring Boot Validation
- H2 Database (in-memory)
- Lombok
- Maven

## Prerequisites

- JDK 17 or higher
- Maven 3.6+

## Build and Run

### Build the project
```bash
cd user-service
mvn clean install
```

### Run the application
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### Get All Users
```
GET /api/users
```

### Get User by ID
```
GET /api/users/{id}
```

### Get User by Email
```
GET /api/users/email/{email}
```

### Create User
```
POST /api/users
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "+1234567890"
}
```

### Update User
```
PUT /api/users/{id}
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "+1234567890"
}
```

### Delete User
```
DELETE /api/users/{id}
```

## Testing with cURL

### Create a user
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "+1234567890"
  }'
```

### Get all users
```bash
curl http://localhost:8080/api/users
```

### Get user by ID
```bash
curl http://localhost:8080/api/users/1
```

### Update user
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@example.com",
    "phone": "+1234567890"
  }'
```

### Delete user
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## H2 Database Console

Access the H2 console at: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:mem:userdb`
- Username: `sa`
- Password: (leave empty)

## Features

- Full CRUD operations for User entities
- Input validation with Jakarta Validation
- Global exception handling
- JPA/Hibernate for database operations
- H2 in-memory database for easy development
- RESTful API design
- Automatic timestamp management (createdAt, updatedAt)
