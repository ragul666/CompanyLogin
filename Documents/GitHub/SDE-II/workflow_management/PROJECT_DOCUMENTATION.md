# AI-Powered Compliance & Workflow Management System

## 1. What This Application Does

A **multi-tenant Compliance & Issue Management Platform** for regulated industries (MedTech, Pharma, Manufacturing). Organizations use it to raise compliance issues, route them through configurable approval workflows, track SLA deadlines, maintain immutable audit trails for regulatory inspections, and generate AI-powered root cause summaries.

**In simple terms:** Think of it as a JIRA-like issue tracker, but purpose-built for compliance — with mandatory audit logging, configurable state machines, role-gated transitions, and an AI assistant that analyzes issues.

---

## 2. Features — What Each Does

### 2.1 Multi-Tenant Architecture
Multiple organizations (e.g., MedTech Corp, PharmaCo) share the same deployment. Every database table has a `tenant_id` column. When a user logs in, their tenant is embedded in the JWT token. All queries automatically filter by tenant — **Tenant A can never see Tenant B's data**.

### 2.2 JWT Authentication (Login System)
Users log in with email and password. The backend verifies the password using bcrypt (one-way hash), then issues two tokens:
- **Access token** (expires in 30 minutes) — sent with every API request
- **Refresh token** (expires in 7 days) — used to get a new access token when it expires

The frontend's Axios interceptor automatically detects expired tokens and refreshes them without the user noticing.

### 2.3 Role-Based Access Control (RBAC)
Four roles control who can do what:

| Role | Can Create Issues | Can Transition | Can Manage Workflow | Can Generate AI | Can View Audit |
|------|:-:|:-:|:-:|:-:|:-:|
| **Admin** | Yes | Yes | Yes | Yes | Yes |
| **Manager** | Yes | Yes | No | Yes | Yes |
| **Reviewer** | No | Yes | No | Yes | Yes |
| **User** | Yes | No | No | No | No |

The RBAC chain: `User → UserRole → Role → RolePermission → Permission`. Permissions are granular strings like `issue:create`, `issue:transition`, `workflow:manage`. The API checks these on every request.

### 2.4 Configurable Workflow Engine
The workflow is **not hardcoded** — states and transitions are stored in the database. The default flow:

```
Draft → Submitted → Under Review → Approved → Closed
                                 ↘ Rejected → Closed
```

Each transition specifies which roles can perform it. For example, only a Reviewer or Admin can move an issue from "Under Review" to "Approved". Admins can add, remove, or modify states and transitions at runtime through the Workflow Admin page — no code changes needed.

### 2.5 SLA Tracking (Service Level Agreement)
Every issue can have a `due_date`. The system tracks SLA compliance in two ways:
- **Frontend**: A live countdown timer on the issue detail page (updates every second)
- **Backend**: A Celery Beat scheduled job runs every 5 minutes, finds all issues past their due date, marks them as `is_overdue = true`, and broadcasts an `SLABreached` event via WebSocket

The dashboard shows the overall SLA breach percentage.

### 2.6 Immutable Audit Trail
Every action is logged permanently:
- Issue created → who, when, initial values
- Field updated → which field, old value, new value, who, when
- Status transitioned → old state, new state, who, when
- AI summary generated → who, when, which issue

Audit logs **cannot be edited or deleted**. This is a regulatory requirement — inspectors need to trace every change.

### 2.7 AI-Powered Root Cause Summary
When a user clicks "Generate AI Summary" on an issue, the backend:
1. Collects the issue's title, description, category, priority, status, and full audit history
2. Sends a structured prompt to **OpenAI GPT-4**
3. GPT-4 returns a root cause analysis with contributing factors and recommendations
4. The summary is stored in the database with a version number

Each regeneration creates a new version — old summaries are preserved for comparison.

### 2.8 Real-Time Updates (WebSocket)
When any user creates, updates, or transitions an issue, all other users connected to the same tenant see the change instantly. The flow:
1. Issue changes → Service emits event to the **Event Bus**
2. Event Bus → **WebSocket Manager** broadcasts to all connected clients in that tenant
3. Frontend `useWebSocket` hook receives the message → triggers React Query cache invalidation
4. UI refreshes automatically — no page reload needed

