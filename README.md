# Juba University Management System — Backend

API for the Student Records & Enrollment module. Node.js + Express + PostgreSQL.

## 1. Prerequisites
- Node.js 18+
- A PostgreSQL database (free options: [Supabase](https://supabase.com), [Neon](https://neon.tech), [Railway](https://railway.app))

## 2. Setup
```bash
cd juba-ums-backend
npm install
cp .env.example .env
```
Edit `.env` and set `DATABASE_URL` to your Postgres connection string, and `JWT_SECRET` to a long random string.

## 3. Create the database schema
```bash
npm run migrate
```
This runs the SQL files in `/migrations` against your database.

## 4. Create your first admin user
Start the server first (`npm start`), then:
```bash
curl -X POST http://localhost:4000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@juba.edu","password":"changeme123","role":"admin"}'
```

## 5. Log in to get a token
```bash
curl -X POST http://localhost:4000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@juba.edu","password":"changeme123"}'
```
Copy the `token` from the response. Send it as `Authorization: Bearer <token>` on all other requests.

## 6. Run the server
```bash
npm run dev     # with auto-reload
# or
npm start
```
Server runs on `http://localhost:4000` by default. Health check: `GET /api/health`.

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Create a user |
| POST | /api/auth/login | Get a JWT token |
| GET/POST | /api/departments | List / create departments |
| GET/POST | /api/programs | List / create programs |
| GET/POST | /api/courses | List / create courses |
| GET/POST | /api/terms | List / create academic terms |
| GET/POST/PUT/DELETE | /api/students | Full student record CRUD |
| GET/POST/PUT | /api/enrollments | Enroll students in a program/term |

All routes except `/api/auth/*` require the `Authorization: Bearer <token>` header.

## Next steps
- Add `course_registrations` routes (schema already includes the table) once you're ready for course-level registration, not just program enrollment.
- Add role checks (`requireRole('admin')`) to routes that should be admin-only, e.g. deleting students.
- Deploy: Railway or Render both auto-deploy from a GitHub repo and can host the Postgres DB too.
- Build a frontend (React) that calls these endpoints — see the prototype provided alongside this backend for the intended UI/flow.
