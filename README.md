# React_FastAPI_Auth

A Full-Stack Login Website with Authentication System using React + FastAPI + PostgreSQL.

## Technology stack

| Layer | Technology |
| ----- | ---------- |
| Frontend | React + Vite |
| Routing | React Router |
| Styling | CSS |
| Backend | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy (async) |
| Migrations | Alembic |
| Authentication | OAuth2 Password Flow + JWT |
| Password security | Argon2 hashing |

## Features we're going to implement

A. Registration page

- Username, email, password and confirm password.
- No empty submissions.
- Password strength validation.
- Password and confirm-password matching.
- Duplicate username detection.
- Duplicate email detection.
- Email format validation.
- Password hashing before database storage.
- Clear, field-specific error messages.

B. Login page

- Login using username and password.
- Empty-field validation.
- Incorrect username/password error.
- JWT access-token generation.
- Successful login redirects to dashboard.

C. Protected dashboard

- Only authenticated users can access it.
- Direct dashboard access without authentication redirects to login.
- Display the authenticated user's information.
- Logout button.
- Logout clears the stored authentication token and redirects to login.

D. Backend security

- Password hashing using Argon2.
- JWT generation and verification.
- OAuth2 password bearer authentication.
- Protected API endpoints.
- Database-level uniqueness constraints.
- Environment variables for secrets.
- Proper HTTP status codes and error responses.

## Application architecture

## Backend project structure

    React_FastAPI_Auth
    ├── backend
    └── frontend

## Development roadmap

| Phase | Implementation |
| ----- | -------------- |
| 1. Setup | Project folders, Python environment, React + Vite |
| 2. FastAPI basics | Application, routes, request/response |
| 3. PostgreSQL | Database connection and SQLAlchemy |
| 4. Registration | User model, schemas, validation |
| 5. Password security | Hashing and verification |
| 6. Login | OAuth2 and JWT |
| 7. React frontend | Registration and login pages |
| 8. Protected routes | Dashboard and authentication checks |
| 9. Logout | Token clearing and redirection |
| 10. Testing | Test the complete application |