### 2.9 Dashboard Analytics
Visual charts showing:
- **Pie chart**: Issues grouped by status (draft, submitted, under review, etc.)
- **Bar chart**: Issues grouped by category (compliance, safety, quality, etc.)
- **Metrics cards**: Total issues, SLA breach %, average resolution time, overdue count

### 2.10 Rate Limiting
SlowAPI limits API requests per IP address to prevent abuse. Built on the `limits` library.

---

## 3. Frontend Pages

### 3.1 Login Page (`/login`)
- Email and password form
- On submit: calls `POST /auth/login`, stores tokens in Zustand store
- Shows demo account credentials for testing
- Redirects to Dashboard on success

### 3.2 Dashboard (`/dashboard`)
- Fetches metrics from `GET /dashboard/metrics`
- Renders a PieChart (issues by status) and BarChart (issues by category) using Recharts
- Shows metric cards: total issues, overdue count, SLA breach %, avg resolution hours
- WebSocket listener refreshes data when issues change

### 3.3 Issues List (`/issues`)
- Paginated table (20 per page) with columns: title, status, priority, category, created date
- Status filter dropdown (draft, submitted, under_review, approved, closed, rejected)
- Color-coded status badges and priority indicators
- "OVERDUE" badge on issues past their due date
- "New Issue" button opens a modal form (title, description, category, priority, due date)
- WebSocket listener refreshes list when issues are created/updated

### 3.4 Issue Detail (`/issues/[id]`)
- **Header**: Title, status badge, priority, SLA countdown timer
- **Tab 1 — Details**: All issue fields, assigned user, dates. Transition buttons showing available next states based on the user's role
- **Tab 2 — Audit Trail**: Chronological table of every change (action, field, old→new value, user, timestamp)
- **Tab 3 — AI Summary**: Button to generate AI summary, list of all past summaries with version numbers
- WebSocket listener refreshes data on updates

### 3.5 Workflow Admin (`/admin/workflow`)
- **States table**: Lists all workflow states with name, slug, order, initial/terminal flags. Add/delete buttons
- **Transitions table**: Lists all transitions with from→to states and allowed roles. Add/delete buttons
- Add State modal: name, slug, display order, is_initial, is_terminal
- Add Transition modal: from_state, to_state, allowed_roles (comma-separated)

---

## 4. Backend Code Structure (File by File)

