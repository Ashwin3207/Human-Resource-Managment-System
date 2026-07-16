# Human Resource Management System (HRMS)

> An enterprise-grade Human Resource Management System built with **Spring Boot, React, PostgreSQL, Docker, and JWT Authentication**.

A full-stack HRMS designed using modern software engineering practices, featuring secure authentication, role-based access control, employee lifecycle management, attendance, leave management, payroll, document management, and more.

---

## 🚀 Features

### Authentication & Security
- JWT Authentication
- Role-Based Access Control (RBAC)
- Secure Password Encryption
- Login & Logout
- Password Reset
- Refresh Tokens

### Employee Management
- Employee Registration
- Employee Profile Management
- Search & Filter Employees
- Employee Directory
- Profile Photo Upload
- Document Management

### Department Management
- Create, Update & Delete Departments
- Assign Employees to Departments
- Department-wise Employee Listing

### Attendance Management
- Daily Attendance
- Check-In / Check-Out
- Attendance History
- Monthly Reports

### Leave Management
- Leave Application
- Leave Approval Workflow
- Leave History
- Leave Balance Tracking

### Payroll
- Salary Management
- Payslip Generation
- Tax & Deduction Management

### Dashboard
- HR Dashboard
- Employee Dashboard
- Analytics & Statistics

### Notifications
- Email Notifications
- System Alerts

### Admin Module
- User Management
- Role Management
- System Configuration

---

# 🛠 Tech Stack

## Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- JWT
- Maven

## Frontend
- React
- React Router
- Axios
- Tailwind CSS (or Material UI)

## Database
- PostgreSQL

## DevOps
- Docker
- Docker Compose

## Documentation
- Swagger / OpenAPI

---

# 🏗 Project Architecture

```
Client (React)
        │
        ▼
 REST API (Spring Boot)
        │
 ┌───────────────┐
 │  Controller   │
 └───────────────┘
        │
        ▼
 ┌───────────────┐
 │    Service    │
 └───────────────┘
        │
        ▼
 ┌───────────────┐
 │  Repository   │
 └───────────────┘
        │
        ▼
 PostgreSQL Database
```

---

# 📂 Project Structure

```
hrms
│
├── backend
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   ├── dto
│   ├── security
│   ├── config
│   ├── exception
│   └── util
│
├── frontend
│   ├── components
│   ├── pages
│   ├── services
│   ├── hooks
│   ├── context
│   └── utils
│
├── docker
│
└── README.md
```

---

# 📌 Planned Modules

- [ ] Authentication
- [ ] Employee Management
- [ ] Department Management
- [ ] Attendance Management
- [ ] Leave Management
- [ ] Payroll Management
- [ ] Dashboard
- [ ] Reports
- [ ] Notifications
- [ ] Document Management
- [ ] Role-Based Access Control
- [ ] Docker Deployment
- [ ] API Documentation
- [ ] Unit & Integration Testing

---

# 🔐 User Roles

| Role | Permissions |
|------|-------------|
| Admin | Full System Access |
| HR | Employee & Department Management |
| Manager | Team Management & Leave Approval |
| Employee | Profile, Attendance & Leave |

---

# ⚙️ Getting Started

## Clone the Repository

```bash
git clone https://github.com/your-username/Human-Resource-Management-System.git
```

## Backend

```bash
cd backend
mvn spring-boot:run
```

## Frontend

```bash
cd frontend
npm install
npm run dev
```

## Docker

```bash
docker-compose up --build
```

---

# 📖 API Documentation

Swagger documentation will be available at:

```
http://localhost:8080/swagger-ui/index.html
```

---

# 📈 Future Enhancements

- Multi-Company Support
- Recruitment Module
- Performance Management
- Employee Self-Service Portal
- Mobile Application
- AI Resume Screening
- AI Leave Analytics
- AI HR Assistant
- Payroll Automation
- Cloud Deployment (AWS)

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

## ⭐ If you find this project useful, consider giving it a star!
