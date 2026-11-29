# Department Management — Frontend

React SPA for the University Department Management System.

> The root [README](../README.md) covers the full project setup. This file focuses on the frontend only.

---

## Tech Stack

- **React 19** (Create React App)
- **React Router v7**
- **Tailwind CSS 3**
- **Radix UI** + **MUI** component libraries
- **Axios / Fetch** API layer
- **Lucide** & **React Icons**
- **xlsx** — Excel import/export in the browser

---

## Project Structure

```
src/
├── components/       # Reusable UI (modals, toasts, tables)
│   ├── ui/            # Radix-based primitives (button, card, select, ...)
│   └── tables/        # Data table components (Enseignant, Filiere, Module, ...)
├── layouts/           # Header, Footer, main layout, navigation config
├── pages/             # Route-level components
│   ├── Auth/          # Login, register, verify, password reset
│   ├── config/        # Filière / Module / Enseignant management
│   ├── ChargeHoraire/ # Teaching loads, assignments, reports
│   ├── Commande/      # Supply orders
│   ├── Reunion/        # Meetings and minutes (PV)
│   └── settings/       # Profile, logout
├── services/          # Centralized API calls (auth, filiere, module, ...)
└── lib/               # Utilities
```

---

## Running Locally

```bash
# 1. Install dependencies
npm install

# 2. Configure the backend URL
cp .env.example .env
# Set REACT_APP_API_URL=http://localhost:8080/api

# 3. Start the dev server
npm start
```

The app runs on `http://localhost:3000`.

> The backend must be running first — see [backend README](../department-management-backend/README.md).

---

## Environment Variables

| Variable            | Description                          |
|---------------------|--------------------------------------|
| `REACT_APP_API_URL` | Base URL of the backend REST API     |

---

## Build

```bash
npm run build
```

Outputs an optimized production bundle to `build/`, deployable to any static host (Vercel, Netlify, etc.).

---

## Key Features

- Multi-step registration flow (personal info → password → department)
- JWT stored in `localStorage`, sent via `Authorization` header
- Protected routes via a route guard in `App.js`
- Excel bulk import for filieres, modules, and teachers
- French/English UI text for the university context (FST Beni Mellal)
