# 📚 Book Store Management System (Spring Boot REST API)

## 1. Project Overview

The **Book Store Management System** is a cloud-ready backend application developed using **Spring Boot**. It provides RESTful APIs to manage books and users with features such as CRUD operations, pagination, search, exception handling, and deployment on AWS.

This project is designed to be **interview-ready**, **scalable**, and **production-oriented**, following clean architecture and best practices used in real-world backend systems.

---

## 2. Objectives

* Build a RESTful backend using Spring Boot
* Implement CRUD operations for Books and Users
* Add pagination and search functionality
* Apply global exception handling
* Deploy application on AWS EC2
* Use MySQL database hosted on AWS RDS
* Follow modular, layered architecture

---

## 3. Tech Stack

* **Language:** Java 17
* **Framework:** Spring Boot 3.2.0
* **Database:** MySQL
* **ORM:** Spring Data JPA (Hibernate)
* **API Style:** RESTful APIs
* **Testing Tool:** Postman
* **Cloud:** AWS EC2, AWS RDS
* **Build Tool:** Maven

---

## 4. System Architecture

### 4.1 Layered Architecture

```
Controller Layer  →  Service Layer  →  Repository Layer  →  Database
```

* **Controller:** Handles HTTP requests & responses
* **Service:** Contains business logic
* **Repository:** Communicates with database using JPA
* **Entity:** Maps Java objects to DB tables

---

## 5. Database Design

### 5.1 User Table

| Field | Type   | Description      |
| ----- | ------ | ---------------- |
| id    | Long   | Primary Key      |
| name  | String | User name        |
| email | String | Unique email     |
| role  | String | ADMIN / CUSTOMER |

### 5.2 Book Table

| Field  | Type    | Description        |
| ------ | ------- | ------------------ |
| id     | Long    | Primary Key        |
| title  | String  | Book title         |
| author | String  | Author name        |
| price  | Double  | Book price         |
| stock  | Integer | Available quantity |

---

## 6. REST API Endpoints

### 6.1 User APIs

| Method | Endpoint        | Description                |
| ------ | --------------- | -------------------------- |
| POST   | /api/users      | Create user                |
| GET    | /api/users      | Get all users (pagination) |
| GET    | /api/users/{id} | Get user by ID             |
| PUT    | /api/users/{id} | Update user                |
| DELETE | /api/users/{id} | Delete user                |

**Example Request (Create User):**
```json
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "CUSTOMER"
}
```

**Example Response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "CUSTOMER"
}
```

### 6.2 Book APIs

| Method | Endpoint        | Description                     |
| ------ | --------------- | ------------------------------- |
| POST   | /api/books      | Add new book                    |
| GET    | /api/books      | Get books (pagination + search) |
| GET    | /api/books/{id} | Get book by ID                  |
| PUT    | /api/books/{id} | Update book                     |
| DELETE | /api/books/{id} | Delete book                     |

**Example Request (Create Book):**
```json
POST /api/books
Content-Type: application/json

{
  "title": "Spring Boot in Action",
  "author": "Craig Walls",
  "price": 49.99,
  "stock": 100
}
```

**Example Response:**
```json
{
  "id": 1,
  "title": "Spring Boot in Action",
  "author": "Craig Walls",
  "price": 49.99,
  "stock": 100
}
```

---

## 7. Pagination & Search

### 7.1 Pagination Parameters

* `page`: Page number (default: 0)
* `size`: Number of items per page (default: 10)
* `sortBy`: Field to sort by (default: id)
* `sortDir`: Sort direction - ASC or DESC (default: ASC)

**Example:**
```
GET /api/users?page=0&size=5&sortBy=name&sortDir=ASC
```

### 7.2 Search Functionality (Books Only)

* `search`: Search term to filter books by title or author (case-insensitive)

**Example:**
```
GET /api/books?page=0&size=5&search=java
```

This will search for books where title or author contains "java" (case-insensitive).

---

## 8. Exception Handling

### 8.1 Global Exception Handler

Implemented using `@ControllerAdvice` to handle:
* `ResourceNotFoundException` - When resource is not found (404)
* `IllegalArgumentException` - For business logic errors like duplicate email (400)
* `MethodArgumentNotValidException` - When validation fails (400)
* Generic exceptions - For unexpected errors (500)

### 8.2 Error Response Format

**Resource Not Found:**
```json
{
  "timestamp": "2025-01-01T10:30:00",
  "message": "User not found with id : '999'",
  "status": 404
}
```

**Validation Error:**
```json
{
  "timestamp": "2025-01-01T10:30:00",
  "status": 400,
  "message": "Validation failed",
  "errors": {
    "email": "Email should be valid",
    "name": "Name is required"
  }
}
```

**Business Logic Error (Duplicate Email):**
```json
{
  "timestamp": "2025-01-01T10:30:00",
  "message": "Email already exists: john.doe@example.com",
  "status": 400
}
```

---

## 9. Project Folder Structure

```
bookstore-management
│
├── src/main/java/com/bookstore
│   ├── BookStoreApplication.java
│   │
│   ├── controller
│   │   ├── BookController.java
│   │   └── UserController.java
│   │
│   ├── service
│   │   ├── BookService.java
│   │   └── UserService.java
│   │
│   ├── repository
│   │   ├── BookRepository.java
│   │   └── UserRepository.java
│   │
│   ├── entity
│   │   ├── Book.java
│   │   └── User.java
│   │
│   ├── exception
│   │   ├── GlobalExceptionHandler.java
│   │   └── ResourceNotFoundException.java
│   │
│   └── dto
│       ├── BookDTO.java
│       └── UserDTO.java
│
├── src/main/resources
│   ├── application.properties
│   └── application-aws.properties
│
├── pom.xml
└── README.md
```

---

## 10. Local Setup & Running

### 10.1 Prerequisites

* Java 17 or higher
* Maven 3.6+
* MySQL 8.0+
* IDE (IntelliJ IDEA, Eclipse, or VS Code)

### 10.2 Database Setup

1. Create MySQL database:
```sql
CREATE DATABASE bookstore;
```

2. Update `application.properties` with your MySQL credentials:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bookstore?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password
```

