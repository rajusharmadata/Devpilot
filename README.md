# devPilot

devPilot is a full-stack AI assistant for understanding GitHub repositories. It connects with GitHub using OAuth, imports accessible repositories, indexes repository source code into a PostgreSQL/pgvector store, and provides streamed, context-aware answers with file citations.

## Features

- GitHub OAuth 2.0 login and session-based authentication
- Repository discovery and synchronization from GitHub
- Private-repository support using the authenticated user's access token
- Asynchronous repository indexing with progress and error status
- Source-code chunking and vector embeddings using Spring AI
- Semantic code retrieval with pgvector and HNSW cosine search
- Streaming AI chat responses using Server-Sent Events
- Chat sessions and persisted message history
- Citations for relevant source files and line ranges
- Repository dashboard, indexing status, and chat interface
- Responsive Next.js UI with dark/light theme support

## Technology Stack

### Frontend

- Next.js 16 / React 19
- TypeScript
- Tailwind CSS
- shadcn-style UI components
- TanStack Query
- Streamdown for streamed Markdown and code rendering

### Backend

- Java 17
- Spring Boot 4
- Spring Security and OAuth 2.0 Client
- Spring AI
- OpenAI-compatible chat and embedding models
- PostgreSQL/pgvector
- Spring Data JPA
- Maven
- Server-Sent Events

### Infrastructure

- PostgreSQL 16 with pgvector
- Docker Compose
- GitHub REST API

## How It Works

```mermaid
flowchart LR
    A[User] --> B[Next.js Client]
    B -->|GitHub OAuth| C[Spring Security]
    C --> D[GitHub OAuth API]
    B -->|REST / SSE| E[Spring Boot API]
    E --> F[GitHub Repository API]
    F --> G[Source files]
    G --> H[Code chunking]
    H --> I[Embeddings API]
    I --> J[(PostgreSQL + pgvector)]
    K[User question] --> E
    E --> L[Vector similarity search]
    J --> L
    L --> M[AI chat model]
    M -->|Stream + citations| B
```

1. A user signs in through GitHub OAuth.
2. The backend stores the user's profile and encrypted GitHub access token.
3. The dashboard synchronizes repositories available to that user.
4. Selecting **Index** creates an asynchronous indexing job.
5. devPilot fetches eligible source files, splits them into chunks, creates embeddings, and stores them in pgvector.
6. A chat session retrieves repository-specific code chunks using vector similarity search.
7. The AI response is streamed to the frontend together with source citations.

## Project Structure

```text
devPilot/
├── backend/
│   ├── src/main/java/devPilot/backend/
│   │   ├── controllers/       # REST and SSE endpoints
│   │   ├── services/          # GitHub, indexing, chat, and AI services
│   │   ├── entity/            # JPA entities and enums
│   │   ├── repository/        # Spring Data repositories
│   │   ├── dto/               # API request and response models
│   │   ├── security/          # OAuth and current-user support
│   │   ├── config/            # Security, CORS, async, and application config
│   │   └── exceptions/        # API exception handling
│   └── src/main/resources/
│       └── application.properties
├── client/
│   ├── app/                   # Next.js routes and pages
│   ├── components/            # Dashboard, chat, and UI components
│   ├── hooks/                 # Authentication, repository, and chat hooks
│   ├── lib/                   # API client and shared utilities
│   └── public/
├── docker/
│   └── postgres/
│       └── init-extensions.sql
└── docker-compose.yml
```

## Primitives and Services

The backend organizes repository data around these main entities:

- `User` — GitHub identity and encrypted access token
- `Repository` — linked GitHub repository and indexing progress
- `ChatSession` — repository-scoped conversation
- `ChatMessage` — user or assistant message
- `IndexStatus` — `PENDING`, `INDEXING`, `READY`, or `FAILED`

Key backend services include:

- GitHub API synchronization and rate limiting
- Source-file filtering and code chunk generation
- Asynchronous indexing and index progress updates
- pgvector embedding storage and similarity retrieval
- Prompt construction and streamed AI responses
- Citation mapping back to source file paths and line ranges

## API Overview

All protected API paths require an authenticated session.

### Authentication

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/auth/login-url` | Returns the GitHub OAuth login URL |
| `GET` | `/api/auth/me` | Returns the current authenticated user |
| `POST` | `/api/auth/logout` | Ends the current session |
| `GET` | `/oauth2/authorization/github` | Starts GitHub OAuth |

### Repositories

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/repos?refresh=true` | Synchronizes and lists repositories |
| `GET` | `/api/repos/{id}` | Gets one repository |
| `POST` | `/api/repos/{id}/index` | Starts repository indexing |
| `GET` | `/api/repos/{id}/status` | Gets indexing progress |

