# JSW Backend API

Express + TypeScript REST API for the JSW application. Handles authentication, user management, chunked file storage, and Excel processing via an external FastAPI ML service.

**Base URL:** `http://localhost:5050` (default local port)

All API routes are versioned under **`/api/v1`**.

---

## Table of contents

- [Overview](#overview)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Database](#database)
- [Authentication](#authentication)
- [API reference](#api-reference)
  - [Health](#health)
  - [Auth](#auth)
  - [Users](#users)
  - [Files](#files)
- [Chunked file upload](#chunked-file-upload)
- [Excel ML integration](#excel-ml-integration)
- [Pagination](#pagination)
- [Error handling](#error-handling)
- [Interactive API docs](#interactive-api-docs)
- [Background jobs](#background-jobs)
- [Testing](#testing)
- [Docker](#docker)
- [Scripts reference](#scripts-reference)

---

## Overview

The backend provides:

- **JWT authentication** — login and protected routes via Bearer tokens
- **User management** — bulk create, list, profile update, and soft delete
- **Chunked file uploads** — resumable multi-part uploads with automatic merge on completion
- **File lifecycle** — list, download, soft delete, and ownership checks per user
- **Excel processing** — forward spreadsheets to a FastAPI ML service and stream the processed workbook back
- **OpenAPI documentation** — Swagger UI for exploring and testing endpoints

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js 20 |
| Language | TypeScript (ES modules) |
| Framework | Express 4 |
| ORM | Prisma 6 + PostgreSQL 16 |
| Auth | JWT (`jsonwebtoken`) + bcrypt |
| Validation | express-validator |
| File uploads | multer (in-memory) |
| API docs | OpenAPI 3 + Swagger UI |
| Scheduling | node-cron |
| Testing | Jest + ts-jest |

---

## Architecture

```mermaid
flowchart LR
  Client[Client / Frontend]
  API[Express API<br/>/api/v1]
  DB[(PostgreSQL)]
  FS[Local disk<br/>uploads/]
  ML[FastAPI ML service<br/>excel-ml]

  Client -->|REST + JWT| API
  API --> DB
  API --> FS
  API -->|POST /process-excel| ML
```

On startup the server:

1. Ensures upload directories exist under `uploads/`
2. Initializes cron jobs (daily file cleanup)
3. Listens on `PORT` (default `5050`)

---

## Project structure

```
backend/
├── prisma/
│   ├── schema.prisma       # Database models (User, File)
│   └── migrations/         # SQL migration history
├── src/
│   ├── index.ts            # Server entry point
│   ├── app.ts              # Express app, middleware, route mounting
│   ├── config/             # env.ts, database.ts
│   ├── controllers/        # Request handlers
│   ├── services/           # Business logic
│   ├── routes/             # Route definitions + validators
│   ├── middleware/         # auth, errorHandler
│   ├── lib/                # pagination, hashing, file paths, ML forward
│   ├── jobs/               # Cron scheduler
│   └── openapi/            # OpenAPI spec
├── uploads/                # Runtime file storage (gitignored)
│   ├── temp/               # In-progress chunked uploads
│   └── files/{userId}/     # Finalized files
├── Dockerfile
├── docker-entrypoint.sh    # migrate + start (production)
└── .env.example
```

---

## Getting started

### Prerequisites

- Node.js 20+
- PostgreSQL 16 (local or Docker)
- For Excel ML features: FastAPI service running (see repo `excel-ml/` or Docker Compose)

### 1. Install dependencies

```bash
cd backend
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your database URL and a strong `JWT_SECRET`.

### 3. Start PostgreSQL and run migrations

From `backend/`:

```bash
npm run db:all
```

This starts Postgres via Docker Compose (if available) and applies migrations.

Or step by step:

```bash
npm run db:postgres   # Start Postgres only
npm run db:setup      # Apply migrations
```

### 4. Run the dev server

```bash
npm run dev
```

The API listens at `http://localhost:5050`.

---

## Environment variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string |
| `JWT_SECRET` | Yes (prod) | `dev-only-change-in-production` | Secret for signing JWTs |
| `JWT_EXPIRES_IN` | No | `7d` | Token lifetime (e.g. `7d`, `24h`) |
| `PORT` | No | `5050` | HTTP listen port |
| `NODE_ENV` | No | `development` | `development` or `production` |
| `FASTAPI_URL` | No | `http://127.0.0.1:8000` | Base URL of the Excel ML service |
| `FASTAPI_TIMEOUT_MS` | No | `120000` | Timeout for ML requests (ms) |
| `FILE_SIZE_LIMIT` | No | `20971520` (20 MB) | Max total file size for chunked uploads |
| `CHUNK_SIZE_LIMIT` | No | `1048576` (1 MB) | Max size per upload chunk |

See `.env.example` for a ready-to-copy template.

---

## Database

### Models

**User** — accounts with soft delete and audit fields (`createdBy`, `updatedBy`, `deletedBy`).

**File** — metadata for uploaded files. Status: `UPLOADED` or `DELETED`. Binary content is stored on disk, not in the database.

### Common commands

```bash
npm run prisma:generate        # Regenerate Prisma client
npm run prisma:migrate         # Create/apply dev migrations
npm run prisma:migrate:deploy  # Apply migrations (CI/production)
```

---

## Authentication

Protected routes require a JWT in the `Authorization` header:

```
Authorization: Bearer <token>
```

Obtain a token from `POST /api/v1/auth/login`. Tokens expire based on `JWT_EXPIRES_IN`.

**Error responses**

| Status | Meaning |
|--------|---------|
| `401` | Missing, invalid, or expired token |
| `403` | Authenticated but not allowed (e.g. accessing another user's file) |

---

## API reference

Unless noted, JSON request/response bodies use `Content-Type: application/json`.

### Health

#### `GET /api/v1/health`

Liveness check. No authentication required.

**Response `200`**

```json
{ "status": "ok" }
```

---

### Auth

#### `POST /api/v1/auth/login`

Authenticate with email and password.

**Request body**

```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

**Response `200`**

```json
{
  "user": {
    "id": "uuid",
    "name": "Jane Doe",
    "email": "user@example.com",
    "isActive": true
  },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

| Status | Description |
|--------|-------------|
| `400` | Validation failed |
| `401` | Invalid email or password |

---

#### `GET /api/v1/auth/me`

Returns the authenticated user's profile. **Requires auth.**

**Response `200`**

```json
{
  "user": {
    "id": "uuid",
    "name": "Jane Doe",
    "email": "user@example.com",
    "isActive": true
  }
}
```

| Status | Description |
|--------|-------------|
| `401` | Unauthorized |
| `404` | Account not found or inactive |

---

### Users

All user routes require authentication.

#### `GET /api/v1/users`

List active users (paginated). Soft-deleted users are excluded.

**Query parameters**

| Param | Default | Max | Description |
|-------|---------|-----|-------------|
| `page` | `1` | — | 1-based page index |
| `limit` | `20` | `100` | Items per page |

**Response `200`**

```json
{
  "users": [
    {
      "id": "uuid",
      "name": "Jane Doe",
      "email": "user@example.com",
      "isActive": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 2,
    "totalPages": 1
  }
}
```

---

#### `POST /api/v1/users`

Bulk create users. The body **must be a JSON array** (even for a single user).

**Request body**

```json
[
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "password": "securepass123",
    "isActive": true
  }
]
```

| Field | Required | Rules |
|-------|----------|-------|
| `email` | Yes | Valid email |
| `password` | Yes | Min 8 characters |
| `name` | No | Non-empty if provided |
| `isActive` | No | Boolean, defaults to `true` |

**Response**

| Status | Meaning |
|--------|---------|
| `201` | All users created |
| `207` | Partial success — some created, some failed |
| `400` | Validation failed or all creations failed |

```json
{
  "created": [{ "id": "uuid", "name": "Jane Doe", "email": "jane@example.com", "isActive": true }],
  "failed": [
    { "index": 1, "email": "dup@example.com", "name": "Bob", "reason": "Email already registered" }
  ],
  "summary": { "total": 2, "succeeded": 1, "failed": 1 }
}
```

---

#### `GET /api/v1/users/:id`

Get one active user by UUID.

**Response `200`**

```json
{
  "user": {
    "id": "uuid",
    "name": "Jane Doe",
    "email": "user@example.com",
    "isActive": true
  }
}
```

| Status | Description |
|--------|-------------|
| `400` | Invalid UUID |
| `404` | User not found |

---

#### `PATCH /api/v1/users/me`

Update the current user's profile. At least one field is required.

**Request body** (all optional)

```json
{
  "name": "New Name",
  "email": "newemail@example.com",
  "password": "newpassword123"
}
```

**Response `200`** — `{ "user": { ... } }`

| Status | Description |
|--------|-------------|
| `400` | Validation failed or no fields provided |
| `409` | Email already in use |

---

#### `DELETE /api/v1/users/me`

Soft-delete the current user (`isActive: false`, `deletedAt` set).

**Response `200`**

```json
{
  "message": "User deleted",
  "user": { "id": "uuid", "name": "...", "email": "...", "isActive": false }
}
```

---

### Files

All file routes require authentication. Users can only access their own files.

#### `POST /api/v1/files/upload`

Upload a file chunk. The server merges chunks automatically when all parts are received. See [Chunked file upload](#chunked-file-upload) for the full flow.

**Content-Type:** `multipart/form-data`

| Field | Type | Description |
|-------|------|-------------|
| `data` | file | Chunk binary (max 1 MB per chunk by default) |
| `file_id` | UUID | Client-generated ID for this upload session |
| `chunk_index` | integer | 0-based index of this chunk |
| `total_chunks` | integer | Total number of chunks |
| `original_name` | string | Original filename (e.g. `report.xlsx`) |
| `mime_type` | string | MIME type |

**Response `202`** — chunk accepted, upload in progress

```json
{
  "completed": false,
  "progress": { "received": 3, "total": 10, "percentage": 30 }
}
```

**Response `201`** — all chunks received, file finalized

```json
{
  "completed": true,
  "file": {
    "id": "uuid",
    "userId": "uuid",
    "originalName": "report.xlsx",
    "sizeBytes": 524288,
    "mimeType": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    "status": "UPLOADED",
    "createdAt": "2026-06-03T10:00:00.000Z",
    "updatedAt": "2026-06-03T10:00:00.000Z"
  }
}
```

| Status | Description |
|--------|-------------|
| `400` | Validation failed or inconsistent chunks |
| `403` | `file_id` belongs to another user |
| `413` | Total file size exceeds limit (default 20 MB) |

---

#### `GET /api/v1/files`

List the authenticated user's uploaded files (paginated). Supports `page` and `limit` query params.

**Response `200`**

```json
{
  "files": [ { "id": "uuid", "originalName": "...", "status": "UPLOADED", ... } ],
  "meta": { "page": 1, "limit": 20, "total": 5, "totalPages": 1 }
}
```

---

#### `GET /api/v1/files/:id`

Get file metadata by ID.

**Response `200`** — `{ "file": { ... } }`

---

#### `GET /api/v1/files/:id/download`

Download the file binary. Response includes `Content-Disposition: attachment` and the stored `Content-Type`.

---

#### `POST /api/v1/files/:id/send-to-model`

Send a stored spreadsheet (`.xls` / `.xlsx`) to the FastAPI ML service. The original file on disk is unchanged.

**Response `200`** — processed workbook (binary attachment)

| Status | Description |
|--------|-------------|
| `400` | File is not a spreadsheet |
| `502` | FastAPI processing failed — `{ "message": "...", "detail": "..." }` |
| `504` | FastAPI request timed out |

---

#### `DELETE /api/v1/files/:id`

Soft-delete a file (`status: DELETED`, `deletedAt` set). The file record remains in the database.

**Response `200`**

```json
{
  "message": "File deleted successfully",
  "file": { "id": "uuid", "status": "DELETED", ... }
}
```

---

## Chunked file upload

Large files are uploaded in multiple requests. The client is responsible for splitting the file and tracking progress.

```
┌─────────┐     POST /api/v1/files/upload (chunk 0..N-1)     ┌─────────┐
│ Client  │ ─────────────────────────────────────────────────► │ Server  │
│         │ ◄── 202 { completed: false, progress } ────────── │         │
│         │ ◄── 201 { completed: true, file }  (last chunk) ── │         │
└─────────┘                                                    └─────────┘
```

**Client responsibilities**

1. Generate a UUID (`file_id`) before the first chunk
2. Split the file into chunks (≤ 1 MB each by default)
3. Send chunks in order with consistent `total_chunks`
4. Re-sending an already-received chunk index is idempotent (returns current progress)

**Server behavior**

- Chunks are stored temporarily under `uploads/temp/{file_id}/`
- When all chunks arrive, they are merged into `uploads/files/{userId}/{file_id}{ext}`
- A `File` record is created in PostgreSQL with status `UPLOADED`
- Temp directory is removed after successful merge

---

## Excel ML integration

Spreadsheet processing is delegated to a separate FastAPI service (`excel-ml` in Docker Compose).

| Backend route | FastAPI endpoint | Purpose |
|---------------|------------------|---------|
| `POST /api/v1/files/:id/send-to-model` | `POST {FASTAPI_URL}/process-excel` | Process a stored spreadsheet |

Configure the ML service URL with `FASTAPI_URL`. Default local value: `http://127.0.0.1:8000`. In Docker Compose the `server` service uses `http://excel-ml:8000`.

---

## Pagination

List endpoints (`GET /api/v1/users`, `GET /api/v1/files`) accept:

| Query | Default | Max |
|-------|---------|-----|
| `page` | `1` | — |
| `limit` | `20` | `100` |

Every paginated response includes a `meta` object:

```json
{
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 42,
    "totalPages": 3
  }
}
```

---

## Error handling

Errors are returned as JSON:

```json
{
  "message": "Human-readable error description"
}
```

Validation errors include an `errors` array (express-validator format):

```json
{
  "message": "Validation failed",
  "errors": [
    { "type": "field", "msg": "Valid email is required", "path": "email", "location": "body" }
  ]
}
```

In non-production environments, `500` responses may include a `stack` trace for debugging.

**Common HTTP status codes**

| Code | Usage |
|------|-------|
| `400` | Bad request / validation |
| `401` | Authentication required or failed |
| `403` | Forbidden (wrong owner) |
| `404` | Resource not found |
| `409` | Conflict (duplicate email) |
| `413` | Payload too large |
| `502` | Upstream ML service error |
| `504` | Upstream ML service timeout |

---

## Interactive API docs

Swagger UI is available when the server is running:

| Resource | URL |
|----------|-----|
| Swagger UI | [`http://localhost:5050/api/v1/docs`](http://localhost:5050/api/v1/docs) |
| OpenAPI JSON | [`http://localhost:5050/api/v1/docs/openapi.json`](http://localhost:5050/api/v1/docs/openapi.json) |

Use **Authorize** in Swagger UI with a Bearer token from login to call protected endpoints.

---

## Background jobs

A cron job runs daily at **12:00 AM IST** (`Asia/Kolkata`):

- Keeps the **50 most recent** uploaded files globally (by `createdAt`)
- Soft-deletes older file records and removes their files from disk

Logs are prefixed with `[Cron]` and `[Cleanup]`.

---

## Testing

```bash
npm test              # Run all tests
npm run test:coverage # Run with coverage report
```

Tests cover auth middleware, file routes, pagination, file path utilities, and file service logic.

---

## Docker

Build and run as part of the full stack from the repository root:

```bash
docker compose up --build
```

The `server` service:

- Exposes port **5050**
- Runs migrations on startup via `docker-entrypoint.sh`
- Mounts `./backend/uploads` for persistent file storage
- Waits for Postgres and `excel-ml` health checks before starting

Production image: multi-stage build on `node:20-alpine`, compiles TypeScript to `dist/`.

---

## Scripts reference

| Script | Description |
|--------|-------------|
| `npm run dev` | Start dev server with hot reload (`tsx watch`) |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run compiled production server |
| `npm run lint` | ESLint |
| `npm run format` | Prettier write |
| `npm run db:postgres` | Start Postgres via Docker Compose |
| `npm run db:setup` | Apply migrations |
| `npm run db:all` | Start Postgres + apply migrations |
| `npm run prisma:generate` | Generate Prisma client |
| `npm run prisma:migrate` | Dev migrations |
| `npm run prisma:migrate:deploy` | Deploy migrations (prod/CI) |
