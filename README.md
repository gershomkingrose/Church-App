# ChurchFlow API

Multi-tenant REST API for running a church: members, ministries, attendance, donors and donations, with JWT
authentication. Each church is a tenant, and every request is scoped to the tenant in the signed-in user's token.

**Stack:** Java 21 · Spring Boot 3.2 · Spring Security (stateless JWT, BCrypt) · Spring Data JPA · PostgreSQL ·
Docker

Frontend: [churchapp-ui](https://github.com/gershomkingrose/churchapp-ui) (React + Vite).

## Features

- **Authentication** - register and log in at `/api/auth/*`; every other endpoint needs a `Bearer` JWT.
- **Multi-tenancy** - the token carries the tenant ID and role; a `ThreadLocal` tenant context keeps queries
  inside the caller's church.
- **Modules** - members, ministries (with ministry members), attendance, donors, donations and a dashboard.
- **Consistent errors** - a global exception handler returns one response shape for business errors, access
  denied and unexpected failures.
- **CORS** limited to the configured frontend origins.

## API

| Area | Base path |
|---|---|
| Auth | `/api/auth` (`POST /register`, `POST /login`) |
| Members | `/api/members` |
| Ministries | `/api/ministries` (+ `/{id}/members`) |
| Attendance | `/api/attendance` |
| Donors | `/api/donors` |
| Donations | `/api/donations` |
| Dashboard | `/api/dashboard` |

## Run locally

Requires Java 21 and PostgreSQL.

```bash
export DATABASE_URL=jdbc:postgresql://localhost:5432/churchflow
export DB_USERNAME=postgres
export DB_PASSWORD=your-db-password
export JWT_SECRET=$(openssl rand -hex 32)
mvn spring-boot:run
```

Or with Docker:

```bash
docker build -t churchflow .
docker run -p 8080:8080 -e DATABASE_URL=... -e DB_USERNAME=... -e DB_PASSWORD=... -e JWT_SECRET=... churchflow
```

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `DATABASE_URL` | JDBC URL | `jdbc:postgresql://localhost:5432/churchflow` |
| `DB_USERNAME` / `DB_PASSWORD` | Database login | `postgres` / dev default |
| `JWT_SECRET` | HMAC key for signing tokens (32+ bytes) | dev default - **always set this outside local dev** |
| `JWT_EXPIRATION_MS` | Token lifetime | `86400000` (24 h) |
| `CORS_ALLOWED_ORIGINS` | Comma-separated frontend origins | `http://localhost:5173` |
| `PORT` | HTTP port | `8080` |
