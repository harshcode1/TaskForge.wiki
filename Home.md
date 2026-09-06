# TaskForge — Complete Technical Reference

> **Repo:** https://github.com/harshcode1/TaskForge
> **Stack:** Spring Boot 3.5.3 · Java 17/21 · MySQL 8 · Next.js 14 · React 18 · WebSocket/STOMP · Docker

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [Project Structure](#4-project-structure)
5. [Backend — Entities & Data Model](#5-backend--entities--data-model)
6. [Backend — All 25 API Endpoints](#6-backend--all-25-api-endpoints)
7. [Backend — Services & Business Logic](#7-backend--services--business-logic)
8. [Backend — Security & JWT](#8-backend--security--jwt)
9. [Frontend — Pages](#9-frontend--pages)
10. [Frontend — Components](#10-frontend--components)
11. [Frontend — Auth & API Layer](#11-frontend--auth--api-layer)
12. [Frontend — All 25 API Functions](#12-frontend--all-25-api-functions)
13. [Integration — Full Request Flows](#13-integration--full-request-flows)
14. [Real-Time Collaboration (WebSocket/STOMP)](#14-real-time-collaboration-websocketstomp)
15. [AI Task Assistant](#15-ai-task-assistant)
16. [Command Palette & Activity Feed](#16-command-palette--activity-feed)
17. [Test Suite](#17-test-suite)
18. [Docker & Deployment](#18-docker--deployment)
19. [Key Engineering Decisions](#19-key-engineering-decisions)
20. [Known Issues](#20-known-issues)
21. [How to Run Locally](#21-how-to-run-locally)
22. [AI Resume Reference Block](#22-ai-resume-reference-block)

---

## 1. Project Overview

TaskForge is a full-stack project management platform inspired by Jira and Trello. Teams can create projects, invite members with role-based access, create and assign tasks with priorities and due dates, visualize work on a drag-and-drop Kanban board, collaborate through task comments, and now — as of the latest pass — see each other's changes live, get AI-assisted task descriptions and project summaries, jump anywhere in the app with a Cmd+K command palette, and review a persisted activity/audit log per project.

**Monorepo structure:** Spring Boot REST + WebSocket API (backend) + Next.js App Router (frontend), communicating over stateless JWT-authenticated HTTP plus a STOMP-over-WebSocket channel for live updates.

**Key numbers:**
- 25 REST API endpoints across 9 controllers, plus 1 WebSocket (STOMP) endpoint
- 25 frontend API functions across 9 API objects in a single Axios service layer
- 57 frontend tests (Jest + React Testing Library) across 5 suites
- 36 backend tests (JUnit 5 + Mockito) across 13 test files
- 6 JPA entities (User, Project, Task, ProjectMember, Comment, ActivityLog), 3 enums
- 4 task statuses: TODO / IN_PROGRESS / PENDING / DONE
- 3 project roles: ADMIN / MANAGER / MEMBER
- Flyway-versioned schema in production; Hibernate `ddl-auto=update` for fast local iteration
- 1-command Docker Compose setup (MySQL + Spring Boot + Next.js)

---

## 2. Tech Stack

### Backend
| Concern | Technology | Version |
|---|---|---|
| Framework | Spring Boot | 3.5.3 |
| Language | Java | 17 (LTS); routinely run under 21 locally |
| ORM | Spring Data JPA + Hibernate | 6.x |
| Database | MySQL | 8.0 |
| Schema migrations | Flyway | owns schema in prod (`ddl-auto=validate`); Hibernate `ddl-auto=update` in dev |
| Security | Spring Security | 6.x — stateless JWT filter chain |
| Real-time | Spring WebSocket + STOMP | `spring-boot-starter-websocket`, simple broker on `/topic` |
| AI | OpenAI Chat Completions via `RestClient` | optional — no-op unless `OPENAI_API_KEY` set |
| JWT | JJWT | 0.11.5 (HS256 signing) |
| Password Hashing | BCryptPasswordEncoder | 10 rounds |
| Email | Spring Boot Starter Mail | Gmail SMTP |
| Scheduling | `@EnableScheduling` + `@Scheduled` | Daily 8 AM reminders |
| API Docs | Springdoc OpenAPI | 2.8.8 — Swagger UI |
| Build | Maven (mvnw wrapper) | 3.x |
| Container | Docker (eclipse-temurin:17) | Multi-stage build |
| Testing | JUnit 5 + Mockito | — |

### Frontend
| Concern | Technology | Version |
|---|---|---|
| Framework | Next.js (App Router) | 14.2.35 |
| UI Library | React | 18.x |
| Styling | TailwindCSS | 3.4.1 — dark-first design system |
| HTTP Client | Axios | 1.20.0 — interceptors for auth + 401 redirect |
| Real-time client | @stomp/stompjs | 7.3.0 — plain STOMP over native WebSocket, no SockJS |
| Command palette | cmdk | 1.1.1 — same primitive shadcn/ui's `Command` wraps |
| UI Primitives | Radix UI (9+ packages) | various |
| Component Library | shadcn/ui | — (Radix-based) |
| Drag & Drop | @dnd-kit/core + /sortable + /utilities | 6.3 / 10.0 / 3.2 |
| Charts | Recharts | 3.1.0 |
| Icons | lucide-react | 0.525.0 |
| Theme | next-themes | 0.4.6 — system/light/dark |
| Notifications | react-hot-toast | 2.5.2 |
| Testing | Jest 29 + @testing-library/react | 29.7 / 15.0 |

---

## 3. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Browser                                     │
│              Next.js 14 App Router                              │
│         (React 18 · TailwindCSS · Axios · STOMP client)         │
│                    Port 3000                                    │
└──────────────────────────┬───────────────────┬──────────────────┘
                           │  HTTP/JSON          │  WebSocket (STOMP)
                           │  Bearer <jwt>        │  /ws → /topic/project/{id}/tasks
                           ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Spring Boot 3.5.3                              │
│  JwtAuthFilter → Controller → Service → Repository (REST)       │
│  WebSocketConfig → SimpMessagingTemplate (broadcast-only)        │
│                    Port 6060                                    │
│           Swagger UI: /swagger-ui.html                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │  JDBC / JPA (Flyway-versioned in prod)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   MySQL 8.0                                     │
│           Database: projectmanagementdb                         │
│                    Port 3306                                    │
└─────────────────────────────────────────────────────────────────┘
        (optional) OpenAI Chat Completions API — task-description
        generation + project summaries, only called if configured
```

**Request lifecycle:**
1. Axios request interceptor attaches `Authorization: Bearer <token>` from localStorage
2. Spring's `JwtAuthFilter` validates the token on every request
3. Controller extracts authenticated user via `@AuthenticationPrincipal`
4. Service layer enforces authorization (owner-only, member-only, author-only, manager+)
5. Response interceptor auto-redirects to `/login` on any 401
6. For task create/update/delete, the controller also broadcasts a `TaskEvent` over `/topic/project/{id}/tasks` and persists an `ActivityLog` row — the live feed and the durable history are written from the same call site so they can't drift apart

---

## 4. Project Structure

```
TaskForge/
├── backend/
│   └── src/main/java/com/projectmgmttool/backend/
│       ├── config/
│       │   ├── SecurityConfig.java       Filter chain, env-configurable CORS, endpoint whitelisting
│       │   ├── WebSocketConfig.java      STOMP endpoint (/ws) + simple broker (/topic)
│       │   ├── DemoDataSeeder.java       Seeds a demo account/project for live-demo mode
│       │   ├── MailConfig.java           JavaMailSender bean
│       │   └── SwaggerConfig.java        OpenAPI metadata + JWT bearer scheme
│       ├── controller/                   9 controllers, 25 REST endpoints
│       │   ├── AuthController.java        /api/auth/*
│       │   ├── ProjectController.java     /api/projects/*
│       │   ├── TaskController.java        /api/tasks/* (+ WebSocket broadcast + activity log write)
│       │   ├── CommentController.java     /api/comments/*
│       │   ├── ProjectMemberController.java /api/project-members/*
│       │   ├── DashboardController.java   /api/dashboard/*
│       │   ├── UserController.java        /api/users/me — profile read/update
│       │   ├── AIController.java          /api/ai/* — status, task-description, project-summary
│       │   └── ActivityController.java    /api/activity/{projectId} — persisted history
│       ├── dto/                          17+ DTOs (request + response shapes)
│       ├── entity/                       6 JPA entities + 3 enums (ActivityLog added)
│       ├── exception/                    GlobalExceptionHandler + custom exceptions
│       ├── repository/                   6 Spring Data JPA repositories
│       ├── security/                     JwtUtil, JwtAuthFilter, CustomUserDetailsService
│       └── service/                      AuthService, ProjectService, TaskService, CommentService,
│                                          ProjectMemberService, DashboardService, ReminderService,
│                                          AIService — flat, no more empty Impl/ stub classes
│
├── backend/src/main/resources/
│   ├── application.properties            Shared config; profile selected via SPRING_PROFILES_ACTIVE
│   ├── application-dev.properties        Local defaults, ddl-auto=update, dev-only JWT fallback
│   ├── application-prod.properties       No fallbacks — fails fast if secrets/DB URL are unset;
│   │                                      ddl-auto=validate, Flyway owns the schema
│   └── db/migration/
│       ├── V1__init.sql                  Baseline schema (users, projects, tasks, project_members, comments)
│       └── V2__activity_logs.sql         activity_logs table
│
├── frontend/src/
│   ├── app/                              9 routes + custom 404
│   │   ├── layout.js                     ThemeProvider + AuthProvider + CommandPalette + Toaster
│   │   ├── page.js                       Landing (auto-redirect if authed)
│   │   ├── login/page.js
│   │   ├── register/page.js
│   │   ├── dashboard/page.js             Personal stats + recent projects + recent tasks
│   │   ├── projects/page.js              Project list — create / edit / delete
│   │   ├── projects/[id]/page.js         Project workspace — Board / Members / Activity / Analytics
│   │   ├── my-tasks/page.js              All tasks assigned to me
│   │   ├── profile/page.js               Real profile page (name, email)
│   │   ├── settings/page.js              Real settings page
│   │   └── not-found.js                  Styled custom 404
│   ├── components/
│   │   ├── auth/ProtectedRoute.jsx       Auth guard — redirects to /login
│   │   ├── layout/Navbar.jsx             Nav + theme toggle + notifications + ⌘K search
│   │   ├── layout/CommandPalette.jsx     Global ⌘K palette — navigate, projects, my tasks
│   │   ├── layout/NotificationCenter.jsx Bell dropdown
│   │   ├── tasks/KanbanBoard.jsx         DnD board — 4 columns
│   │   ├── tasks/TaskModal.jsx           Create / Edit task dialog (+ "Generate with AI" button)
│   │   ├── tasks/TaskDetailModal.jsx     Read-only detail + CommentSection
│   │   ├── tasks/TaskFilters.jsx         Status filter tabs + 5 stat cards
│   │   ├── tasks/CommentSection.jsx      Comment list + add + delete
│   │   ├── projects/ActivityFeed.jsx     Persisted per-project activity/audit log tab
│   │   ├── dashboard/ProjectAnalytics.jsx Charts — Recharts
│   │   ├── dashboard/AIProjectSummary.jsx AI-generated plain-English project status card
│   │   └── ui/                           16+ shadcn/ui components (incl. Command)
│   ├── contexts/AuthContext.js           Global auth state
│   ├── hooks/
│   │   ├── use-toast.js
│   │   ├── use-ai-status.js              Cached "is AI enabled" check
│   │   └── use-project-socket.js         STOMP subscription for one project's live board
│   ├── lib/
│   │   ├── utils.js                      cn() = clsx + tailwind-merge
│   │   └── task-ui.js                    Shared status/priority → label/color mappings
│   └── services/api.js                   Axios instance + 25 API functions across 9 API objects
│
├── QA_TEST_PLAN.md                       Manual QA checklist used for the hardening pass
├── docker-compose.yml                    MySQL + Backend + Frontend
└── .env.example
```

---

## 5. Backend — Entities & Data Model

### Relationships
```
User ──── owns many ──────────────────────► Project
  │                                             │
  │ assigned to many                      has many │
  ▼                                             ▼
Task ◄──── belongs to project ──────────── Project
  │
  └── has many ──► Comment ◄── authored by ── User

ProjectMember: User ↔ Project  (role: ADMIN | MANAGER | MEMBER)

ActivityLog: flat rows keyed by plain projectId/taskId UUID columns
             (not @ManyToOne — a deleted task's history survives the delete)
```

### Enums
```java
enum Role       { ADMIN, MANAGER, MEMBER }          // used in User (global) AND ProjectMember (project-scoped)
enum TaskStatus { TODO, IN_PROGRESS, DONE, PENDING } // all 4 stored as STRING in DB
enum Priority   { LOW, MEDIUM, HIGH }
```

### `User`, `Project`, `Task`, `ProjectMember`, `Comment`
Unchanged from the original design — see the entity source for exact fields. Cascade delete on `Project` still removes its tasks, members, and comments via `orphanRemoval = true`.

### `ActivityLog` Entity (new)
```java
@Id @GeneratedValue(strategy = UUID)   UUID id
String type          // CREATED | UPDATED | DELETED
UUID taskId
String taskTitle
UUID projectId
String actorName
String actorEmail
LocalDateTime createdAt = LocalDateTime.now()
```
Deliberately flat — `projectId`/`taskId` are plain UUID columns, not JPA relations, so a project or task's activity history survives even after the row it refers to is deleted. Written from `TaskController#broadcast`, the same call site that pushes the live WebSocket event (see [§14](#14-real-time-collaboration-websocketstomp)).

### `DashboardResponse` DTO
```java
{
  Map<String, Integer> taskStatusCounts,  // {"TODO":3, "IN_PROGRESS":2, "DONE":5, "PENDING":1}
  Map<String, Long> tasksPerUser,         // {"user@email.com": 4}
  long totalTasks,
  long completedTasks,
  long pendingTasks,
  long inProgressTasks,
  double completionRate,                  // 0-100
  long overdueTasks,
  int totalMembers
}
```

---

## 6. Backend — All 25 API Endpoints

| Method | Endpoint | Auth | Authorization | Description |
|---|---|---|---|---|
| POST | `/api/auth/register` | Public | — | Register, returns JWT |
| POST | `/api/auth/login` | Public | — | Login, returns JWT |
| GET | `/api/projects` | Required | Any member | All visible projects (owned + member) |
| POST | `/api/projects` | Required | Any | Create a project |
| GET | `/api/projects/{id}` | Required | Owner or member | Project details |
| PUT | `/api/projects/{id}` | Required | Owner only | Update project name/description |
| DELETE | `/api/projects/{id}` | Required | Owner only | Delete project + cascade |
| GET | `/api/tasks/project/{id}` | Required | Member | Tasks for a project (optional `?status=`) |
| GET | `/api/tasks` | Required | Any | My assigned tasks |
| POST | `/api/tasks` | Required | Member | Create a task → broadcasts + logs activity |
| PUT | `/api/tasks/{id}` | Required | Owner or Manager | Update task → broadcasts + logs activity |
| DELETE | `/api/tasks/{id}` | Required | Owner or Manager | Delete task → broadcasts + logs activity |
| GET | `/api/comments/task/{id}` | Required | Member | Comments on a task (newest first) |
| POST | `/api/comments/add` | Required | Member | Add a comment |
| DELETE | `/api/comments/{id}` | Required | Comment author | Delete own comment |
| POST | `/api/project-members/invite` | Required | Owner only | Invite member by email |
| GET | `/api/project-members/{id}` | Required | Owner or member | Project members list |
| GET | `/api/dashboard/{projectId}` | Required | Member | Project stats |
| GET | `/api/dashboard/my-dashboard` | Required | Any | Personal task stats |
| GET | `/api/users/me` | Required | Self | Current profile |
| PUT | `/api/users/me` | Required | Self | Update own name |
| GET | `/api/ai/status` | Public | — | Whether AI features are enabled (lets the UI hide the affordance) |
| POST | `/api/ai/task-description` | Required | Any | Generate a task description from its title |
| GET | `/api/ai/project-summary/{projectId}` | Required | Owner or member | Plain-English AI project status summary |
| GET | `/api/activity/{projectId}` | Required | Owner or member | Last 50 activity-log events, newest first |

Plus **1 WebSocket (STOMP) endpoint**: `/ws`, broadcasting to `/topic/project/{projectId}/tasks` — see [§14](#14-real-time-collaboration-websocketstomp).

**Error response shape (all errors):**
```json
{ "status": 403, "message": "Access denied", "timestamp": "...", "path": "/api/..." }
```

**Custom repository queries worth knowing:**
```java
// ProjectRepository — powers GET /api/projects
@Query("SELECT DISTINCT p FROM Project p LEFT JOIN p.members m WHERE p.owner.id = :userId OR m.user.id = :userId")
List<Project> findAllProjectsVisibleToUser(@Param("userId") String userId);

// TaskRepository — powers GET /api/tasks (my tasks)
@Query("SELECT t FROM Task t WHERE t.assignee.email = :email")
List<Task> findTasksAssignedToUser(@Param("email") String email);

// CommentRepository — returns newest first
List<Comment> findByTaskIdOrderByCreatedAtDesc(String taskId);

// ActivityLogRepository — powers GET /api/activity/{projectId}
List<ActivityLog> findTop50ByProjectIdOrderByCreatedAtDesc(UUID projectId);
```

---

## 7. Backend — Services & Business Logic

### `AuthService`
- `register()`: existsByEmail check (409) → BCrypt encode → save User with role MEMBER → generate JWT
- `login()`: findByEmail (401 if missing) → BCrypt.matches (401 if wrong) → generate JWT

### `ProjectService`
- `getAllProjects()`: calls `findAllProjectsVisibleToUser(userId)` — DISTINCT JPQL covers owned + member
- `getProjectById()`: owner-or-member check — reused as-is by `AIController` and `ActivityController` for their own project-scoped authorization, so a new project-scoped feature never has to re-derive the rule
- `updateProject()`: owner-only check → update name/description → return DTO
- `deleteProject()`: owner-only check → JPA cascade handles tasks, members, comments

### `TaskService`
- `createTask()`: loads project → optionally loads assignee by email → saves Task
- `updateTask()` / `deleteTask()`: allows project owner OR ProjectMember with role MANAGER or ADMIN
- `deleteTask()` returns the deleted `Task` (not `void`) so the controller has something to broadcast/log after the row is gone — safe because the in-memory entity still has its fields populated post-delete
- `getMyTasks()`: `findTasksAssignedToUser(userEmail)`

### `CommentService`
- `addComment()`: maps request text → `comment.setContent(text)`
- `deleteComment()`: checks `comment.getAuthor().getEmail().equals(userEmail)` → 403 if not author

### `DashboardService`
- `getProjectDashboard()`: groups tasks by status + by assignee email, counts overdue (dueDate < today && status != DONE)
- `getUserDashboard()`: same computation scoped to `findTasksAssignedToUser(email)`

### `ReminderService`
```java
@Scheduled(cron = "0 0 8 * * *")   // Every day at 8:00 AM
public void sendDailyReminders()
```
Finds tasks due in next 24h, not DONE → sends email to assignee via JavaMailSender → Gmail SMTP.

### `AIService` (new)
- `isEnabled()`: `true` only when `openai.api-key` is configured — the frontend calls this once and hides every AI affordance entirely rather than show a button that always fails
- `generateTaskDescription(title, projectName)`: single `RestClient` call to OpenAI's chat completions endpoint
- `generateProjectSummary(...)`: same pattern, fed the project's dashboard stats and overdue task titles
- Deliberately built on Spring's `RestClient` rather than a full OpenAI SDK — one stable-shaped HTTP call doesn't need a dependency for it

---

## 8. Backend — Security & JWT

### `JwtUtil`
- **Algorithm:** HS256
- **Subject:** `user.getEmail()`
- **Claims:** `role`, `userId`
- **Expiry:** configurable via `JWT_EXPIRATION` (default 86400000ms = 24h)
- **Key:** `Keys.hmacShaKeyFor(Decoders.BASE64.decode(jwtSecret))`

### JWT payload
```json
{ "sub": "user@email.com", "role": "MEMBER", "userId": "uuid", "iat": 000, "exp": 000 }
```

### `JwtAuthFilter` (`OncePerRequestFilter`)
```
Request arrives
  ├─ No Authorization / not "Bearer " prefix → skip, continue chain
  ├─ Extract token
  ├─ extractEmail(token) → loadUserByUsername(email) → isTokenValid()
  ├─ Valid: set UsernamePasswordAuthenticationToken in SecurityContextHolder
  └─ Invalid/Expired: continue without auth → Spring Security returns 401
```

### `SecurityConfig`
- CSRF disabled (stateless)
- CORS: **now environment-configurable** via `CORS_ALLOWED_ORIGINS` (comma-separated), defaults to `http://localhost:3000` for local dev — no longer hardcoded
- Session: `STATELESS` (no server-side sessions)
- Permit all: `/api/auth/**`, `/swagger-ui/**`, `/v3/api-docs/**`, `/error`, `/actuator/health`, `/ws/**` (the STOMP handshake is a plain HTTP upgrade request, so it needs the same public-endpoint treatment)
- All other requests: `authenticated()`

### Per-profile secrets
- **`dev`**: `JWT_SECRET` falls back to a clearly-labeled dev-only default so `mvnw spring-boot:run` works out of the box
- **`prod`**: no fallback at all — `JWT_SECRET`, DB credentials, and `SPRING_DATASOURCE_URL` are all required from the environment; the app fails to start rather than silently run with an insecure default

### Exception Handling (`@RestControllerAdvice`)
| Exception | HTTP Status |
|---|---|
| `UserNotFoundException` | 404 |
| `EmailAlreadyExistsException` | 409 |
| `CustomApiException` | whatever status code it carries |
| `MethodArgumentNotValidException` | 400 |
| `AccessDeniedException` | 403 |
| `HttpMessageNotReadableException` | 400 |
| `RuntimeException` / `Exception` (catch-all) | 500 |

---

## 9. Frontend — Pages

### `/` — Landing Page
Auto-redirects to `/dashboard` if token in localStorage. Otherwise shows hero with "Get Started" → `/register` and "Sign In" → `/login`, plus a live demo-mode entry point.

### `/login`, `/register`
Standard auth forms wired to `useAuth()`.

### `/dashboard` — Dashboard
Parallel data fetch (`Promise.all`) across projects, personal dashboard stats, and my-tasks. Stat cards, recent projects, recent tasks with priority/status badges and overdue detection.

### `/projects` — Project List
CRUD for projects: create dialog, edit dialog, delete. All state updates local — no page reloads.

### `/projects/[id]` — Project Workspace
Parallel fetch on mount (project + tasks + members). **4 tabs:**
- **Board** — `<KanbanBoard>` with drag-and-drop, live-updated over WebSocket, pulsing "● Live" badge next to the title when connected
- **Members** — invite by email + role, member list with join date
- **Activity** (new) — `<ActivityFeed>`, the persisted audit log for this project
- **Analytics** — `<ProjectAnalytics>` with Recharts, plus an AI-generated project status summary card at the top

5 stat cards: Total / To Do / In Progress / Pending / Done.

### `/my-tasks` — My Tasks
Fetches tasks assigned to me. Filter tabs: ALL / To Do / In Progress / Pending / Done. Overdue badge. "View in Project" link.

### `/profile`, `/settings` (new — were previously placeholders)
Real pages backed by `/api/users/me`: view/update display name, see account email.

### `not-found.js` (new)
Styled custom 404 matching the app's dark-first design system, replacing the framework default.

---

## 10. Frontend — Components

### `KanbanBoard` — `@dnd-kit` drag and drop
4 columns: To Do / In Progress / Pending / Done. `onDragEnd` determines new column from `over.id` → calls `onTaskEdit` → parent calls `tasksAPI.update()`.

### `TaskModal` — Create / Edit Dialog
Props: `isOpen`, `onClose`, `onSave`, `task`, `projectMembers`, `projectName`, `loading`. Includes a "✨ Generate with AI" button next to the Description field, shown only when `useAiStatus()` reports AI is enabled.

### `CommandPalette` (new) — global ⌘K
Listens for `Cmd/Ctrl+K` and a custom `open-command-palette` window event (also fired by a "Search ⌘K" button in the Navbar). Lazy-loads projects + my-tasks on first open only. Groups: Navigate / Actions / Projects / My Tasks. Every item has an explicit `value` so keyboard-select never desyncs from the filtered list (a real bug found and fixed during build — cmdk's implicit value-from-text extraction is unreliable when an item mixes an icon with text).

### `ActivityFeed` (new)
Fetches `GET /api/activity/{projectId}`, renders the last 50 events (actor, verb, task title, relative time). Accepts a `refreshToken` prop the parent bumps on every live WebSocket event so the tab updates without switching away and back.

### `AIProjectSummary` (new)
Self-contained card, renders `null` if AI is disabled. "Generate" / "Regenerate" button calling `/api/ai/project-summary/{id}`.

### `CommentSection`, `ProjectAnalytics`, `ProtectedRoute`, `NotificationCenter`, `AuthContext`
Unchanged in shape from the original design — see source for details. `ProjectAnalytics` now leads with the AI summary card.

---

## 11. Frontend — Auth & API Layer

### Axios Instance (`src/services/api.js`)
```js
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:6060/api';
const api = axios.create({ baseURL: API_BASE_URL, headers: { 'Content-Type': 'application/json' } });
```
`NEXT_PUBLIC_API_URL` is now actually read (previously set in `docker-compose.yml` but silently ignored — fixed).

### Request Interceptor
Reads the bearer token fresh from `localStorage` on every request (not from a pre-set default header) — necessary because `AuthContext` sets headers on the global `axios` import while `api.js` uses its own `axios.create()` instance. Note: since `localStorage` is shared per browser origin, two different accounts logged in across two tabs of the *same* browser share one token (last login wins) — standard SPA behavior, not unique to this app.

### Response Interceptor (auto logout on 401)
Clears localStorage and hard-redirects to `/login` on any 401.

### WebSocket client (`use-project-socket.js`, new)
```js
const WS_URL = API_BASE_URL.replace(/^http/, 'ws').replace(/\/api\/?$/, '') + '/ws';
```
Plain STOMP over native WebSocket (`@stomp/stompjs`, no SockJS). Subscribes to `/topic/project/{projectId}/tasks` for as long as the board is mounted; `client.deactivate()` on unmount.

---

## 12. Frontend — All 25 API Functions

### `authAPI` (2)
```js
login: (email, password) => api.post('/auth/login', { email, password })
register: (name, email, password) => api.post('/auth/register', { name, email, password })
```

### `projectsAPI` (5)
```js
create, getAll, getById, update, delete
```

### `projectMembersAPI` (2)
```js
invite: (projectId, userEmail, role) => api.post('/project-members/invite', { projectId, userEmail, role })
getMembers: (projectId) => api.get(`/project-members/${projectId}`)
```

### `tasksAPI` (5)
```js
create, update, getMyTasks, getByProject, delete
```

### `commentsAPI` (3)
```js
add, getByTask, delete
```

### `activityAPI` (1, new)
```js
getForProject: (projectId) => api.get(`/activity/${projectId}`)
```

### `dashboardAPI` (2)
```js
getProjectSummary, getUserDashboard
```

### `usersAPI` (2, new)
```js
getMe: () => api.get('/users/me')
updateMe: (name) => api.put('/users/me', { name })
```

### `aiAPI` (3, new)
```js
getStatus: () => api.get('/ai/status')
generateTaskDescription: (title, projectName) => api.post('/ai/task-description', { title, projectName })
getProjectSummary: (projectId) => api.get(`/ai/project-summary/${projectId}`)
```

---

## 13. Integration — Full Request Flows

### Create Task → Appears on Kanban (+ live to everyone else)
```
TaskModal.onSave({ title, status:"PENDING", priority:"HIGH", assigneeEmail })
  → tasksAPI.create(projectId, ...)
  → POST /api/tasks
  → TaskService.createTask() → saves Task entity
  → TaskController broadcasts TaskEvent to /topic/project/{id}/tasks
    + persists an ActivityLog row (same call site — can't drift apart)
  → Response: TaskDTO
  → Creator's tab: tasks = [...tasks, response.data] → KanbanBoard re-renders
  → Every other open tab on that project: useProjectSocket's onEvent fires
    → not the actor's own email → toast "X created 'Y'" + board refetch
    → Activity tab's refreshToken bumps → new row appears without switching tabs
```

### Drag Task to Different Column
Same as before — `onDragEnd` → `tasksAPI.update()` → `PUT /api/tasks/{id}`, now also broadcasting + logging like create/delete.

### Comment Field Mapping
Unchanged — `comment.content`, `comment.author?.name`, `comment.author?.email`.

### Dashboard (Parallel Fetch)
Unchanged — `Promise.all([getAll(), getUserDashboard(), getMyTasks()])`.

---

## 14. Real-Time Collaboration (WebSocket/STOMP)

**Why broadcast-only, no per-message auth:** the actual mutation always goes through the existing authenticated REST endpoint first — WebSocket is a notification channel, not a write path. The event payload (`TaskEvent`) deliberately carries no task content, just `type`, `taskId`, `taskTitle`, `projectId`, `actorName`, `actorEmail`. The topic name is scoped by project id, so only a client that already legitimately loaded that project over the real API has any reason to subscribe to it.

**Backend (`WebSocketConfig` + `TaskController`):**
```java
registry.addEndpoint("/ws").setAllowedOriginPatterns(allowedOrigins.split(","));
registry.enableSimpleBroker("/topic");
registry.setApplicationDestinationPrefixes("/app");

// in TaskController, one call site used by create/update/delete:
private void broadcast(String type, Task task, String actorEmail) {
    ...
    messagingTemplate.convertAndSend("/topic/project/" + projectId + "/tasks", event);
    activityLogRepository.save(new ActivityLog(type, task.getId(), task.getTitle(), projectId, actorName, actorEmail));
}
```

**Frontend (`useProjectSocket` hook):** subscribes on mount, exposes a `connected` boolean that drives a pulsing "● Live" badge, calls back with every event (including the viewer's own — the caller decides whether to skip those).

**Verification note:** the delivery pipeline was verified with a hand-rolled raw STOMP client (manual `CONNECT` / `SUBSCRIBE` frames over a plain `WebSocket`) against the live dev server, confirming the exact expected `MESSAGE` frame arrives on task creation — independent of any frontend code.

---

## 15. AI Task Assistant

Optional, OpenAI-backed, and designed to degrade completely gracefully:

- `GET /api/ai/status` returns `{ enabled: boolean }` based solely on whether `OPENAI_API_KEY` is set
- The frontend calls this once (`useAiStatus` hook, module-level cached) and **hides every AI-related button entirely** when disabled, rather than showing one that always fails
- `POST /api/ai/task-description` — generates a task description from just a title + project name, surfaced as a "✨ Generate with AI" button in `TaskModal`
- `GET /api/ai/project-summary/{projectId}` — plain-English status summary fed the project's live dashboard stats and up to 5 overdue task titles, surfaced as a card at the top of the Analytics tab
- Built on Spring's `RestClient` (no separate OpenAI SDK dependency) for a single, stable-shaped HTTP call
- Verified across all three real states during development: disabled (no key), enabled-but-failing (bad key → clean 502/503, not a crash), and enabled-and-working

---

## 16. Command Palette & Activity Feed

**Command palette:** global `Cmd/Ctrl+K` (also a "Search ⌘K" button in the Navbar), built on `cmdk` the same way shadcn/ui's own `Command` component does. Groups: Navigate, Actions, Projects, My Tasks — the latter two lazy-load on first open only. See [§10](#10-frontend--components) for the value-desync bug this surfaced and fixed.

**Activity feed:** the durable counterpart to the live WebSocket toasts — those are gone the moment you miss them, this is what you see opening a project days later. New "Activity" tab on the project workspace, backed by `GET /api/activity/{projectId}`, showing the last 50 create/update/delete events with actor, verb, task title, and relative time.

---

## 17. Test Suite

### Frontend — 57 tests, 5 suites
| Suite | Tests | Key Coverage |
|---|---|---|
| `api.test.js` | 20 | API functions, request/response interceptors |
| `CommentSection.test.jsx` | 11 | Field mapping, author nesting, delete auth, optimistic UI |
| `KanbanBoard.test.jsx` | 7 | 4 columns including PENDING, task placement |
| `TaskModal.test.jsx` | 12 | Status dropdown, create/edit modes, validation |
| `ProjectsPage.test.jsx` | 7 | Edit dialog, update call, local state update |

> ⚠️ The four newest features (command palette, AI assistant, WebSocket hook, activity feed) don't yet have dedicated frontend unit tests — they were verified live (Playwright + a raw STOMP probe) rather than in the Jest suite. Worth closing before calling this fully "tested," not just "verified."

```bash
cd frontend && npm test
npm run test:coverage
```

### Backend — 36 tests, 13 test files
**Controller tests (integration):** `@SpringBootTest(webEnvironment=RANDOM_PORT)` + `TestRestTemplate`.
**Service tests (unit):** `@ExtendWith(MockitoExtension.class)` with mocked repositories.

| File | Scenarios |
|---|---|
| `AuthServiceTest` | Register success, 409 conflict, login success, bad password 401 |
| `ProjectServiceTest` | Create, get all, delete by owner, delete by non-owner 403 |
| `TaskServiceTest` | Create with assignee, get by project, update by MANAGER, update by non-manager 403, delete-returns-Task |
| `CommentServiceTest` | Add comment, get by task, delete by author, delete by non-author 403 |
| `ProjectMemberServiceTest` | Invite success, non-owner 403, duplicate 409, user not found 404 |
| `DashboardServiceTest` | Project dashboard stats, personal dashboard stats |

> No dedicated `AIServiceTest` or `ActivityController` test yet either — same gap as the frontend, both features were verified live against a running server rather than with an automated test.

```bash
cd backend && ./mvnw test
```

---

## 18. Docker & Deployment

### `docker-compose.yml` Service Graph
```yaml
db:       MySQL 8 — port 3306 — Volume: mysql_data — Healthcheck: mysqladmin ping/10s
backend:  Spring Boot — port 6060 — depends_on: db (condition: service_healthy)
          SPRING_PROFILES_ACTIVE=prod, CORS_ALLOWED_ORIGINS, OPENAI_API_KEY passthrough
frontend: Next.js — port 3000 — depends_on: backend
```

**Fixed bug:** the backend service previously never set `SPRING_PROFILES_ACTIVE`, so it silently defaulted to `dev` inside the container and ignored `SPRING_DATASOURCE_URL` (which points at `localhost:3306`, unreachable inside a container). Now explicit.

**Access points:**
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:6060`
- Swagger UI: `http://localhost:6060/swagger-ui.html`
- MySQL: `localhost:3306`

### Environment Variables
| Variable | Required | Notes |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | prod deploys | `dev` or `prod` — no fallback assumption in containers |
| `SPRING_DATASOURCE_URL` / `DB_USERNAME` / `DB_PASSWORD` | prod | No defaults in prod profile — fails fast if unset |
| `JWT_SECRET` | prod | No fallback in prod — must be a real secret, min 32 chars |
| `JWT_EXPIRATION` | No | default `86400000` (24h) |
| `CORS_ALLOWED_ORIGINS` | recommended | comma-separated, now actually configurable (was hardcoded) |
| `OPENAI_API_KEY` | No | leave blank to disable AI features entirely |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | No | needed for reminder emails |
| `NEXT_PUBLIC_API_URL` | recommended | now actually read by the frontend (was previously ignored) |

---

## 19. Key Engineering Decisions

**Monorepo** — single clone, shared CI/CD config, environment variables in one `.env`.

**Stateless JWT auth** — no server-side sessions; 24h expiry; auto-redirect on 401.

**Broadcast-only WebSocket, no per-message auth** — the write path is always the authenticated REST endpoint; the socket is a "something changed, go refetch" notification, deliberately carrying no task content, scoped by project id in the topic name.

**One call site for live + durable history** — `TaskController#broadcast` pushes the WebSocket event *and* writes the `ActivityLog` row, so the ephemeral and persisted views of "what happened" can never drift apart.

**Graceful AI degradation** — a status endpoint lets the frontend hide AI UI entirely rather than show a button that always fails; verified across disabled / enabled-but-failing / enabled-and-working states.

**Flyway owns prod schema, Hibernate owns dev schema** — `ddl-auto=update` for fast local iteration, `ddl-auto=validate` + versioned migrations in prod so a schema mismatch fails loudly instead of silently auto-altering a production table.

**Fail-fast prod config** — no insecure fallbacks for `JWT_SECRET` or DB credentials in the prod profile; the app refuses to start rather than run with a default secret.

**Role-based authorization at service layer** — not just controllers, so a new controller reusing an existing service inherits the rule automatically (see `AIController`/`ActivityController` reusing `ProjectService.getProjectById`'s owner-or-member check).

---

## 20. Known Issues

### Fixed since the last audit
- ~~`service/Impl/` empty stub classes~~ — deleted
- ~~`JavaPrac.java` scratch file~~ — deleted
- ~~CORS hardcoded to `localhost:3000`~~ — now env-configurable
- ~~`ddl-auto=update` in production~~ — prod now uses Flyway + `ddl-auto=validate`
- ~~JWT secret insecure fallback~~ — prod profile has no fallback, fails fast
- ~~`baseURL` hardcoded, `NEXT_PUBLIC_API_URL` ignored~~ — both fixed
- ~~No real-time updates, board doesn't sync between users~~ — WebSocket/STOMP added
- ~~No activity/audit history~~ — persisted ActivityLog + Activity tab added

### Still open
| Priority | Issue |
|---|---|
| 🟠 | No rate limiting on `/api/auth/**` — open to brute-force |
| 🟠 | JWT in localStorage — XSS risk, should be httpOnly cookie |
| 🟡 | `CommentController` returns raw entity (not DTO) — exposes internal shape |
| 🟡 | New features (AI, command palette, WebSocket hook, activity feed) lack dedicated automated tests — verified live, not in CI |
| 🟡 | `window.confirm()` for delete — should be a styled dialog |
| 🟢 | No pagination — all data loaded at once; activity log caps at last 50 with no "load more" |
| 🟢 | WebSocket has no per-message auth (deliberate trade-off, see §14 — worth re-examining if task content is ever put on the socket) |
| 🟢 | No TypeScript or PropTypes — all components untyped |
| 🟢 | No CI pipeline configured on the repo yet — verification is local (`lint` + `jest` + `mvnw test` + `npm run build`) before every commit, not automated on push |

---

## 21. How to Run Locally

### Docker (Recommended)
```bash
git clone https://github.com/harshcode1/TaskForge.git
cd TaskForge
cp .env.example .env
# Edit .env: set JWT_SECRET to a strong random string (min 32 chars)
docker-compose up --build
```

### Local Development

**1. Database**
```sql
CREATE DATABASE projectmanagementdb;
```

**2. Backend**
```bash
cd backend
export DB_USERNAME=your_user
export DB_PASSWORD=your_password
export JWT_SECRET=your-secret-key-minimum-32-characters
# Optional — leave unset to run without AI features:
export OPENAI_API_KEY=sk-...
./mvnw spring-boot:run
# API at http://localhost:6060 · Swagger at http://localhost:6060/swagger-ui.html
# WebSocket endpoint at ws://localhost:6060/ws
```

**3. Frontend**
```bash
cd frontend
npm install
npm run dev
# App at http://localhost:3000
```

---

## 22. AI Resume Reference Block

> Copy and paste the entire block below when asking any AI to write or update the TaskForge entry in your resume, LinkedIn, or portfolio.

---

**Project:** TaskForge
**GitHub:** https://github.com/harshcode1/TaskForge
**Type:** Full-stack web application — monorepo

**One-line description:**
A full-stack project management platform (Jira/Trello-inspired) with a Spring Boot + WebSocket API, a Next.js frontend, JWT auth, live multi-user collaboration, an AI-assisted task workflow, a global command palette, a persisted activity/audit log, drag-and-drop Kanban, role-based access control, and Docker Compose deployment.

**Tech stack:**
- **Backend:** Java 17, Spring Boot 3.5.3, Spring Security 6, Spring WebSocket/STOMP, Spring Data JPA, Hibernate, MySQL 8, Flyway, JJWT (HS256), BCrypt, Spring Mail, OpenAI API integration via Spring `RestClient`, Springdoc OpenAPI (Swagger), JUnit 5, Mockito, Maven, Docker
- **Frontend:** Next.js 14 (App Router), React 18, TailwindCSS 3.4, Axios, @stomp/stompjs, cmdk, shadcn/ui, Radix UI, @dnd-kit, Recharts, next-themes, Jest 29, React Testing Library

**Core features:**
- Real-time collaborative Kanban board: WebSocket/STOMP broadcast on task changes, live presence indicator, teammate-action toasts, automatic board refresh
- AI-assisted task workflow: OpenAI-backed task description generation and plain-English project status summaries, with full graceful degradation when unconfigured
- Global Cmd+K command palette for navigation and search across projects and tasks
- Persisted activity feed / audit log per project, sourced from the same event pipeline as the live broadcast
- Project management: create projects, invite members with role-based access (Admin / Manager / Member)
- Task management: title, description, priority, 4-state status, due date, assignee
- Task comments with add and author-only delete
- Personal "My Tasks" page with overdue detection and status filter tabs
- Dashboard with personal stats, recent projects, completion rate; project analytics with Recharts
- Scheduled email reminders: daily 8 AM emails for tasks due in the next 24h
- Dark-first design system with light/dark/system theme support

**Technical highlights:**
- Designed and shipped a live collaboration feature end-to-end: Spring WebSocket/STOMP broadcast, a deliberately thin/broadcast-only event payload (no sensitive data on the socket, no per-message auth needed since mutations always go through authenticated REST first), and a frontend STOMP hook — verified with a hand-rolled raw protocol client against the live server, independent of the frontend
- Built a graceful-degradation pattern for an optional AI integration: a status endpoint the frontend checks once to hide affordances entirely rather than show a button that always fails, verified across all three real states (disabled / failing / working)
- Diagnosed and fixed a real, previously-silent production deployment bug (missing `SPRING_PROFILES_ACTIVE` in Docker Compose causing the backend to ignore its configured datasource)
- Migrated schema ownership from Hibernate auto-DDL to versioned Flyway migrations in production, keeping fast Hibernate `ddl-auto=update` iteration in dev — fail-fast startup in prod if secrets or DB config are missing, with zero insecure fallbacks
- Stateless JWT auth: HS256 token generation, `OncePerRequestFilter` validation, auto-redirect on 401, localStorage rehydration on refresh
- Role-based authorization enforced at the service layer and reused across controllers (a new AI/Activity endpoint inherits the same owner-or-member check as every existing project-scoped endpoint, with no duplicated logic)
- `Promise.all()` for parallel API calls — eliminated N+1 sequential fetches on the dashboard and project detail page
- JPQL custom query for project visibility; cascade delete via JPA `orphanRemoval = true`
- Multi-stage Docker builds (JDK→JRE backend, Next.js standalone frontend); Compose with MySQL healthcheck and profile-aware backend startup
- 57 frontend tests (Jest + RTL) + 36 backend tests (JUnit 5 + Mockito) across 13 files — interceptors, field mapping, authorization, drag-drop columns, delete-returns-entity semantics

**Numbers to use in resume bullets:**
- 25 REST API endpoints across 9 controllers, plus 1 WebSocket (STOMP) endpoint
- 25 frontend API functions across 9 API modules
- 57 frontend tests across 5 suites; 36 backend tests across 13 files
- 6 JPA entities, 4 task statuses, 3 project roles
- 1-command Docker Compose setup (3 containers: MySQL + Spring Boot + Next.js)

---

*Last updated: September 2026 — production-hardening pass + real-time collaboration, AI assistant, command palette, and activity feed.*