```
workflow_management_be/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── security.py
│   │   ├── rbac.py
│   │   └── tenant.py
│   ├── models/
│   │   ├── tenant.py
│   │   ├── user.py
│   │   ├── issue.py
│   │   ├── workflow.py
│   │   ├── audit.py
│   │   ├── ai_summary.py
│   │   └── attachment.py
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── issue.py
│   │   ├── workflow.py
│   │   ├── dashboard.py
│   │   └── ai.py
│   ├── services/
│   │   ├── workflow_engine.py
│   │   ├── sla_service.py
│   │   ├── audit_service.py
│   │   ├── ai_service.py
│   │   ├── websocket_manager.py
│   │   └── event_bus.py
│   ├── api/
│   │   ├── deps.py
│   │   └── routes/
│   │       ├── auth.py
│   │       ├── issues.py
│   │       ├── workflow.py
│   │       ├── dashboard.py
│   │       └── ai.py
│   └── tasks/
│       ├── celery_app.py
│       └── sla_tasks.py
├── alembic/
│   ├── alembic.ini
│   └── env.py
├── seed.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

### Core Layer — `app/core/`

| File | What It Does |
|------|-------------|
| `config.py` | Loads all settings from `.env` using Pydantic Settings. Defines `DATABASE_URL`, `SECRET_KEY`, `OPENAI_API_KEY`, `CORS_ORIGINS`, token expiry, etc. Single source of truth for configuration |
| `database.py` | Creates the async SQLAlchemy engine (`asyncpg` driver) and session factory. Provides `get_db()` dependency that yields a database session per request with auto-commit/rollback |
| `security.py` | Password hashing with `bcrypt` (hash + verify). JWT token creation (access + refresh) and decoding using `python-jose`. All crypto operations in one place |
| `rbac.py` | Permission checking decorators/functions. Takes the current user and a required permission string, raises 403 if the user's roles don't include that permission |
| `tenant.py` | Context variable that holds the current tenant ID. Set from the JWT on each request. Used by queries to filter data by tenant |

### Models Layer — `app/models/`

Each file defines one or more SQLAlchemy ORM classes that map to database tables:

| File | Tables | Key Details |
|------|--------|-------------|
| `tenant.py` | `tenants` | Organization entity. Has `name`, `slug`, `is_active`. All other tables reference this via `tenant_id` |
| `user.py` | `users`, `roles`, `permissions`, `user_roles`, `role_permissions` | User accounts + full RBAC schema. Users have bcrypt-hashed passwords. Join tables link users↔roles and roles↔permissions |
| `issue.py` | `issues` | Core entity. Fields: title, description, category, priority, status, due_date, is_overdue, created_by, assigned_to. Foreign keys to tenants and users |
| `workflow.py` | `workflow_states`, `workflow_transitions` | States have name, slug, display_order, is_initial, is_terminal. Transitions have from_state, to_state, allowed_roles (JSON array) |
| `audit.py` | `audit_logs` | Immutable logs: entity_type, entity_id, action, field_name, old_value, new_value, user_id, timestamp |
| `ai_summary.py` | `ai_summaries` | Versioned AI outputs: issue_id, version, content, model_used, generated_by, created_at |
| `attachment.py` | `attachments` | File metadata: filename, file_path, content_type, file_size, issue_id, uploaded_by |

### Schemas Layer — `app/schemas/`

Pydantic models for request validation and response serialization:

| File | What It Defines |
|------|----------------|
| `auth.py` | `LoginRequest` (email, password), `TokenResponse` (access_token, refresh_token), `UserResponse` |
| `issue.py` | `IssueCreate`, `IssueUpdate`, `IssueResponse`, `IssueListResponse` (with pagination), `TransitionRequest` |
| `workflow.py` | `WorkflowStateCreate`, `WorkflowStateResponse`, `WorkflowTransitionCreate`, `WorkflowTransitionResponse` |
| `dashboard.py` | `DashboardMetrics` (total_issues, issues_by_status, sla_breach_percentage, etc.) |
| `ai.py` | `GenerateSummaryRequest`, `AISummaryResponse` |

### Services Layer — `app/services/`

Business logic separated from HTTP handling:

| File | What It Does |
|------|-------------|
| `workflow_engine.py` | Core state machine logic. `get_available_transitions(issue, user_roles)` queries the DB for valid transitions. `execute_transition(issue, target_state, user)` validates the transition, updates the issue, creates an audit log, and emits an event |
| `sla_service.py` | Calculates remaining SLA time for an issue. Returns `{ remaining_seconds, is_overdue }`. Used by the API and by the Celery task |
| `audit_service.py` | Creates audit log entries. Called by issue service on every create/update/transition. Ensures consistent logging format |
| `ai_service.py` | Builds a prompt from issue data + audit trail, calls OpenAI GPT-4 API, stores the response as a versioned `AISummary` record |
| `websocket_manager.py` | Manages WebSocket connections. `connect(tenant_id, ws)`, `disconnect(tenant_id, ws)`, `broadcast_to_tenant(tenant_id, message)`. Keeps a dict of tenant → list of active connections |
| `event_bus.py` | Simple in-memory pub/sub. Services emit events like `IssueCreated`, `IssueUpdated`, `SLABreached`. Handlers (registered in `main.py`) forward events to the WebSocket manager |

### API Routes — `app/api/`

| File | Endpoints | What It Does |
|------|-----------|-------------|
| `deps.py` | (dependency) | Shared FastAPI dependencies: `get_current_user` (decodes JWT, loads user), `get_db` (database session), `require_permission` (RBAC check) |
| `routes/auth.py` | `/auth/login`, `/auth/register`, `/auth/refresh`, `/auth/me` | Authentication endpoints. Login verifies bcrypt hash and returns JWT. Refresh issues new access token. Me returns current user profile |
| `routes/issues.py` | `/issues`, `/issues/:id`, `/issues/:id/transition`, `/issues/:id/audit`, `/issues/:id/sla` | Full CRUD + transition + audit trail + SLA check. Pagination via query params. Transition calls WorkflowEngine |
| `routes/workflow.py` | `/workflow/states`, `/workflow/transitions` | CRUD for workflow configuration. Only accessible to users with `workflow:manage` permission |
| `routes/dashboard.py` | `/dashboard/metrics` | Aggregates issue counts by status/category, calculates SLA breach %, avg resolution time |
| `routes/ai.py` | `/ai/generate-summary`, `/ai/summaries/:issue_id` | Triggers AI summary generation, retrieves past summaries |

### Background Tasks — `app/tasks/`

| File | What It Does |
|------|-------------|
| `celery_app.py` | Celery application configuration. Connects to Redis as message broker. Registers periodic beat schedule |
| `sla_tasks.py` | Periodic task (runs every 5 min via Celery Beat). Queries all non-terminal issues past their due date, marks them `is_overdue = true`, emits `SLABreached` event |

### Infrastructure Files

| File | What It Does |
|------|-------------|
| `main.py` | Creates the FastAPI app. Adds CORS middleware, rate limiter, routes. Registers event bus handlers. On startup: creates all DB tables |
| `seed.py` | Populates the database with demo data: 2 tenants, 5 users, 4 roles, 12 permissions, 6 workflow states, 6 transitions, sample issues |
| `Dockerfile` | Python 3.12 image, installs requirements, copies app code, runs Uvicorn on port 8000 |
| `docker-compose.yml` | Orchestrates 5 containers: API, PostgreSQL, Redis, Celery Worker, Celery Beat. DB has health check, API waits for DB to be healthy |
| `requirements.txt` | All Python dependencies with pinned versions |
| `alembic/env.py` | Alembic migration config. Imports all models so it can detect schema changes. Uses sync PostgreSQL driver |

---

## 5. Frontend Code Structure (File by File)

```
workflow_management_fe/
├── src/
│   ├── types/
│   │   └── index.ts
│   ├── services/
│   │   ├── api.ts
│   │   ├── auth.ts
│   │   ├── issues.ts
│   │   ├── workflow.ts
│   │   ├── dashboard.ts
│   │   └── ai.ts
│   ├── store/
│   │   └── useAuth.ts
│   ├── hooks/
│   │   └── useWebSocket.ts
│   ├── components/
│   │   ├── AuthGuard.tsx
│   │   └── Sidebar.tsx
│   └── app/
│       ├── globals.css
│       ├── providers.tsx
│       ├── layout.tsx
│       ├── page.tsx
│       ├── login/
│       │   └── page.tsx
│       └── (protected)/
│           ├── layout.tsx
│           ├── dashboard/
│           │   └── page.tsx
│           ├── issues/
│           │   ├── page.tsx
│           │   └── [id]/
│           │       └── page.tsx
│           └── admin/
│               └── workflow/
│                   └── page.tsx
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── next.config.mjs
```

### Types — `src/types/index.ts`

All shared TypeScript interfaces in one file:
- `User`, `TokenResponse` — auth types
- `Issue`, `IssueCreate`, `IssueUpdate`, `IssueListResponse` — issue types
- `TransitionOption` — available workflow transitions
- `WorkflowState`, `WorkflowTransition` — workflow config types
- `AuditLog`, `AISummary` — audit and AI types
- `DashboardMetrics`, `SLAInfo` — dashboard and SLA types

### Services — `src/services/`

| File | What It Does |
|------|-------------|
| `api.ts` | Creates an Axios instance with base URL from env. **Request interceptor**: injects `Authorization: Bearer <token>` header. **Response interceptor**: catches 401 errors, calls `/auth/refresh` to get a new token, retries the original request |
| `auth.ts` | `login(email, password)`, `register(data)`, `getMe()`, `refreshToken(token)`. Typed functions that call auth endpoints |
| `issues.ts` | `fetchIssues(params)`, `fetchIssue(id)`, `createIssue(data)`, `updateIssue(id, data)`, `transitionIssue(id, state)`, `fetchTransitions(id)`, `fetchIssueAudit(id)`, `fetchIssueSLA(id)` |
| `workflow.ts` | `fetchWorkflowStates()`, `createWorkflowState(data)`, `deleteWorkflowState(id)`, `fetchWorkflowTransitions()`, `createWorkflowTransition(data)`, `deleteWorkflowTransition(id)` |
| `dashboard.ts` | `fetchDashboardMetrics()` — returns aggregated dashboard data |
| `ai.ts` | `generateSummary(issue_id)`, `fetchSummaries(issue_id)` — AI summary generation and retrieval |

### Store — `src/store/useAuth.ts`

Zustand store managing authentication state:
- **State**: `user`, `token`, `refreshToken`, `isAuthenticated`
- **Actions**: `setAuth(user, token, refreshToken)`, `setUser(user)`, `logout()`
- Persists across the app — any component can call `useAuthStore()` to check auth status

### Hooks — `src/hooks/useWebSocket.ts`

Custom React hook for WebSocket connections:
- Connects to `ws://localhost:8000/ws/{tenant_id}` using the user's tenant ID
- Parses incoming JSON messages
- Calls an `onMessage` callback when a message arrives
- Auto-reconnects on disconnect (3-second delay)
- Cleans up connection on component unmount

