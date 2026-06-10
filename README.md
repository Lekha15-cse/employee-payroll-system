# Employee Payroll Management System 💼

A Spring Boot backend system for managing employee records and payroll processing via RESTful APIs.

## ✨ Features

- Complete CRUD operations for employee records
- Salary management and payroll processing logic
- Clean layered architecture — Controller, Service, Repository
- All endpoints tested and validated with Postman
- Reliable data persistence with MySQL

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java, Spring Boot |
| ORM | Spring Data JPA |
| Database | MySQL |
| API Style | REST API |
| Build Tool | Maven |
| Testing | Postman |

## 📁 Project Structure

```
src/main/java/
├── controller/     # Handles HTTP requests
├── service/        # Business logic and payroll processing
├── repository/     # Database access layer
└── model/          # JPA Entities
```

## 🚀 Getting Started

### Prerequisites
- Java 17+
- MySQL running locally
- Maven

### Run the Project

```bash
git clone https://github.com/Lekha15-cse/employee-payroll-system.git
cd employee-payroll-system
mvn spring-boot:run
```

## 📖 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /employees | Get all employees |
| GET | /employees/{id} | Get employee by ID |
| POST | /employees | Add new employee |
| PUT | /employees/{id} | Update employee |
| DELETE | /employees/{id} | Delete employee |
| GET | /payroll/{id} | Get payroll for employee |

## 🔮 Future Enhancements

- [ ] JWT Authentication for secure access
- [ ] Payslip PDF generation
- [ ] Department-wise salary reports
- [ ] Docker containerization

## 👤 Author

**Lekha P**
GitHub: [@Lekha15-cse](https://github.com/Lekha15-cse)
