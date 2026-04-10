# 📚 Student Management System – SKILL-16
### Spring Boot REST API with Swagger/OpenAPI Documentation

---

## 🎯 Overview

This project is the **SKILL-16** implementation of a Full-Stack Student CRUD Application  
with integrated **Swagger/OpenAPI** documentation using **springdoc-openapi**.

Built on top of the SKILL-12 Student Management backend, this version adds:
- ✅ Swagger UI for interactive API exploration and testing
- ✅ OpenAPI 3.0 JSON specification
- ✅ `@Operation`, `@ApiResponse`, `@Schema` annotations on all endpoints
- ✅ Example request bodies and response structures
- ✅ Validation error documentation

---

## 🗂️ Project Structure

```
student-management/
├── pom.xml                                          ← Maven config + Swagger dependency
└── src/
    └── main/
        ├── java/com/example/studentmanagement/
        │   ├── StudentManagementApplication.java    ← Entry point
        │   ├── config/
        │   │   ├── SwaggerConfig.java               ← ✅ OpenAPI bean configuration
        │   │   └── DataLoader.java                  ← Sample data on startup
        │   ├── controller/
        │   │   └── StudentController.java           ← ✅ All 5 endpoints + Swagger annotations
        │   ├── model/
        │   │   └── Student.java                     ← ✅ Entity with @Schema documentation
        │   ├── repository/
        │   │   └── StudentRepository.java           ← JPA repository
        │   ├── service/
        │   │   ├── StudentService.java              ← Interface
        │   │   └── StudentServiceImpl.java          ← Business logic
        │   └── exception/
        │       ├── StudentNotFoundException.java    ← Custom 404 exception
        │       └── GlobalExceptionHandler.java      ← ✅ Structured error responses
        └── resources/
            └── application.properties               ← DB + Swagger config
```

---

## ▶️ How to Run

### Prerequisites
- Java 17+
- Maven 3.6+

### Steps

```bash
# 1. Clone / extract the project
cd student-management

# 2. Build the project
mvn clean install

# 3. Run the application
mvn spring-boot:run
```

---

## 🌐 Access URLs

| URL | Description |
|-----|-------------|
| http://localhost:8080/swagger-ui.html | ✅ **Swagger UI** (main) |
| http://localhost:8080/swagger-ui/index.html | ✅ Swagger UI (alternate) |
| http://localhost:8080/api-docs | 📄 Raw OpenAPI JSON spec |
| http://localhost:8080/h2-console | 🗄️ H2 Database Console |

> **H2 Console Settings:**  
> - JDBC URL: `jdbc:h2:mem:studentdb`  
> - Username: `sa`  
> - Password: *(leave blank)*

---

## 📋 API Endpoints (PART II – Task 4)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/students` | ➕ Add a new student |
| `GET` | `/students` | 📋 Get all students |
| `GET` | `/students/{id}` | 🔍 Get student by ID |
| `PUT` | `/students/{id}` | ✏️ Update student |
| `DELETE` | `/students/{id}` | 🗑️ Delete student |

---

## 📦 Student Model (PART II – Task 5)

```json
{
  "id":     1,              // auto-generated (READ ONLY)
  "name":   "Ravi Kumar",  // required, 2–100 chars
  "email":  "ravi@example.com",  // required, valid email, unique
  "course": "Full Stack Application Development"  // required
}
```

### Validation Rules
| Field | Constraint |
|-------|------------|
| `name` | Not blank, 2–100 characters |
| `email` | Not blank, valid email format, unique |
| `course` | Not blank |

---

## 🔬 Testing via Swagger UI (PART III – Task 7)

### Step-by-step guide:

1. Open **http://localhost:8080/swagger-ui.html**
2. You'll see the **Student Management** tag with all 5 endpoints

### ➕ Add a Student
- Click `POST /students` → **Try it out**
- Use this request body:
```json
{
  "name": "Arjun Mehta",
  "email": "arjun@example.com",
  "course": "Artificial Intelligence"
}
```
- Click **Execute** → Expect `201 Created`

### 📋 View All Students
- Click `GET /students` → **Try it out** → **Execute**
- Returns array of all students (5 pre-loaded by default)

### 🔍 Get by ID
- Click `GET /students/{id}` → **Try it out**
- Enter `id = 1` → **Execute** → Returns student details

### ❌ Invalid ID (404 Test)
- Enter `id = 999` → **Execute**
- Returns `404 Not Found`:
```json
{
  "status": 404,
  "error": "Not Found",
  "message": "Student not found with ID: 999"
}
```

### ✏️ Update Student
- Click `PUT /students/{id}` → id = `1`
- Body:
```json
{
  "name": "Ravi Kumar (Updated)",
  "email": "ravi.updated@example.com",
  "course": "Cloud Computing"
}
```

### 🗑️ Delete Student
- Click `DELETE /students/{id}` → id = `2`
- Returns `204 No Content`

---

## 🧪 Swagger Verification Checklist (PART III – Task 8)

| Check | Expected |
|-------|----------|
| ✅ Schemas section | `Student`, `ErrorResponse`, `ValidationErrorResponse` |
| ✅ Validation errors | 400 with field-level messages |
| ✅ Example request bodies | Pre-filled JSON in Try it out |
| ✅ Response structure | Success + error structures documented |
| ✅ 404 for invalid ID | `{ "status": 404, "message": "Student not found..." }` |

---

## 📦 Key Dependency (PART I – Task 1)

```xml
<!-- Swagger / OpenAPI 3 -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.5.0</version>
</dependency>
```

> No extra `@EnableSwagger2` or legacy `springfox` needed.  
> `springdoc-openapi` auto-configures Swagger UI for Spring Boot 3.x.

---

## 🛠️ Tech Stack

| Technology | Version |
|-----------|---------|
| Java | 17 |
| Spring Boot | 3.2.5 |
| Spring Data JPA | (via Boot) |
| H2 Database | (runtime) |
| springdoc-openapi | 2.5.0 |
| Maven | 3.6+ |

---

*SKILL-16 | 24SDCS02 / FSAD Workbook*
