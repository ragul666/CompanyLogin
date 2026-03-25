# Technical Q&A Guide — Compliance & Workflow Management System

## Q1: What is the purpose of this application?

This is an **AI-Powered Compliance & Workflow Management System** built for regulated industries (MedTech, Pharma, Manufacturing). It solves a real problem: organizations need to track compliance issues, route them through approval workflows, meet SLA deadlines, and maintain audit trails for regulatory inspections.

The platform allows multiple organizations (tenants) to manage their compliance issues through a configurable workflow, with role-based access control, real-time collaboration, and AI-powered root cause analysis.

---

## Q2: What are the features and what can it do?

| Feature | What It Does |
|---------|-------------|
| **Issue Management** | Create, track, assign, and resolve compliance issues with category, priority, status, and due dates |
| **Configurable Workflow** | Admin defines states (Draft → Submitted → Under Review → Approved → Closed) and transitions — stored in database, not hardcoded |
| **Role-Based Access Control** | 4 roles with granular permissions control who can do what. Workflow transitions are also role-gated |
| **SLA Tracking** | Each issue has a due date. The UI shows a live countdown. A background Celery job periodically checks and marks overdue issues |
| **Audit Trail** | Every action (create, update, transition) is logged with who did it, when, what changed (old → new values). Immutable — cannot be edited or deleted |
| **AI Root Cause Summary** | Sends issue context to OpenAI GPT-4 and returns a structured root cause analysis. Summaries are versioned — you can regenerate and compare |
| **Real-Time Updates** | WebSocket connections push live notifications when issues are created, updated, or breached SLA — all users see changes instantly |
| **Multi-Tenancy** | Multiple organizations share the same deployment but their data is completely isolated via `tenant_id` |
| **Dashboard Analytics** | Visual charts showing issues by status, by category, SLA breach percentage, average resolution time |

---

## Q3: How is access control implemented? What is RBAC?

**RBAC = Role-Based Access Control.** Instead of checking permissions per user, you assign users to roles, and roles have permissions.

### Our Implementation

```
User ──(many-to-many)──> Role ──(many-to-many)──> Permission
```

**Database tables:**
- `users` — individual accounts
- `roles` — admin, manager, reviewer, user
- `permissions` — granular actions like `issue:create`, `issue:transition`, `workflow:manage`
- `user_roles` — join table linking users to roles
- `role_permissions` — join table linking roles to permissions

**How it works in code:**

1. User logs in → receives a JWT token containing `user_id`, `tenant_id`, and `roles`
2. On every API request, the `get_current_user` dependency:
   - Extracts the JWT from the `Authorization: Bearer <token>` header
   - Decodes it and loads the user from the database
   - Loads user's roles and permissions
3. Route-level permission checks verify the user has the required permission before executing

**Example:** To transition an issue, the user needs `issue:transition` permission AND their role must be in the transition's `allowed_roles` list.

### What roles have access to what?

| Permission | Admin | Manager | Reviewer | User |
|------------|-------|---------|----------|------|
| issue:create | ✅ | ✅ | ❌ | ✅ |
| issue:read | ✅ | ✅ | ✅ | ✅ |
| issue:update | ✅ | ✅ | ✅ | ✅ |
| issue:delete | ✅ | ❌ | ❌ | ❌ |
| issue:transition | ✅ | ✅ | ✅ | ❌ |
| issue:assign | ✅ | ✅ | ❌ | ❌ |
| workflow:read | ✅ | ✅ | ✅ | ✅ |
| workflow:manage | ✅ | ❌ | ❌ | ❌ |
| dashboard:read | ✅ | ✅ | ✅ | ✅ |
| ai:generate | ✅ | ✅ | ✅ | ❌ |
| audit:read | ✅ | ✅ | ✅ | ❌ |
| user:manage | ✅ | ❌ | ❌ | ❌ |

---

## Q4: How does the Workflow Engine work?

The workflow engine is **fully database-driven** — no hardcoded state machine in code.

### Two tables define the workflow:

**`workflow_states`** — defines the possible states:
| State | Slug | Initial? | Terminal? |
|-------|------|----------|-----------|
| Draft | draft | Yes | No |
| Submitted | submitted | No | No |
| Under Review | under_review | No | No |
| Approved | approved | No | No |
| Rejected | rejected | No | No |
| Closed | closed | No | Yes |

**`workflow_transitions`** — defines allowed state changes:
| From | To | Allowed Roles |
|------|----|---------------|
| draft | submitted | user, manager, admin |
| submitted | under_review | manager, admin |
| under_review | approved | reviewer, admin |
| under_review | rejected | reviewer, admin |
| approved | closed | manager, admin |
| rejected | closed | manager, admin |

### How a transition works (step by step):

