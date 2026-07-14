# 🚀 Spring Boot Employee CRUD API

A simple Employee Management REST API built using Spring Boot, Spring Data JPA, Hibernate, and MySQL.

## 📌 Features

- ➕ Add Employee
- 📋 Get All Employees
- 🔍 Get Employee By ID
- ✏️ Update Employee
- ❌ Delete Employee

---

## 🛠️ Tech Stack

- Java 17
- Spring Boot 3
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman

---

## 📂 Project Structure

```
employee-spring
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.demo
│   │   │       ├── controller
│   │   │       ├── entity
│   │   │       ├── repository
│   │   │       ├── service
│   │   │       └── EmployeeSpringApplication.java
│   │   │
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│
├── pom.xml
└── README.md
```

---

## ⚙️ Database Configuration

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/fsjproduct
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8088
```

---

## ▶️ Run the Project

### Clone Repository

```bash
git clone https://github.com/noyalashwin0704-ai/spring_employee.git
```

### Open Project

Open in Eclipse or IntelliJ IDEA.

### Run

Run

```
EmployeeSpringApplication.java
```

Application will start on

```
http://localhost:8088
```

---

# 📌 API Endpoints

## Get All Employees

```
GET /api/employees
```

---

## Get Employee By ID

```
GET /api/employees/{id}
```

Example

```
GET /api/employees/1
```

---

## Add Employee

```
POST /api/employees
```

Request Body

```json
{
    "name":"Ashwin",
    "department":"AI & DS",
    "salary":25000
}
```

---

## Update Employee

```
PUT /api/employees/{id}
```

Example

```
PUT /api/employees/1
```

Request Body

```json
{
    "name":"Ashwin",
    "department":"AI & DS",
    "salary":30000
}
```

---

## Delete Employee

```
DELETE /api/employees/{id}
```

Example

```
DELETE /api/employees/1
```

---

## 📊 Sample Response

```json
{
    "id":1,
    "name":"Ashwin",
    "department":"AI & DS",
    "salary":30000.0
}
```

---

## 📷 API Testing

API tested using **Postman**.

---

## 👨‍💻 Author

**Noyal Ashwin J**

GitHub:
https://github.com/noyalashwin0704-ai

---

## ⭐ If you like this project

Give this repository a ⭐ on GitHub.
