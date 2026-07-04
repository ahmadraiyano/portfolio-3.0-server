# Personal Portfolio — Backend API

A Node.js + Express + TypeScript REST API powering a full-stack developer portfolio.

It handles projects, contact messages, authentication, and admin management, backed by PostgreSQL (Prisma ORM) and secured using Firebase Authentication + JWT-based sessions.

---

## Architecture

```
Frontend (React) ──▶ Express API ──▶ PostgreSQL (Prisma)
                         ▲
                         │
        Firebase Auth → Firebase Admin → JWT (API sessions)
```

- Firebase handles login identity verification
- Backend issues its own JWT for API access
- Prisma manages all database interactions with full type safety

---

## Tech Stack

| Layer      | Tech                              |
|------------|------------------------------------|
| Runtime    | Node.js                            |
| Framework  | Express.js                         |
| Language   | TypeScript                         |
| Database   | PostgreSQL                         |
| ORM        | Prisma                             |
| Validation | Zod                                |
| Auth       | Firebase Admin + JWT               |
| Dev Tools  | tsx, Postman, Beekeeper Studio      |

---

## Backend Structure

```
server/
├── prisma/
│   ├── schema.prisma      # Database models (Project, ContactMessage)
│   └── seed.ts            # Seed sample projects
│
├── src/
│   ├── config/            # Prisma client, Firebase Admin init
│   ├── controllers/       # Route logic
│   ├── routes/            # API routes
│   ├── middlewares/       # JWT auth, error handler, validation
│   ├── validators/        # Zod schemas
│   ├── utils/             # Helpers (ApiError, ApiResponse)
│   └── types/             # Express type extensions
```

---

## Authentication Flow (Important)

1. User logs in via Firebase (frontend)
2. Firebase returns an ID token
3. Client sends token → `POST /api/auth/login`
4. Backend:
   - Verifies token using Firebase Admin SDK
   - Validates admin email (`ADMIN_EMAIL`)
   - Issues its own JWT
5. JWT is used for all protected routes

> 👉 Firebase is only used for identity verification
> 👉 Backend controls all API security via JWT

---

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database (local, Neon, or Supabase)
- Firebase project

### 1. Install Dependencies

```bash
cd server
npm install
```

### 2. Environment Setup

```bash
cp .env.example .env
```

Fill in:

```env
# Database
DATABASE_URL=

# JWT
JWT_SECRET=

# Admin
ADMIN_EMAIL=

# Firebase Admin SDK
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

# Server
PORT=5000
CLIENT_URL=http://localhost:5173
```

### 3. Prisma Setup

```bash
npx prisma generate
npx prisma migrate dev --name init
npm run seed
```

### 4. Run Development Server

```bash
npm run dev
```

Server runs at: `http://localhost:5000`

---

## Available Scripts

| Script              | Description                     |
|---------------------|----------------------------------|
| `npm run dev`       | Start dev server (tsx watch)     |
| `npm run build`     | Build TypeScript to `/dist`      |
| `npm start`         | Run production build             |
| `npm run seed`      | Seed database with sample projects |
| `npm run typecheck` | Type check without building      |

---

## API Reference

### Public Routes

| Method | Endpoint                  | Description                        |
|--------|----------------------------|-------------------------------------|
| GET    | `/api/projects`            | Get all projects                    |
| GET    | `/api/projects/:idOrSlug`  | Get single project                  |
| POST   | `/api/contact`             | Submit contact form                 |
| POST   | `/api/auth/login`          | Exchange Firebase token for JWT      |

### Protected Routes (JWT Required)

| Method | Endpoint             | Description               |
|--------|------------------------|----------------------------|
| POST   | `/api/projects`        | Create project             |
| PUT    | `/api/projects/:id`    | Update project              |
| DELETE | `/api/projects/:id`    | Delete project              |
| GET    | `/api/contact`         | Get contact messages        |
| GET    | `/api/auth/me`         | Get admin profile           |

---

## Database (Prisma)

Main models:

- `Project`
- `ContactMessage`

After changing schema:

```bash
npx prisma migrate dev
npx prisma generate
```

---

## Deployment

### 1. Database (Neon)

- Create DB: [Neon](https://neon.tech)
- Copy connection string → `DATABASE_URL`

### 2. Backend Hosting (Render)

- Deploy on Render: [Render](https://render.com)

Build command:

```bash
npm install && npx prisma generate && npx prisma migrate deploy && npm run build
```

Start command:

```bash
npm start
```

Add all environment variables in the Render dashboard.

---

## Common Issues

**API not reachable**
- Check `PORT`
- Ensure backend is running
- Verify frontend `VITE_API_BASE_URL`

**Prisma errors**
```bash
npx prisma generate
```

**Firebase auth failing**
- Verify private key formatting (`\n` must remain intact)
- Check `ADMIN_EMAIL`

**CORS errors**
- Ensure `CLIENT_URL` matches frontend origin exactly

---

## Notes

- Backend is fully type-safe (TypeScript + Prisma)
- No direct Firebase dependency in runtime requests after login
- Designed to be frontend-agnostic (can work with any client)