1. Frontend calls `GET /issues/:id/transitions` — returns only the transitions available to the current user based on the issue's current state AND the user's role
2. User clicks a transition button (e.g., "Submit")
3. Frontend calls `POST /issues/:id/transition` with `{ target_state: "submitted" }`
4. Backend `WorkflowEngine` service:
   - Queries `workflow_transitions` for a matching `from_state` (current) → `to_state` (target) record
   - Checks if the user's role is in `allowed_roles`
   - If valid: updates the issue's `status` field
   - Creates an `audit_log` entry recording the state change
   - Emits an `IssueUpdated` event via the event bus
5. Event bus broadcasts to WebSocket → all connected clients see the update instantly

### Why database-driven?

- Admins can modify the workflow without code changes
- Different tenants can have different workflows
- Easy to add new states or transitions at runtime

---

## Q5: What is Audit Logging and how is it implemented?

**Audit logging** records every action taken in the system — who did what, when, and what changed. In regulated industries, this is a legal requirement for compliance audits.

### What gets logged:

| Action | What's Recorded |
|--------|----------------|
| Issue created | Who created it, all initial values |
| Issue updated | Which field changed, old value → new value, who changed it, timestamp |
| Issue transitioned | Old state → new state, who transitioned, timestamp |
| AI summary generated | Who triggered it, which issue, timestamp |

### Database structure (`audit_logs` table):

| Column | Purpose |
|--------|---------|
| `entity_type` | What was changed (e.g., "issue") |
| `entity_id` | ID of the entity that was changed |
| `action` | What happened ("created", "updated", "transitioned") |
| `field_name` | Which field changed (e.g., "status", "priority") |
| `old_value` | Previous value |
| `new_value` | New value |
| `user_id` | Who performed the action |
| `timestamp` | When it happened (UTC) |

### Key properties:

- **Immutable**: Audit logs can never be edited or deleted — only inserted
- **Automatic**: The `AuditService` is called by the issue service whenever changes happen — developers don't need to remember to log
- **Queryable**: You can filter audit logs by issue, by user, by action type, or by time range

---

## Q6: What data is sent to the LLM? How does AI summarization work?

### What data is sent to OpenAI GPT-4:

When a user clicks "Generate AI Summary", the backend collects:

1. **Issue title** — what the issue is about
2. **Issue description** — detailed description of the compliance issue
3. **Category** — type of issue (compliance, safety, quality, etc.)
4. **Priority** — low, medium, high, critical
5. **Current status** — where the issue is in the workflow
6. **Audit trail** — chronological history of all actions taken on this issue

This data is assembled into a structured prompt and sent to the OpenAI API.

### The prompt structure:

```
You are a compliance expert. Analyze the following compliance issue and provide
a root cause analysis with recommendations.

Issue: {title}
Description: {description}
Category: {category}
Priority: {priority}
Status: {status}
History: {audit trail entries}

Provide:
1. Root cause analysis
2. Contributing factors
3. Recommended corrective actions
4. Preventive measures
```

### How the AI service works:

```python
# 1. Collect issue data
issue = fetch_issue(issue_id)
audit_logs = fetch_audit_logs(issue_id)

# 2. Build prompt with issue context
messages = [
    {"role": "system", "content": "You are a compliance expert..."},
    {"role": "user", "content": f"Analyze this issue: {issue_data}"}
]

# 3. Call OpenAI GPT-4
response = await openai_client.chat.completions.create(
    model="gpt-4",
    messages=messages,
    max_tokens=1000,
    temperature=0.3  # Low temperature for factual, consistent output
)

# 4. Store versioned summary
ai_summary = AISummary(
    issue_id=issue_id,
    version=next_version,  # Incrementing version number
    content=response.choices[0].message.content,
    model_used="gpt-4",
    generated_by=current_user.id
)
```

### Why versioned summaries?

- Each time you regenerate, a new version is created
- You can compare how the analysis changes as the issue progresses
- Historical summaries are preserved — nothing is overwritten

### What is NOT sent to the LLM:

- No user credentials or passwords
- No tenant configuration data
- No other issues' data
- Only the specific issue's context and its audit trail

---

## Q7: How does multi-tenancy work?

**Multi-tenancy** means multiple organizations share the same application and database, but each organization can only see their own data.

### Implementation:

1. Every data table has a `tenant_id` column
2. When a user logs in, their `tenant_id` is embedded in the JWT token
3. A **tenant context variable** is set on every request from the JWT
4. All database queries automatically filter by `tenant_id`
5. Users from Tenant A can never see or modify data from Tenant B

### Example:

```
MedTech Corp (tenant_id: abc-123) → sees only their issues, users, workflows
PharmaCo (tenant_id: def-456) → sees only their issues, users, workflows
```

Both share the same `issues` table, but queries always include `WHERE tenant_id = <current_tenant>`.

---

## Q8: How do real-time updates work (WebSocket)?

### Architecture:

```
Frontend (React) ←── WebSocket ──→ Backend (FastAPI)
                                        ↑
                                   Event Bus
                                        ↑
                              Issue Service (on any change)
```

