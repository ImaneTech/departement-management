# 🏛️ University Department Management System

A full-stack web application for managing university department operations — built with **React** (frontend) and **Spring Boot** (backend).

> 🎥 **Demo Video:** [Department Management System — Full Walkthrough](https://youtu.be/iTmND97KRJU)
>
> 🌐 **Live Demo:** [https://departement-management.vercel.app](https://departement-management.vercel.app)

---

## 📸 Features

### 🔐 Authentication & Access Control
- JWT-based authentication with refresh token support
- Email verification on registration
- Password reset via email link
- Role-based route protection

### 📊 Dashboard
- Overview of departments, filieres, teachers, and upcoming meetings
- Recent activity feed

### 👩‍🏫 Teacher Management (Enseignants)
- Add, edit, view, and delete teachers
- Bulk import via Excel

### 📚 Filière & Module Management
- Full CRUD for academic programs (filieres) and their modules
- Bulk import via Excel

### ⏱️ Teaching Load Management (Charge Horaire)
- Assign teaching loads to teachers per module
- Generate PDF/Word reports

### 📦 Supply Orders (Commandes)
- Create, track, and manage department supply orders
- Order status workflow

### 📅 Meetings (Réunions)
- Schedule and manage department meetings
- Upload meeting minutes (PV) as PDF
- Send email invitations to participants
- Separate views for internal and external meetings

### ⚙️ User Settings
- Profile management
- Password change

---

## 🛠️ Tech Stack

| Layer       | Technology                              |
|-------------|------------------------------------------|
| Frontend    | React 19, React Router v7, Tailwind CSS  |
| UI Library  | Radix UI, MUI, Lucide Icons              |
| Backend     | Spring Boot 3.4, Spring Security, JWT    |
| Database    | PostgreSQL                               |
| Email       | Spring Mail (Gmail SMTP)                 |
| File Export | iText PDF, Apache POI (Excel/Word)       |
| Deployment  | Vercel (frontend)                        |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+
- **Java** 21+
- **PostgreSQL** 14+
- **Maven** 3.9+

---

### Frontend Setup

```bash
cd departement-management-frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env and set REACT_APP_API_URL to your backend URL

# Start the development server
npm start
```

---

### Backend Setup

```bash
cd department-management-backend

# Configure environment
cp .env.example .env
# Edit .env with your PostgreSQL credentials, JWT secret, and email credentials

# Run the application
./mvnw spring-boot:run
```

> The application seeds departments automatically on first run.
> Database tables are created/updated automatically via Hibernate (`ddl-auto=update`).

---

### Environment Variables

#### Frontend (`.env`)
| Variable            | Description                        |
|---------------------|------------------------------------|
| `REACT_APP_API_URL` | Backend API base URL               |

#### Backend (`.env`)
| Variable                | Description                            |
|-------------------------|----------------------------------------|
| `PGHOST`                | PostgreSQL host (production)           |
| `PGPORT`                | PostgreSQL port                        |
| `PGDATABASE`            | Database name                          |
| `PGUSER`                | Database user                          |
| `PGPASSWORD`            | Database password                      |
| `APPLICATION_JWT_SECRET`| 256-bit hex secret for JWT signing     |
| `MAIL_USERNAME`         | Gmail address for sending emails       |
| `MAIL_PASSWORD`         | Gmail App Password                     |

> ⚠️ Never commit your `.env` files. Both are listed in `.gitignore`.

---

## 📁 Project Structure

```
departement-management/
├── departement-management-frontend/   # React application
│   ├── src/
│   │   ├── components/                # Shared UI components
│   │   ├── layouts/                   # Header, Footer, Layout
│   │   ├── pages/                     # Route-level page components
│   │   │   ├── Auth/
│   │   │   ├── ChargeHoraire/
│   │   │   ├── Commande/
│   │   │   ├── config/                # Filière / Module / Enseignant
│   │   │   ├── Reunion/
│   │   │   └── settings/
│   │   └── services/                  # API service layer
│   └── public/
│
└── department-management-backend/     # Spring Boot application
    └── src/main/java/com/university/deptmgmt/
        ├── config/                    # Security & CORS config
        ├── controller/                # REST controllers
        ├── dto/                       # Data Transfer Objects
        ├── filter/                    # JWT filter
        ├── model/                     # JPA entities
        ├── repository/                # Spring Data repositories
        └── service/                   # Business logic
```

---

## 🔒 Security Notes

- Passwords are hashed with **BCrypt**
- JWT tokens are stateless and stored in `localStorage`
- CORS is restricted to the configured frontend origin
- All protected routes require a valid JWT
- Email verification is required before login
- Stack traces are never exposed in API error responses

---

## 📄 License

This project is for educational and portfolio purposes.

---

## 👤 Author

Built by **Emma** — Computer Science student at FST Beni Mellal, Université Sultan Moulay Slimane.
