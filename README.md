# ClinicBook

**Full-Stack Clinic Appointment Booking & Management Platform**

ClinicBook is an academic software engineering project focused on developing a clinic appointment booking and management platform.

The project is organized into two main parts:

- **Backend:** An existing ASP.NET Core Web API built with .NET 8.
- **Frontend:** A React application that will be developed and progressively integrated with the existing backend API.

The objective is to bring both applications together into a functional, user-friendly clinic management platform.

---

## 1. Project Objectives

The project aims to develop a platform that will allow:

- Patients to explore available doctors and book appointments.
- Patients to manage their appointments.
- Doctors to access and manage relevant appointment information.
- Administrators to oversee essential clinic information.
- The frontend and backend to communicate through REST API endpoints.
- Real-time updates and notifications to be explored through SignalR integration.

These are project objectives. Their implementation and integration will be documented as development progresses.

---

## 2. Project Structure

```text
ClinicBook/
│
├── backend/
│   ├── ClinicBook.sln
│   ├── README.md
│   ├── SECURITY.md
│   ├── docs/
│   └── src/
│       ├── ClinicBook.Api/
│       └── ClinicBook.Playground/
│
├── frontend/
│   └── React application (under development)
│
├── .gitignore
└── README.md
```

---

## 3. Technology Stack

### Backend

- ASP.NET Core Web API
- .NET 8
- C#
- JWT Authentication
- REST API architecture

### Frontend (planned)

- React
- JavaScript / JSX
- Vite
- React Router
- CSS
- Fetch API

Additional technologies will be documented as they are introduced.

---

## 4. Development Approach

Development will proceed incrementally:

1. Review and understand the existing backend.
2. Establish the frontend project structure.
3. Develop the user interface and reusable components.
4. Integrate frontend services with existing backend endpoints.
5. Implement and test authentication and authorization flows.
6. Develop patient, doctor, and administrative interfaces.
7. Test the complete application and document the results.

Each major development stage will be reviewed and recorded through meaningful Git commits.

---

## 5. Storage and Database Scope

The existing backend uses in-memory storage.

Database integration and persistent data storage are intentionally excluded from the current development phase. They may be explored separately as part of a future learning and development stage.

---

## 6. Running the Applications

Instructions for running the integrated application will be added as the frontend setup and integration are completed.

For the existing backend setup, refer to:

`backend/README.md`

---

## 7. Project Status

**Current stage:** Frontend development and backend integration.

This README will be updated as the project progresses. Implemented features, integration details, setup instructions, and known limitations will be documented based on verified development work.

---

*ClinicBook — Academic Software Engineering Project.*
