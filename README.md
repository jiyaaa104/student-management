# Student Management System

A RESTful Student Management API built using **Java 21, Spring Boot, Spring Data JPA, Spring Security, and MySQL**.

The application provides REST APIs to manage student records, associate courses with students, perform database search operations, and retrieve student records using pagination and sorting. It also implements request validation, centralized exception handling, and HTTP Basic Authentication to secure API endpoints.

## 🚀 Tech Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming Language |
| Spring Boot 4.1.1 | Backend Framework |
| Spring Web MVC | REST API Development |
| Spring Data JPA | Database Operations and ORM |
| Hibernate | Object-Relational Mapping |
| MySQL 8.x | Relational Database |
| Spring Security | API Authentication |
| Spring Validation | Request Data Validation |
| Maven | Build and Dependency Management |
| JUnit 5 | Automated Testing |
| MockMvc | API Integration Testing |

## ✨ Features

### 1. Student Management (CRUD)
- Create new student records.
- Retrieve all registered students.
- Retrieve a student using their ID.
- Update existing student details.
- Delete student records.

### 2. Course Management
- Retrieve all available courses.
- Add courses to specific students.
- Maintain a One-to-Many relationship between students and courses.
- Automatically manage related course records using JPA cascade operations.

### 3. Database Integration
- MySQL integration using Spring Data JPA.
- Hibernate ORM for database persistence.
- Automatic table creation and updates through Hibernate DDL configuration.

### 4. Advanced Search Operations
- Search students by exact name.
- Search students using partial name matching.
- Search students by email address.
- Implemented using Spring Data JPA derived query methods.

### 5. Pagination and Sorting
- Retrieve student records in paginated form.
- Support dynamic pagination using page and size parameters.
- Retrieve students sorted alphabetically by name.

### 6. Input Validation and Exception Handling
- Validate student names using `@NotBlank`.
- Validate email addresses using `@Email`.
- Use `@Valid` to trigger automatic request validation.
- Centralized validation error handling using `@RestControllerAdvice`.
- Return HTTP 400 (Bad Request) with field-specific validation messages.

### 7. API Security
- Implemented Spring Security with HTTP Basic Authentication.
- `/hello` is publicly accessible.
- All other endpoints require authentication.
- CSRF protection is disabled for this stateless-style API configuration.

### 8. Automated Testing
- Integration testing using Spring Boot Test.
- Mock HTTP requests using MockMvc.
- Verify public endpoint responses.
- Test invalid student payloads and HTTP 400 responses.

## 📁 Project Structure

```text
student-management/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       │
│   │   │       ├── StudentManagementApplication.java
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       │
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       └── repository/
│   │   │           ├── StudentRepository.java
│   │   │           └── CourseRepository.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│           └── com/example/ucs067/studentmanagement/
│               └── StudentManagementApplicationTests.java
│
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## ⚙️ Configuration

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK 21)
- MySQL Server 8.x
- Maven (optional, as the project includes Maven Wrapper)

### 1. Clone the Repository

```bash
git clone https://github.com/jiyaaa104/student-management.git

cd student-management
```

### 2. Create the Database

Open MySQL and execute:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure Database Credentials

Update `src/main/resources/application.properties`:

```properties
# Application Configuration
spring.application.name=student-management
server.port=8081

# MySQL Configuration
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/studentdb}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

# JPA / Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Spring Security Configuration
spring.security.user.name=${APP_USERNAME:admin}
spring.security.user.password=${APP_PASSWORD}
```

Set the environment variables `DB_PASSWORD` and `APP_PASSWORD` before running the application.

**Security Note:** Never commit actual database passwords or authentication credentials to GitHub.

## 🛠️ Getting Started

### Build the Project

Using Maven Wrapper:

**Windows:**
```bash
mvnw.cmd clean package
```

**Linux / macOS:**
```bash
./mvnw clean package
```

### Run the Application

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will start at:

```text
http://localhost:8081
```

## 📡 API Reference

All endpoints require HTTP Basic Authentication except the public `/hello` endpoint.

### Public Endpoint

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Public application status endpoint |

### Student Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Retrieve all students |
| GET | `/students/{id}` | Retrieve student by ID |
| POST | `/students` | Create a new student |
| PUT | `/students/{id}` | Update student details |
| DELETE | `/students/{id}` | Delete a student |

### Search Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by email |

### Pagination and Sorting

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/students/page?page=0&size=5` | Retrieve paginated students |
| GET | `/students/sort/name` | Retrieve students sorted by name |

### Course Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/courses` | Retrieve all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

## 🧪 API Testing Examples

The following examples use cURL to interact with the API.

### 1. Check Application Status

```bash
curl -i http://localhost:8081/hello
```

Expected response:

```text
Hello, Spring Boot!
```

### 2. Create a Student

```bash
curl -i -u admin:YOUR_PASSWORD \
-X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d '{"name":"Rahul Sharma","email":"rahul@example.com"}'
```

### 3. Retrieve All Students

```bash
curl -i -u admin:YOUR_PASSWORD \
http://localhost:8081/students
```

### 4. Search Students by Name

```bash
curl -i -u admin:YOUR_PASSWORD \
http://localhost:8081/students/search/name/Rahul
```

### 5. Retrieve Paginated Students

```bash
curl -i -u admin:YOUR_PASSWORD \
"http://localhost:8081/students/page?page=0&size=5"
```

### 6. Add a Course to a Student

```bash
curl -i -u admin:YOUR_PASSWORD \
-X POST http://localhost:8081/students/1/courses \
-H "Content-Type: application/json" \
-d '{"courseName":"Enterprise Java","credits":4}'
```

### 7. Test Input Validation

```bash
curl -i -u admin:YOUR_PASSWORD \
-X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d '{"name":"","email":"invalid-email"}'
```

Expected HTTP status:

```text
400 Bad Request
```

## 🧪 Running Tests

Execute the automated test suite using:

```bash
./mvnw test
```

On Windows:

```bash
mvnw.cmd test
```

The tests use JUnit 5 and MockMvc to verify application behavior and API validation.

## 📚 Concepts Practiced

This project helped explore and implement several backend development concepts:

- RESTful API design and HTTP methods.
- Spring Boot application architecture.
- Dependency Injection and constructor-based injection.
- Entity relationships using JPA and Hibernate.
- Spring Data JPA repositories and derived query methods.
- Pagination and sorting.
- Bean Validation and centralized exception handling.
- Spring Security and HTTP Basic Authentication.
- Integration testing using JUnit 5 and MockMvc.

---

**Developed as a backend development project to explore Spring Boot, database integration, REST API development, and application security.**