### Components — `src/components/`

| File | What It Does |
|------|-------------|
| `AuthGuard.tsx` | Wraps protected routes. On mount: checks if token exists in Zustand store. If yes, calls `getMe()` to validate the token and load user. If no token or invalid, redirects to `/login`. Shows loading spinner while checking |
| `Sidebar.tsx` | Left navigation panel. Shows user name and role. Navigation links: Dashboard, Issues, Workflow Admin (admin only). Logout button clears Zustand store and redirects to `/login`. Highlights active route |

### App Pages — `src/app/`

| File | What It Does |
|------|-------------|
| `globals.css` | Imports Tailwind CSS directives (`@tailwind base`, `components`, `utilities`). Defines base body styles |
| `providers.tsx` | Wraps app with `QueryClientProvider` (React Query) and `Toaster` (React Hot Toast). Creates React Query client with default options |
| `layout.tsx` | Root HTML layout. Sets metadata (title, description). Wraps children with `Providers` component |
| `page.tsx` | Home route (`/`). Checks auth status → redirects to `/dashboard` if authenticated, `/login` if not |
| `login/page.tsx` | Login form with email/password inputs. Calls `login()` service, stores tokens via `useAuthStore().setAuth()`. Shows demo credentials |
| `(protected)/layout.tsx` | Layout for all authenticated routes. Wraps children with `AuthGuard` + `Sidebar`. Flex layout with sidebar on left, content on right |
| `(protected)/dashboard/page.tsx` | Fetches metrics via React Query. Renders PieChart + BarChart with Recharts. Metric cards for totals. WebSocket refreshes on events |
| `(protected)/issues/page.tsx` | Issues list with pagination, status filter, create modal. Uses React Query for data fetching. `useMutation` for issue creation with toast notifications |
| `(protected)/issues/[id]/page.tsx` | Issue detail with 3 tabs. Transition buttons call `transitionIssue()`. SLA countdown with `setInterval`. Audit log table. AI summary generation |
| `(protected)/admin/workflow/page.tsx` | Workflow admin with state/transition tables. Add/delete modals. React Query mutations with cache invalidation |