### Flow:

1. When a user opens the app, the frontend establishes a WebSocket connection to `/ws/{tenant_id}`
2. The `WebSocketManager` on the backend keeps track of all active connections per tenant
3. When any issue is created, updated, or transitions state:
   - The service emits an event (e.g., `IssueUpdated`) to the in-memory **Event Bus**
   - Event Bus handlers call `ws_manager.broadcast_to_tenant(tenant_id, payload)`
   - All connected clients in that tenant receive the message
4. Frontend `useWebSocket` hook receives the message and triggers React Query cache invalidation
5. UI automatically refreshes with the latest data — no manual page reload needed

### Event types:

| Event | Trigger |
|-------|---------|
| `issue_created` | New issue created |
| `issue_updated` | Issue field changed or state transitioned |
| `sla_breached` | Celery detects an overdue issue |

---

## Q9: How does SLA tracking work?

### What is SLA?

**SLA = Service Level Agreement.** Each issue has a `due_date` — the deadline by which it must be resolved. Missing the deadline is called an "SLA breach."

### Implementation:

**Frontend (real-time countdown):**
- Issue detail page fetches `GET /issues/:id/sla` which returns `{ remaining_seconds, is_overdue }`
- A React `useEffect` with `setInterval` updates the countdown every second
- Display shows `HH:MM:SS remaining` or `OVERDUE` with red styling

**Backend (periodic checks):**
- **Celery Beat** runs a scheduled job every 5 minutes
- The job queries all issues where `due_date < now()` AND `is_overdue = false` AND status is not terminal
- Marks them as `is_overdue = true`
- Emits `SLABreached` event → WebSocket broadcasts to affected tenant
- Dashboard shows SLA breach percentage = `(overdue_count / total_count) × 100`

---

## Q10: How does JWT authentication work?

### Token flow:

```
1. Login: POST /auth/login { email, password }
   → Backend verifies password with bcrypt
   → Returns { access_token (30 min), refresh_token (7 days) }

2. API calls: GET /issues
   → Header: Authorization: Bearer <access_token>
   → Backend decodes JWT, extracts user_id, tenant_id, roles
   → Loads user, checks permissions

3. Token expired: API returns 401
   → Axios interceptor catches 401
   → Calls POST /auth/refresh { refresh_token }
   → Gets new access_token
   → Retries the original request automatically

4. Refresh token expired: Redirects to login page
```

### JWT payload structure:

```json
{
  "sub": "user-uuid",
  "tenant_id": "tenant-uuid",
  "roles": ["admin"],
  "exp": 1700000000,
  "type": "access"
}
```

### Why JWT and not sessions?

- **Stateless**: No server-side session storage needed — scales horizontally
- **Self-contained**: Token carries user info — no database lookup on every request
- **Cross-service**: Works across microservices without shared session store

---

## Q11: Why did we choose this tech stack?

### Backend: FastAPI over Django/Flask

- **Async-native**: Handles concurrent requests efficiently (WebSockets, background tasks)
- **Automatic API docs**: Swagger/OpenAPI generated from code — no manual documentation
- **Pydantic integration**: Type-safe request/response validation built-in
- **Dependency injection**: Clean way to handle auth, DB sessions, permission checks

### Database: PostgreSQL over MySQL/MongoDB

- **ACID compliance**: Critical for financial/regulatory data — transactions guarantee data integrity
- **UUID support**: Native UUID type for primary keys — better for distributed systems
- **JSON support**: Can store semi-structured data if needed
- **Industry standard**: Most enterprise applications use PostgreSQL

### Frontend: Next.js over plain React/Vue/Angular

- **File-based routing**: Pages defined by file structure — no manual route configuration
- **Route groups**: `(protected)/` groups authenticated routes with shared layout
- **Server components**: Better performance for initial page loads
- **Built-in optimizations**: Code splitting, image optimization, etc.

### State: Zustand + React Query over Redux

- **Zustand for client state** (auth): 1KB library, zero boilerplate, just works
- **React Query for server state** (issues, dashboard): Automatic caching, refetching, loading/error states, mutations — would need hundreds of lines of Redux code to replicate

---

## Q12: How would you scale this for production?

| Concern | Solution |
|---------|----------|
| **Database scaling** | Read replicas for queries, connection pooling with PgBouncer |
| **API scaling** | Run multiple API containers behind a load balancer (Nginx/ALB) |
| **Celery scaling** | Add more worker containers, use Redis Cluster as broker |
| **Real-time scaling** | Use Redis Pub/Sub for cross-instance WebSocket broadcasting |
| **AI rate limits** | Queue AI requests through Celery to handle OpenAI rate limits gracefully |
| **Caching** | Redis cache for dashboard metrics, workflow states (rarely change) |
| **File storage** | Move attachments to S3/MinIO instead of local filesystem |
| **Monitoring** | Prometheus metrics, Grafana dashboards, Sentry for error tracking |