### Chat

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/chat/sessions` | Creates a chat session |
| `GET` | `/api/chat/sessions?repositoryId={id}` | Lists repository sessions |
| `GET` | `/api/chat/sessions/{id}` | Lists session messages |
| `POST` | `/api/chat/sessions/{id}/messages` | Streams an AI reply with SSE |

## Prerequisites

- Java 17 or later
- Maven 3.9+ or the included Maven wrapper
- Node.js 20+ and npm
- Docker and Docker Compose
- A GitHub OAuth application
- An OpenAI-compatible API key and embedding endpoint
- PostgreSQL 16 with pgvector, or the provided Docker database

## GitHub OAuth Setup

1. Open GitHub Developer Settings and create a new OAuth App.
2. Set the callback URL to:

   ```text
   http://localhost:8080/login/oauth2/code/github
   ```

3. Record the OAuth client ID and secret.

## Environment Configuration

Create local environment variables for the backend instead of committing credentials.

```bash
export DB_PASSWORD="your-database-password"
export OPENAI_API_KEY="your-api-key"
export GITHUB_CLIENT_ID="your-github-client-id"
export GITHUB_CLIENT_SECRET="your-github-client-secret"
export TOKEN_ENCRYPTOR_PASSWORD="a-long-random-secret"
export TOKEN_ENCRYPTOR_SALT="a-random-salt"
export FRONTEND_URL="http://localhost:3000"
```

Optional frontend setting:

```bash
export NEXT_PUBLIC_API_BASE_URL="http://localhost:8080"
```

The backend can also read these values:

| Variable | Purpose | Default |
|---|---|---|
| `DB_PASSWORD` | PostgreSQL password | Defined in `application.properties` |
| `OPENAI_API_KEY` | Chat and embedding API key | Defined in `application.properties` |
| `GITHUB_CLIENT_ID` | GitHub OAuth client ID | Defined in `application.properties` |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth client secret | Defined in `application.properties` |
| `TOKEN_ENCRYPTOR_PASSWORD` | GitHub token encryption secret | Development fallback |
| `TOKEN_ENCRYPTOR_SALT` | Token encryption salt | `10` |
| `FRONTEND_URL` | OAuth success/failure redirect | `http://localhost:3000` |
| `NEXT_PUBLIC_API_BASE_URL` | Browser-visible backend URL | `http://localhost:8080` |

> **Security:** Existing credentials or fallback secrets in `application.properties` should be considered exposed. Rotate GitHub, database, and AI credentials, and move production secrets to environment variables or a secret manager before deployment.

## Database Options

### Use Docker PostgreSQL

The repository includes a pgvector-ready PostgreSQL service:

```bash
docker compose up -d postgres
```

It is exposed on host port `5433` with database `devpilot` and initializes pgvector, hstore, and UUID support.

Configure `spring.datasource.url` in `application.properties` for local use, for example:

```text
jdbc:postgresql://localhost:5433/devpilot
```

Alternatively, keep the existing external PostgreSQL configuration and provide `DB_PASSWORD`.

## Run Locally

### 1. Start PostgreSQL

```bash
docker compose up -d postgres
```

### 2. Start the backend

```bash
cd backend
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`.

On Windows, use:

```powershell
cd backend
mvnw.cmd spring-boot:run
```

### 3. Start the frontend

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:3000`.

## Build for Production

### Backend

```bash
cd backend
./mvnw clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

### Frontend

```bash
cd client
npm run lint
npm run build
npm run start
```

## Development and Troubleshooting

- Confirm PostgreSQL is reachable before starting the backend.
- Ensure `app.cors.allowed-origins` and `FRONTEND_URL` match the frontend origin.
- GitHub OAuth callbacks must use the backend callback URL, not the Next.js URL.
- The frontend uses session cookies, so API and frontend origins must allow credentials.
- Repository indexing is asynchronous; use `/api/repos/{id}/status` or the dashboard to monitor progress.
- Embedding dimensions must match the configured vector store dimensions. The default is `1536`.
- If indexing fails on private repositories, verify OAuth scopes and the stored access token.

## Useful Commands

```bash
# PostgreSQL
 docker compose up -d postgres
 docker compose logs -f postgres
 docker compose down

# Backend
 cd backend && ./mvnw test
 cd backend && ./mvnw clean package

# Frontend
 cd client && npm run dev
 cd client && npm run lint
 cd client && npm run build
```

## License

No license has been specified for this project. Add a `LICENSE` file before distributing or publishing the code.
# Devpilot
