# Task Manager

A full-stack Task Manager application built with **NestJS**, **Nuxt 3**, **PostgreSQL**, **Prisma**, **Docker**, and **Socket.IO**.

## Features

* User authentication with JWT
* User registration
* Email verification
* Forgot & Reset Password
* Task management

  * Create tasks
  * Update task status
  * Filter tasks
* Personal notes
* Real-time chat using Socket.IO
* REST API
* PostgreSQL database
* Prisma ORM
* Docker Compose support
* Automatic database migrations
* Automatic database seeding

---

# Tech Stack

## Frontend

* Nuxt 3
* Vue 3
* TypeScript
* Pinia
* Vuetify
* VueUse
* Socket.IO Client

## Backend

* NestJS
* Prisma ORM
* PostgreSQL
* Passport.js
* JWT Authentication
* Nodemailer
* Socket.IO

## DevOps

* Docker
* Docker Compose
* PostgreSQL 16

---

# Project Structure

```text
Project/
│
├── task-manager-nuxt/          # Nuxt 3 Frontend
├── gamehub-task-manager-api/   # NestJS Backend
├── docker-compose.yml
└── README.md
```

---

# Requirements

* Node.js 22+
* npm
* Docker
* Docker Compose

---

# Running the Project with Docker

Build and start all services:

```bash
docker compose up --build
```

This command will automatically:

* Build the frontend
* Build the backend
* Start PostgreSQL
* Apply Prisma migrations
* Seed the database (only if it's empty)
* Start the application

---

# Application URLs

Frontend

```text
http://localhost:3000
```

Backend

```text
http://localhost:8080
```

---

# Demo Accounts

The seed script automatically creates the following users.

| Role          | Email                 | Password       |
| ------------- | --------------------- | -------------- |
| Administrator | `admin@example.com`   | `Password123!` |
| User          | `michael@example.com` | `Password123!` |
| User          | `emily@example.com`   | `Password123!` |
| User          | `david@example.com`   | `Password123!` |
| User          | `sarah@example.com`   | `Password123!` |
| User          | `james@example.com`   | `Password123!` |
You can log in with any of the accounts above after running the seed.

---

# Environment Variables

## Backend (.env)

```env
PORT=8080

NODE_ENV=production

DATABASE_URL=postgresql://postgres:postgres@database:5432/taskmanager

DIRECT_URL=postgresql://postgres:postgres@database:5432/taskmanager

JWT_SECRET=your_super_secret_key

APP_URL=http://localhost:3000

SMTP_USER=your_email@gmail.com

SMTP_PASS=your_gmail_app_password
```

### Environment Variable Explanation

| Variable       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `DATABASE_URL` | Prisma runtime database connection.                   |
| `DIRECT_URL`   | Direct database connection used by Prisma migrations. |
| `JWT_SECRET`   | Secret key used to sign JWT tokens.                   |
| `APP_URL`      | Frontend application URL used in email links.         |
| `SMTP_USER`    | Gmail address used for sending emails.                |
| `SMTP_PASS`    | Gmail App Password (not your Gmail password).         |

Generate a JWT secret:

```bash
openssl rand -hex 32
```

---

# Frontend Runtime Configuration

Docker automatically provides:

```yaml
environment:
  NUXT_PUBLIC_BASEURL: http://backend:8080
```

Inside Nuxt:

```ts
const config = useRuntimeConfig()

config.public.BASEURL
```

---

# Running without Docker

## Install Dependencies

Backend

```bash
cd gamehub-task-manager-api
npm install
```

Frontend

```bash
cd task-manager-nuxt
npm install
```

---

## Create Database

Create a PostgreSQL database named:

```text
taskmanager
```

---

## Run Prisma

Generate Prisma Client

```bash
npx prisma generate
```

Run migrations

```bash
npx prisma migrate dev
```

Seed the database

```bash
npx prisma db seed
```

---

## Start the Backend

```bash
npm run start:dev
```

---

## Start the Frontend

```bash
npm run dev
```

---

# Docker Services

## frontend

Nuxt 3 application.

Port:

```text
3000
```

---

## backend

NestJS REST API.

Responsible for:

* Authentication
* Users
* Tasks
* Notes
* Chat
* Email
* Prisma

Port:

```text
8080
```

---

## database

PostgreSQL 16

Persistent data is stored in the Docker volume:

```text
postgres_data
```

---

# Database Commands

Generate Prisma Client

```bash
npx prisma generate
```

Create a migration

```bash
npx prisma migrate dev --name init
```

Deploy migrations

```bash
npx prisma migrate deploy
```

Seed database

```bash
npx prisma db seed
```

Open Prisma Studio

```bash
npx prisma studio
```

Reset database

```bash
npx prisma migrate reset
```

---

# Seed Data

The seed automatically creates:

* 3 users
* 10 sample tasks
* 3 notes

The seed is idempotent, meaning it only inserts the demo data if the database is empty.

---

# Authentication

Uses JWT authentication.

Example endpoints:

```text
POST /api/auth/login

GET /api/auth/me
```

Authorization header:

```text
Authorization: Bearer <your_token>
```

---

# API Modules

* Authentication
* Users
* Tasks
* Notes
* Games
* Genres
* Chat

---

# Socket.IO

Socket.IO runs through the backend.

Client example:

```ts
const socket = io("http://localhost:8080");
```

---

# Useful Commands

Build backend

```bash
npm run build
```

Build frontend

```bash
npm run build
```

Run tests

```bash
npm test
```

Lint

```bash
npm run lint
```

---

# Production Deployment

Recommended stack:

* Nuxt 3
* NestJS
* PostgreSQL
* Docker
* Nginx
* Let's Encrypt

Deploy:

```bash
docker compose up -d --build
```

---

# Troubleshooting

## Prisma cannot connect

* Verify PostgreSQL is running.
* Check `DATABASE_URL`.
* Verify the database exists.

---

## Docker cannot connect

Check Docker:

```bash
docker ps
```

---

## Port already in use

Default ports:

* Frontend: **3000**
* Backend: **8080**
* PostgreSQL: **5432**

---

## Reset Everything

```bash
docker compose down -v
docker compose up --build
```

This removes all containers, volumes, and recreates the database from scratch.

---

# Future Improvements

* Refresh Tokens
* OAuth (Google/GitHub)
* File Uploads
* User Avatars
* Admin Dashboard
* Task Categories
* Search
* Pagination
* Rate Limiting
* Unit Tests
* End-to-End Tests
* CI/CD Pipeline

---

# License

MIT