### 10.3 Running the Application

1. **Using Maven:**
```bash
mvn clean install
mvn spring-boot:run
```

2. **Using IDE:**
   - Import as Maven project
   - Run `BookStoreApplication.java`

3. **Using JAR:**
```bash
mvn clean package
java -jar target/bookstore-management-1.0.0.jar
```

The application will start on `http://localhost:8080`

---

## 11. AWS Deployment

### 11.1 AWS RDS (MySQL) Setup

1. **Create RDS Instance:**
   - Go to AWS Console → RDS → Create Database
   - Choose MySQL
   - Configure:
     - DB Instance Identifier: `bookstore-db`
     - Master Username: `admin`
     - Master Password: `your_secure_password`
     - Database Name: `bookstore`
     - Public Access: Yes (or configure VPC as needed)

2. **Security Group Configuration:**
   - Allow inbound traffic on port 3306 from your EC2 security group

3. **Get RDS Endpoint:**
   - Note the endpoint (e.g., `bookstore-db.xxxxx.us-east-1.rds.amazonaws.com`)

### 11.2 AWS EC2 Setup

1. **Launch EC2 Instance:**
   - Choose Ubuntu 22.04 LTS
   - Instance Type: t2.micro (free tier) or larger
   - Configure Security Group:
     - Allow SSH (port 22) from your IP
     - Allow HTTP (port 8080) from anywhere (0.0.0.0/0)

2. **Install Java & Maven:**
```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
sudo apt install maven -y
java -version
mvn -version
```

3. **Upload Application:**
   - Build JAR locally: `mvn clean package`
   - Upload JAR to EC2 using SCP:
```bash
scp -i your-key.pem target/bookstore-management-1.0.0.jar ubuntu@your-ec2-ip:/home/ubuntu/
```

4. **Configure Application:**
   - Create `application.properties` on EC2 or use environment variables
   - Update RDS endpoint in configuration

5. **Run Application:**
```bash
java -jar bookstore-management-1.0.0.jar
```

6. **Run in Background (using nohup):**
```bash
nohup java -jar bookstore-management-1.0.0.jar > app.log 2>&1 &
```

### 11.3 Application Properties for AWS

Update `application.properties` or use `application-aws.properties`:

```properties
spring.datasource.url=jdbc:mysql://<RDS-ENDPOINT>:3306/bookstore?useSSL=false&serverTimezone=UTC
spring.datasource.username=admin
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

---

## 12. Testing with Postman

### 12.1 Create User
```
POST http://localhost:8080/api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "role": "CUSTOMER"
}
```

### 12.2 Get All Users (Paginated)
```
GET http://localhost:8080/api/users?page=0&size=10&sortBy=name&sortDir=ASC
```

### 12.3 Create Book
```
POST http://localhost:8080/api/books
Content-Type: application/json

{
  "title": "Spring Boot in Action",
  "author": "Craig Walls",
  "price": 49.99,
  "stock": 100
}
```

### 12.4 Search Books
```
GET http://localhost:8080/api/books?page=0&size=5&search=spring
```

### 12.5 Get Book by ID
```
GET http://localhost:8080/api/books/1
```

### 12.6 Update Book
```
PUT http://localhost:8080/api/books/1
Content-Type: application/json

{
  "title": "Spring Boot in Action (Updated)",
  "author": "Craig Walls",
  "price": 59.99,
  "stock": 150
}
```

### 12.7 Delete Book
```
DELETE http://localhost:8080/api/books/1
```

---

## 13. Interview Explanation (One Line)

"This is a cloud-deployed Spring Boot REST application with modular architecture, CRUD APIs, pagination, global exception handling, and AWS-based deployment using EC2 and RDS."

---

## 14. Key Features Implemented

✅ **Layered Architecture** - Controller, Service, Repository separation  
✅ **RESTful APIs** - Standard HTTP methods and status codes  
✅ **CRUD Operations** - Complete Create, Read, Update, Delete for Users and Books  
✅ **Pagination** - Pageable responses with sorting  
✅ **Search Functionality** - Case-insensitive search for books  
✅ **Global Exception Handling** - Centralized error handling with proper HTTP status codes  
✅ **Input Validation** - Bean validation using Jakarta Validation  
✅ **DTO Pattern** - Data Transfer Objects for request/response  
✅ **JPA/Hibernate** - ORM for database operations  
✅ **MySQL Integration** - Production-ready database configuration  
✅ **AWS Ready** - Configuration for EC2 and RDS deployment  

---

## 15. Future Enhancements

* JWT-based authentication
* Role-based authorization (Spring Security)
* Order & payment module
* Docker containerization
* CI/CD pipeline (GitHub Actions, Jenkins)
* API documentation (Swagger/OpenAPI)
* Unit and integration tests
* Logging framework (Logback/SLF4J)
* Caching (Redis)
* Rate limiting

---

## 16. License

This project is open source and available for educational purposes.

---

## 17. Contact & Support

For questions or issues, please open an issue in the repository.

---

**Built with ❤️ using Spring Boot**

