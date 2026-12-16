# StocKar

StocKar converts group-chat shopping conversations into a shared, editable shopping order.

## Features

- Create shopping groups
- Extract shopping requests with Gemini and Gemma
- Combine matching products and quantities
- Flag unclear quantities
- Edit, complete, reopen, or delete order items
- Store data in PostgreSQL

## Technology

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Java 21, Spring Boot, Spring Data JPA
- Database: PostgreSQL (Docker Compose)
- AI: Gemini API
- Build tools: Maven and npm

> Gemma 4 is used for natural-language shopping-request extraction and normalization. Java performs validation, aggregation and business logic.

The UI makes the transformation visible:

## Architecture

```text
React + TypeScript + Vite
        │ REST / JSON
        ▼
Spring Boot (Java 21) ───── Gemini API (Gemma 4)
        │
        ▼
    PostgreSQL
```

## Project Structure

```text
backend/gemma-app/    Spring Boot backend
frontend/             React frontend
.env.example          Environment variable template
```

## Requirements

- Java 21
- Node.js and npm
- Docker Compose
- Gemini API key

## Run Locally

### 1. Start PostgreSQL

From the project root, copy `.env.example` to `.env`, set a local database password, then start PostgreSQL:

```powershell
docker compose up -d postgres
```

### 2. Start the backend

```powershell
cd backend/gemma-app
$env:GEMINI_API_KEY = "your-api-key"
$env:POSTGRES_USER = "postgres"
$env:POSTGRES_PASSWORD = "your-local-database-password"
.\mvnw.cmd spring-boot:run
```

The backend normally runs at `http://localhost:8080`. The frontend proxy targets that port by default. If you run the backend on another port, set `VITE_BACKEND_TARGET` for the frontend to match.

### 3. Start the frontend

Open another terminal:

```powershell
cd frontend
npm install
$env:VITE_BACKEND_TARGET = "http://127.0.0.1:8080"
npm run dev
```

Open `http://localhost:5173`.

If the backend uses port `8081`, set `$env:PORT = "8081"` before starting it and use `$env:VITE_BACKEND_TARGET = "http://127.0.0.1:8081"` for the frontend.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `GEMINI_API_KEY` | — | Backend Gemini API key |
| `GEMMA_MODEL` | `gemma-4-26b-a4b-it` | Gemini model |
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/buytogether` | Backend PostgreSQL connection |
| `POSTGRES_DB` | `buytogether` | PostgreSQL database name |
| `POSTGRES_USER` | `postgres` | PostgreSQL username |
| `POSTGRES_PASSWORD` | — | PostgreSQL password; set a local value |
| `SERVER_PORT` / `PORT` | `8080` | Backend server port |
| `CORS_ALLOWED_ORIGINS` | Local Vite origins | Allowed frontend origins |
| `VITE_API_BASE_URL` | `/api` | Frontend API base path |
| `VITE_BACKEND_TARGET` | `http://127.0.0.1:8080` | Vite development proxy target |

Do not commit API keys or `.env` files.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/groups` | Create a group |
| `GET` | `/api/groups` | List groups |
| `GET` | `/api/groups/{id}` | Get a group |
| `POST` | `/api/groups/{id}/analyze` | Analyze conversation |
| `POST` | `/api/groups/{id}/items` | Add an item |
| `PATCH` | `/api/items/{id}` | Edit an item |
| `DELETE` | `/api/items/{id}` | Delete an item |
| `PATCH` | `/api/items/{id}/status` | Update item status |

## Test and Build

Backend:

```powershell
cd backend/gemma-app
.\mvnw.cmd clean test
```

Frontend:

```powershell
cd frontend
npm run build
```