---

## 6. Database Tables

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| **tenants** | Organizations | `id` (UUID), `name`, `slug`, `is_active` |
| **users** | User accounts | `id`, `email`, `hashed_password`, `full_name`, `tenant_id` (FK→tenants) |
| **roles** | Role definitions | `id`, `name`, `description`, `tenant_id` |
| **permissions** | Permission strings | `id`, `code` (e.g., "issue:create"), `description` |
| **user_roles** | User↔Role mapping | `user_id` (FK→users), `role_id` (FK→roles) |
| **role_permissions** | Role↔Permission mapping | `role_id` (FK→roles), `permission_id` (FK→permissions) |
| **issues** | Compliance issues | `id`, `title`, `description`, `category`, `priority`, `status`, `due_date`, `is_overdue`, `tenant_id`, `created_by`, `assigned_to` |
| **workflow_states** | Workflow config | `id`, `name`, `slug`, `display_order`, `is_initial`, `is_terminal`, `tenant_id` |
| **workflow_transitions** | State change rules | `id`, `from_state`, `to_state`, `allowed_roles` (JSON), `tenant_id` |
| **audit_logs** | Change history | `id`, `entity_type`, `entity_id`, `action`, `field_name`, `old_value`, `new_value`, `user_id`, `timestamp` |
| **ai_summaries** | AI outputs | `id`, `issue_id`, `version`, `content`, `model_used`, `generated_by`, `created_at` |
| **attachments** | File metadata | `id`, `filename`, `file_path`, `content_type`, `file_size`, `issue_id`, `tenant_id` |

