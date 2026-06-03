# JSW Frontend

React + TypeScript single-page application for the JSW **Blend Mix** platform. Users sign in, upload and preview Excel workbooks, and send files to the backend for ML processing.

**Dev server:** `http://localhost:5173`

**API base URL:** configured via `VITE_API_URL` (defaults to `http://localhost:5050/api/v1`)

---

## Table of contents

- [Overview](#overview)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Routing](#routing)
- [Authentication](#authentication)
- [State management](#state-management)
- [API integration](#api-integration)
- [Pages](#pages)
- [Excel workflow](#excel-workflow)
- [Styling and theming](#styling-and-theming)
- [Testing](#testing)
- [Docker](#docker)
- [Scripts reference](#scripts-reference)

---

## Overview

The frontend provides:

- **Email/password login** with JWT stored in Redux and `localStorage`
- **Route guards** — guest-only login page and protected app shell
- **Excel playground** — client-side parsing, sheet tabs, and inline cell editing
- **Chunked file upload** — sends workbooks to the backend before model processing
- **Dashboard** — example protected page fetching users via RTK Query

The app talks to the [backend API](../backend/README.md) under `/api/v1`.

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | React 19 |
| Language | TypeScript (+ one legacy `.jsx` page) |
| Build | Vite 6 |
| Routing | React Router 7 |
| State | Redux Toolkit + RTK Query |
| UI | Ant Design 6 |
| Styling | Tailwind CSS 3 |
| Excel parsing | SheetJS (`xlsx`) |
| Testing | Jest + Testing Library |

---

## Architecture

```mermaid
flowchart TB
  Browser[Browser]
  Router[React Router]
  Redux[Redux Store]
  RTK[RTK Query API slice]
  Chunk[chunkUpload service]
  Backend[Backend /api/v1]

  Browser --> Router
  Router --> Redux
  Redux --> RTK
  RTK -->|JSON + JWT| Backend
  Router --> Chunk
  Chunk -->|multipart chunks + JWT| Backend
```

**Bootstrap** (`main.tsx`):

1. Ant Design `ConfigProvider` with shared theme tokens
2. Redux `Provider` with RTK Query middleware
3. `BrowserRouter` wrapping the route tree

---

## Project structure

```
frontend/
├── assets/                 # Static images (e.g. JSW logo)
├── src/
│   ├── main.tsx            # App entry point
│   ├── App.tsx             # Route definitions
│   ├── app/
│   │   └── store.ts        # Redux store configuration
│   ├── features/
│   │   └── auth/           # authSlice + tests
│   ├── services/
│   │   ├── api.ts          # RTK Query API slice
│   │   └── chunkUpload.ts  # Chunked file upload helper
│   ├── hooks/
│   │   └── useAuth.ts      # Auth state selector hook
│   ├── pages/              # Route-level screens
│   ├── components/
│   │   ├── layout/         # Navbar, main shell, login shell
│   │   ├── routing/        # Guards and redirects
│   │   └── excel/          # Workbook table/tabs UI
│   ├── utils/
│   │   └── parseExcelWorkbook.ts
│   └── theme/
│       └── antdConfig.ts   # Ant Design theme overrides
├── index.html
├── vite.config.js
├── tailwind.config.cjs
├── Dockerfile              # Vite build + nginx serve
└── .env.example
```

---

## Getting started

### Prerequisites

- Node.js 20+
- Backend API running (see [backend README](../backend/README.md))

### 1. Install dependencies

```bash
cd frontend
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Set `VITE_API_URL` to your backend API base **including** the version prefix:

```
VITE_API_URL=http://localhost:5050/api/v1
```

### 3. Start the dev server

```bash
npm run dev
```

Open `http://localhost:5173`. Sign in with a valid account created through the backend.

---

## Environment variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_URL` | No | `http://localhost:5050` | Backend API base URL. Should include `/api/v1` (e.g. `http://localhost:5050/api/v1`). Injected at **build time** by Vite. |

Because Vite embeds env vars during `npm run build`, change `VITE_API_URL` and rebuild for production or Docker images.

---

## Routing

| Path | Access | Component | Description |
|------|--------|-----------|-------------|
| `/` | Public | `RootRedirect` | Sends guests to `/login`, signed-in users to `/home` |
| `/login` | Guest only | `Login` | Email/password sign-in |
| `/home` | Protected | `Home` | Excel playground — upload, preview, run model |
| `/dashboard` | Protected | `Dashboard` | User list via RTK Query |
| `/model` | Protected | `Model` | Model results view (in progress) |
| `*` | — | Redirect to `/` | Catch-all |

### Route guards

- **`GuestOnly`** — redirects authenticated users away from `/login` to `/home`
- **`ProtectedLayout`** — redirects unauthenticated users to `/login`, preserving the attempted location in router state
- **`MainLayout`** — shared navbar, logout button, and content area for protected pages

---

## Authentication

### Flow

1. User submits email and password on `/login`
2. `useLoginMutation` calls `POST /api/v1/auth/login`
3. On success, `authSlice` stores `token` and `user` in Redux
4. Token is persisted to `localStorage` under the key `token`
5. User is redirected to `/home`

### Logout

The navbar **Logout** button dispatches `logout()`, which clears Redux auth state and removes the token from `localStorage`.

### Reading auth state

```tsx
import { useAuth } from '../hooks/useAuth';

const { isAuthenticated, token, user } = useAuth();
```

RTK Query automatically attaches `Authorization: Bearer <token>` on API requests when a token is present in the store.

---

## State management

### Redux store

| Slice | Purpose |
|-------|---------|
| `auth` | JWT token and current user |
| `api` (RTK Query) | Server data cache, mutations, loading/error state |

`setupListeners(store.dispatch)` enables refetch-on-focus and refetch-on-reconnect for RTK Query.

### RTK Query endpoints

Defined in `src/services/api.ts`:

| Hook | Method | Path | Description |
|------|--------|------|-------------|
| `useLoginMutation` | `POST` | `/auth/login` | Authenticate |
| `useRegisterMutation` | `POST` | `/auth/register` | Register (defined, no UI yet) |
| `useGetUsersQuery` | `GET` | `/users` | List users (used on Dashboard) |

Paths are relative to `VITE_API_URL`. With the recommended env value, a login request resolves to `POST http://localhost:5050/api/v1/auth/login`.

---

## API integration

### RTK Query (JSON endpoints)

Used for login and the dashboard user list. The shared `fetchBaseQuery` reads the JWT from Redux and sets the `Authorization` header.

### Chunked upload (multipart)

File uploads bypass RTK Query and use `fetch` directly via `uploadFileInChunks()` in `src/services/chunkUpload.ts`.

| Setting | Value |
|---------|-------|
| Endpoint | `POST /api/v1/files/upload` |
| Default chunk size | 256 KB |
| Form fields | `data`, `file_id`, `chunk_index`, `total_chunks`, `original_name`, `mime_type` |

The client generates a UUID (`file_id`) per upload, sends chunks sequentially, and reports progress through an optional callback. When the backend responds with `201`, the upload is complete.

```tsx
import { uploadFileInChunks } from '../services/chunkUpload';

const result = await uploadFileInChunks({
  file: excelFile,
  token,
  onProgress: ({ percentage }) => console.log(`${percentage}%`),
});

if (result.completed) {
  // result.fileId — use for model processing
}
```

After upload, model processing uses the backend route `POST /api/v1/files/:id/send-to-model` (not yet wired in the Model page).

---

## Pages

### Login (`/login`)

Ant Design form with email and password validation (min 8 characters). Displays API error messages from the login mutation.

### Home (`/home`) — Excel Playground

Primary workflow screen:

1. **Upload Excel** — accepts `.xlsx` / `.xls`, parses locally with SheetJS
2. **Preview** — tabbed editable tables per sheet (`ExcelWorkbookView`)
3. **Run Model** — chunked upload to the backend, then navigates to `/model` with `{ fileId }` in location state

Cell edits are kept in component state only; they are not synced back to the uploaded file before sending to the model.

### Dashboard (`/dashboard`)

Demonstrates a protected RTK Query call. Lists users returned from `GET /api/v1/users` with a manual refresh button.

### Model (`/model`)

Placeholder for displaying ML-processed workbook results. Currently shows an empty state when no sheets are loaded. Receives `fileId` from navigation state after a successful upload on Home.

---

## Excel workflow

```mermaid
sequenceDiagram
  participant User
  participant Home as Home page
  participant Parser as parseExcelWorkbook
  participant Upload as chunkUpload
  participant API as Backend /api/v1

  User->>Home: Select .xlsx / .xls file
  Home->>Parser: parseExcelWorkbook(file)
  Parser-->>Home: sheets, columns, rows
  User->>Home: Edit cells (local state)
  User->>Home: Run Model
  Home->>Upload: uploadFileInChunks(file, token)
  loop Each chunk
    Upload->>API: POST /files/upload
    API-->>Upload: 202 progress / 201 complete
  end
  Home->>Home: navigate(/model, { fileId })
```

### Client-side parsing

`parseExcelWorkbook()` reads the file with SheetJS and returns:

```ts
type ParsedSheet = {
  sheetName: string;
  columns: string[];
  rows: Record<string, string>[];
  rowCount: number;
};
```

All cell values are normalized to strings (`raw: false`, `defval: ''`).

---

## Styling and theming

The UI combines **Ant Design** components with **Tailwind CSS** utility classes.

| Source | Purpose |
|--------|---------|
| `tailwind.config.cjs` | Brand colors — `primary` (#2563eb), `secondary` (#0f172a) |
| `src/theme/antdConfig.ts` | Ant Design token overrides (primary color, border radius, header) |
| `src/index.css` | Tailwind directives and global styles |

Layout shells (`LoginShell`, `MainLayout`) and page cards share rounded borders and the secondary color palette for a consistent look.

---

## Testing

```bash
npm test              # Run all tests
npm run test:coverage # Run with coverage report
npm run typecheck     # TypeScript check without emit
```

Current tests cover the `authSlice` reducer (credentials, logout, localStorage persistence).

---

## Docker

Build from the repository root with Compose, or build the frontend image directly:

```bash
docker build \
  --build-arg VITE_API_URL=http://localhost:5050/api/v1 \
  -t jsw-frontend ./frontend
```

The multi-stage Dockerfile:

1. **Build stage** — `npm run build` with `VITE_API_URL` baked in
2. **Serve stage** — nginx on port **5173** with SPA fallback (`try_files … /index.html`)

In the full stack (`docker compose up`), the `client` service receives `VITE_API_URL` as a build argument from the root `docker-compose.yml`.

---

## Scripts reference

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server (port 5173) |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run typecheck` | Run `tsc --noEmit` |
| `npm test` | Run Jest tests |
| `npm run test:coverage` | Jest with coverage |
| `npm run lint` | ESLint |
| `npm run format` | Prettier write |
