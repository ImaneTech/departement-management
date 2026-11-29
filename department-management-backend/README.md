# Department Management — Backend

REST API for the University Department Management System, built with **Spring Boot 3.4** and **Java 21**.

> The root [README](../README.md) covers the full project setup. This file focuses on the backend only.

---

## Tech Stack

- **Java 21** / Spring Boot 3.4
- **Spring Security** — JWT authentication, BCrypt password hashing
- **Spring Data JPA** + **PostgreSQL**
- **Spring Mail** — email verification & password reset
- **Apache POI** — Excel import/export
- **iText PDF** — PDF report generation
- **Lombok** — boilerplate reduction

---

## Project Structure

```
src/main/java/com/university/deptmgmt/department_management_backend/
├── config/          # Security config, CORS
├── controller/      # REST endpoints
├── dto/             # Request / response objects
├── filter/          # JWT authentication filter
├── init/            # Database seeders (departments)
├── model/           # JPA entities
├── payload/         # Generic response wrappers
├── repository/      # Spring Data repositories
└── service/         # Business logic
```

---

## API Overview

| Domain           | Base Path           | Description                            |
|------------------|---------------------|----------------------------------------|
| Auth             | `/auth`             | Register, login, verify, reset password |
| Users            | `/users`            | Profile management, password change    |
| Departments      | `/departements`     | Department list                        |
| Filieres         | `/filieres`         | Academic programs CRUD                 |
| Modules          | `/modules`          | Module CRUD                            |
| Enseignants      | `/enseignant`       | Teacher CRUD                           |
| Charge Horaire   | `/charges`          | Teaching load assignments              |
| Rapports         | `/rapports`         | PDF/Word report export                 |
| Orders           | `/orders`           | Supply order management                |
| Réunions         | `/reunions`         | Meeting management                     |
| PV               | `/pv`               | Meeting minutes (upload/download)      |
| Upload           | `/upload`           | Bulk Excel import                      |
| Activity         | `/activity`         | Recent activity feed                   |
| Tokens           | `/refresh_token`    | JWT refresh                            |

All endpoints except auth and department list require a valid JWT `Authorization: Bearer <token>` header.

---

## Running Locally

### Prerequisites

- Java 21+
- PostgreSQL 14+
- Maven 3.9+

### Setup

```bash
# 1. Create the database
psql -U postgres -c "CREATE DATABASE department-management;"

# 2. Configure secrets
cp .env.example .env
# Fill in DB_PASSWORD, APPLICATION_JWT_SECRET, MAIL_USERNAME, MAIL_PASSWORD

# 3. Run
./mvnw spring-boot:run
```

The app starts on `http://localhost:8080/api`. Hibernate creates all tables automatically on first run and seeds the department list.

---

## Environment Variables

| Variable                 | Description                                       |
|--------------------------|---------------------------------------------------|
| `DB_PASSWORD`            | PostgreSQL password for local dev                 |
| `APPLICATION_JWT_SECRET` | 256-bit hex string used to sign JWT tokens        |
| `MAIL_USERNAME`          | Gmail address used to send emails                 |
| `MAIL_PASSWORD`          | Gmail App Password (not your account password)    |

> See `.env.example` for a full template.

---

## Security

- Passwords hashed with **BCrypt**
- JWT access token (24h) + refresh token (7d)
- Stateless sessions — no server-side session storage
- Email verification required before first login
- Stack traces never exposed in API error responses
- CORS restricted to the configured frontend origin