---

## 7. Libraries & Why Each Was Chosen

### Backend

| Package | What It Does | Why We Chose It |
|---------|-------------|----------------|
| **FastAPI** | Web framework | Async, auto-generates API docs, built-in dependency injection, native WebSocket support |
| **SQLAlchemy 2.0** | ORM (database access) | Industry standard, async support, type-safe mapped columns |
| **asyncpg** | PostgreSQL driver | Fastest async PG driver for Python |
| **psycopg2-binary** | Sync PG driver | Needed by Alembic for synchronous migrations |
| **Alembic** | DB migrations | Tracks schema versions, generates migration scripts, supports rollback |
| **Pydantic v2** | Request/response validation | Auto-validates JSON input, generates OpenAPI schema, fast serialization |
| **python-jose** | JWT handling | Encode/decode JWT tokens, supports HS256 |
| **bcrypt** | Password hashing | One-way hash, salt-based, industry standard for secure password storage |
| **Celery** | Background jobs | Runs SLA checks without blocking the API server |
| **Redis** | Message broker + cache | Celery's task queue broker, can also cache frequently accessed data |
| **OpenAI SDK** | AI integration | Official client for GPT-4 API calls |
| **SlowAPI** | Rate limiting | Prevents API abuse per IP |

### Frontend

| Package | What It Does | Why We Chose It |
|---------|-------------|----------------|
| **Next.js 14** | React framework | File-based routing, App Router, server/client components |
| **TypeScript** | Type safety | Compile-time error catching, better IDE support |
| **Tailwind CSS** | Styling | Utility-first, no separate CSS files, fast development |
| **Zustand** | Client state | 1KB, zero boilerplate, perfect for auth state |
| **React Query** | Server state | Auto caching, refetching, loading states, mutations |
| **Axios** | HTTP client | Interceptors for auto JWT injection and token refresh |
| **Recharts** | Charts | Composable React chart library for dashboard |
| **Lucide React** | Icons | Lightweight, tree-shakeable icon set |
| **React Hot Toast** | Notifications | Simple toast messages for success/error |

---

## 8. Data Flows

### Authentication Flow
```
User enters email/password
  → POST /auth/login
  → Backend: bcrypt.checkpw(password, hashed_password)
  → If match: create JWT {sub: user_id, tenant_id, roles, exp}
  → Return {access_token, refresh_token}
  → Frontend stores in Zustand
  → Every API call: Axios interceptor adds "Authorization: Bearer <token>"
  → Token expires: interceptor catches 401, calls /auth/refresh, retries
```

### Issue Lifecycle
```
Create: POST /issues → status="draft" → audit_log("created") → WebSocket broadcast
Submit: POST /issues/:id/transition {target: "submitted"}
  → WorkflowEngine checks: transition exists? user role allowed?
  → Update status → audit_log("transitioned", old→new) → WebSocket broadcast
Review: Reviewer transitions to "approved" or "rejected"
Close:  Manager transitions to "closed"
```

### AI Summary Flow
```
Click "Generate AI Summary"
  → POST /ai/generate-summary {issue_id}
  → Backend collects: title, description, category, priority, status, audit trail
  → Sends to OpenAI GPT-4 with structured prompt
  → Stores response as AISummary(version=N+1)
  → Returns to frontend for display
```

---

## 9. Docker Architecture

```
docker-compose.yml → 5 containers:

┌─────────────┐   ┌──────────────┐   ┌──────────────┐
│   FastAPI    │   │ Celery Worker│   │  Celery Beat │
│  (API :8000) │   │ (background  │   │  (scheduler) │
│              │   │   tasks)     │   │              │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │                   │
       ├──────────────────┼───────────────────┘
       │                  │
┌──────▼───────┐   ┌──────▼───────┐
│  PostgreSQL  │   │    Redis     │
│  (DB :5432)  │   │ (broker:6379)│
└──────────────┘   └──────────────┘
```

- **API**: FastAPI + Uvicorn serving HTTP and WebSocket on port 8000
- **PostgreSQL**: Primary data store for all tables
- **Redis**: Celery message broker for task queuing
- **Celery Worker**: Processes background SLA check tasks
- **Celery Beat**: Cron-like scheduler that triggers SLA checks every 5 minutes
