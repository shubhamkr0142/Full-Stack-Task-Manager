# TaskFlow — Full Stack Task Manager

A full stack task management application built with **Spring Boot** (backend) and **Angular** (frontend), featuring JWT authentication, a REST API, and a modern dark UI.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Angular 21, TypeScript, Bootstrap |
| Backend | Spring Boot 4, Spring Security, Spring Data JPA |
| Database | H2 (in-memory) |
| Auth | JWT (jjwt 0.12.6) |

---

## Project Structure

```
task-manager/
├── taskmanager/                  # Spring Boot backend
│   └── src/main/java/com/example/taskmanager/
│       ├── config/
│       │   ├── JwtUtil.java          # JWT token generation & validation
│       │   ├── JwtFilter.java        # JWT request filter
│       │   └── SecurityConfig.java   # Spring Security configuration
│       ├── controller/
│       │   ├── AuthController.java   # POST /auth/login
│       │   └── TaskController.java   # CRUD /tasks
│       ├── model/
│       │   └── Task.java
│       ├── service/
│       │   └── TaskService.java
│       └── repository/
│           └── TaskRepository.java
│
└── task-manager-ui/              # Angular frontend
    └── src/app/
        ├── components/
        │   ├── login/                # Login page
        │   └── task-list/            # Task dashboard
        ├── services/
        │   ├── auth.service.ts       # Login, logout, token management
        │   ├── auth.interceptor.ts   # Attaches JWT to every request
        │   ├── auth.guard.ts         # Protects /tasks route
        │   └── task.service.ts       # Task CRUD API calls
        └── models/
            └── task.ts
```

---

## Features

- JWT-based login and logout
- Protected routes (redirect to login if unauthenticated)
- Create, read, and delete tasks
- Task status: `PENDING` or `DONE`
- Modern dark UI with animated background and glassmorphism cards
- Auto-attaches Bearer token to all API requests via HTTP interceptor

---

## Getting Started

### Prerequisites

- Java 17+
- Node.js 22+
- Angular CLI 21+
- Maven

---

### Backend Setup

```bash
cd taskmanager

# Build and run (skip tests)
mvn spring-boot:run -DskipTests
```

The backend starts on **http://localhost:8080**

**Default credentials (in-memory):**
```
Username: admin
Password: admin123
```

---

### Frontend Setup

```bash
cd task-manager-ui

# Install dependencies
npm install

# Start dev server
ng serve
```

The frontend starts on **http://localhost:4200**

---

## API Endpoints

### Auth

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/login` | Login and receive JWT token | No |

**Login request:**
```json
{
  "username": "admin",
  "password": "admin123"
}
```

**Login response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### Tasks

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/tasks` | Get all tasks | Yes |
| GET | `/tasks/{id}` | Get task by ID | Yes |
| POST | `/tasks` | Create a task | Yes |
| PUT | `/tasks/{id}` | Update a task | Yes |
| DELETE | `/tasks/{id}` | Delete a task | Yes |

**Task object:**
```json
{
  "id": 1,
  "title": "Learn Spring Boot",
  "description": "Build backend API",
  "status": "PENDING",
  "createdDate": "2026-03-08T12:30:19.655692"
}
```

All task requests require the header:
```
Authorization: Bearer <your_jwt_token>
```

---

## How JWT Auth Works

```
1. User submits username & password on the login page
2. Angular sends POST /auth/login to the backend
3. Backend validates credentials and returns a JWT token
4. Angular stores the token in localStorage
5. Every subsequent HTTP request automatically includes:
   Authorization: Bearer <token>
6. Spring Security's JwtFilter validates the token on each request
7. On logout, the token is removed from localStorage
```

---

## Screenshots

> ![Login Page](screenshots/Login.png)

> ![Dashboard](screenshots/Dashboard.png)

---

## Running Tests

```bash
# Backend
cd taskmanager
mvn test

# Frontend
cd task-manager-ui
ng test
```

---

## Future Improvements

- [ ] Persist users in a database
- [ ] Add user registration
- [ ] Edit task functionality
- [ ] Filter tasks by status
- [ ] Deploy to cloud (Railway + Vercel)

---
