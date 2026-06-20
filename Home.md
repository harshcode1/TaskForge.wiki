# TaskForge — Complete Technical Reference

> **Repo:** https://github.com/harshcode1/TaskForge  
> **Stack:** Spring Boot 3.5.3 · Java 17 · MySQL 8 · Next.js 14 · React 18 · Docker

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [Project Structure](#4-project-structure)
5. [Backend — Entities & Data Model](#5-backend--entities--data-model)
6. [Backend — All 18 API Endpoints](#6-backend--all-18-api-endpoints)
7. [Backend — Services & Business Logic](#7-backend--services--business-logic)
8. [Backend — Security & JWT](#8-backend--security--jwt)
9. [Frontend — Pages](#9-frontend--pages)
10. [Frontend — Components](#10-frontend--components)
11. [Frontend — Auth & API Layer](#11-frontend--auth--api-layer)
12. [Frontend — All 26 API Functions](#12-frontend--all-26-api-functions)
13. [Integration — Full Request Flows](#13-integration--full-request-flows)
14. [Test Suite](#14-test-suite)
15. [Docker & Deployment](#15-docker--deployment)
16. [Key Engineering Decisions](#16-key-engineering-decisions)
17. [Known Issues](#17-known-issues)
18. [How to Run Locally](#18-how-to-run-locally)
19. [AI Resume Reference Block](#19-ai-resume-reference-block)

---

## 1. Project Overview

TaskForge is a full-stack project management platform inspired by Jira and Trello. Teams can create projects, invite members with role-based access, create and assign tasks with priorities and due dates, visualize work on a drag-and-drop Kanban board, and collaborate through task comments.

**Monorepo structure:** Spring Boot REST API (backend) + Next.js App Router (frontend), communicating over stateless JWT-authenticated HTTP.

**Key numbers:**
- 18 REST API endpoints across 6 controllers
- 26 frontend API functions in a single Axios service layer
- 57 frontend tests (Jest + React Testing Library) across 5 suites
- 12 backend test files (JUnit 5 + Mockito)
- 4 task statuses: TODO / IN_PROGRESS / PENDING / DONE
- 3 project roles: ADMIN / MANAGER / MEMBER
- 1-command Docker Compose setup

---

## 2. Tech Stack

### Backend
| Concern | Technology | Version |
|---|---|---|
| Framework | Spring Boot | 3.5.3 |
| Language | Java | 17 (LTS) |
| ORM | Spring Data JPA + Hibernate | 6.x |
| Database | MySQL | 8.0 |
| Security | Spring Security | 6.x — stateless JWT filter chain |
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
| Framework | Next.js (App Router) | 14.2.30 |
| UI Library | React | 18.x |
| Styling | TailwindCSS | 3.4.1 |
| HTTP Client | Axios | 1.10.0 — interceptors for auth + 401 redirect |
| UI Primitives | Radix UI (9 packages) | various |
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
│         (React 18 · TailwindCSS · Axios)                        │
│                    Port 3000                                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │  HTTP/JSON
                           │  Authorization: Bearer <jwt>
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Spring Boot 3.5.3                              │
│      JwtAuthFilter → Controller → Service → Repository          │
│                    Port 6060                                    │
│           Swagger UI: /swagger-ui.html                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │  JDBC / JPA
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   MySQL 8.0                                     │
│           Database: projectmanagementdb                         │
│                    Port 3306                                    │
└─────────────────────────────────────────────────────────────────┘
```

**Request lifecycle:**
1. Axios request interceptor attaches `Authorization: Bearer <token>` from localStorage
2. Spring's `JwtAuthFilter` validates the token on every request
3. Controller extracts authenticated user via `@AuthenticationPrincipal`
4. Service layer enforces authorization (owner-only, member-only, author-only)
5. Response interceptor auto-redirects to `/login` on any 401

---

## 4. Project Structure

```
TaskForge/
├── backend/
│   └── src/main/java/com/projectmgmttool/backend/
│       ├── config/
│       │   ├── SecurityConfig.java       Filter chain, CORS, endpoint whitelisting
│       │   ├── MailConfig.java           JavaMailSender bean
│       │   └── SwaggerConfig.java        OpenAPI metadata + JWT bearer scheme
│       ├── controller/                   6 controllers, 18 endpoints
│       │   ├── AuthController.java        /api/auth/*
│       │   ├── ProjectController.java     /api/projects/*
│       │   ├── TaskController.java        /api/tasks/*
│       │   ├── CommentController.java     /api/comments/*
│       │   ├── ProjectMemberController.java /api/project-members/*
│       │   └── DashboardController.java   /api/dashboard/*
│       ├── dto/                          12 DTOs (request + response shapes)
│       ├── entity/                       5 JPA entities + 3 enums
│       ├── exception/                    GlobalExceptionHandler + custom exceptions
│       ├── repository/                   5 Spring Data JPA repositories
│       ├── security/                     JwtUtil, JwtAuthFilter, CustomUserDetailsService
│       ├── service/                      7 service classes (business logic)
│       └── util/AuthUtil.java            getCurrentUserEmail() helper
│
├── frontend/src/
│   ├── app/                              6 routes
│   │   ├── layout.js                     ThemeProvider + AuthProvider + Toaster
│   │   ├── page.js                       Landing (auto-redirect if authed)
│   │   ├── login/page.js
│   │   ├── register/page.js
│   │   ├── dashboard/page.js             Personal stats + recent projects + recent tasks
│   │   ├── projects/page.js              Project list — create / edit / delete
│   │   ├── projects/[id]/page.js         Project workspace — Kanban / Members / Analytics
│   │   └── my-tasks/page.js              All tasks assigned to me
│   ├── components/
│   │   ├── auth/ProtectedRoute.jsx       Auth guard — redirects to /login
│   │   ├── layout/Navbar.jsx             Nav + theme toggle + notifications
│   │   ├── layout/NotificationCenter.jsx Bell dropdown (mock notifications)
│   │   ├── tasks/KanbanBoard.jsx         DnD board — 4 columns
│   │   ├── tasks/TaskModal.jsx           Create / Edit task dialog
│   │   ├── tasks/TaskDetailModal.jsx     Read-only detail + CommentSection
│   │   ├── tasks/TaskFilters.jsx         Status filter tabs + 5 stat cards
│   │   ├── tasks/CommentSection.jsx      Comment list + add + delete
│   │   ├── dashboard/ProjectAnalytics.jsx Charts — Recharts
│   │   └── ui/                           15 shadcn/ui components
│   ├── contexts/AuthContext.js           Global auth state
│   ├── hooks/use-toast.js
│   ├── lib/utils.js                      cn() = clsx + tailwind-merge
│   └── services/api.js                   Axios instance + 26 API functions
│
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
```

### Enums
```java
enum Role       { ADMIN, MANAGER, MEMBER }          // used in User (global) AND ProjectMember (project-scoped)
enum TaskStatus { TODO, IN_PROGRESS, DONE, PENDING } // all 4 stored as STRING in DB
enum Priority   { LOW, MEDIUM, HIGH }
```

### `User` Entity
```java
@Id @GeneratedValue(strategy = UUID)   String id
String name
@Column(unique=true)                   String email
@JsonIgnore                            String password   // BCrypt hash, never in response
@Enumerated(STRING)                    Role role         // GLOBAL role
LocalDateTime createdAt
```

### `Project` Entity
```java
@Id @GeneratedValue(strategy = UUID)   String id
String name
@Column(columnDefinition="TEXT")       String description
LocalDateTime createdAt
@ManyToOne @JsonIgnore                 User owner
@OneToMany(cascade=ALL, orphanRemoval=true) @JsonIgnore   List<Task> tasks
@OneToMany(cascade=ALL, orphanRemoval=true) @JsonIgnore   List<ProjectMember> members
```
Cascade delete: deleting a project removes all its tasks, members, and comments.

### `Task` Entity
```java
@Id @GeneratedValue(strategy = UUID)   String id
String title
@Column(columnDefinition="TEXT")       String description
@Enumerated(STRING)                    TaskStatus status
@Enumerated(STRING)                    Priority priority
LocalDate dueDate                      // date only, serializes as "2025-12-31"
LocalDateTime createdAt
@ManyToOne                             Project project
@ManyToOne(nullable=true)              User assignee    // null if unassigned
@OneToMany(cascade=ALL, orphanRemoval=true) @JsonIgnore   List<Comment> comments
```

### `ProjectMember` Entity
```java
@Id @GeneratedValue(strategy = IDENTITY)   Long id    // ← Long auto-increment, NOT UUID
@ManyToOne(fetch=EAGER)                    User user
@ManyToOne(fetch=EAGER) @JsonIgnore        Project project
@Enumerated(STRING)                        Role role   // PROJECT-SCOPED role
LocalDateTime joinedAt
```

### `Comment` Entity
```java
@Id @GeneratedValue(strategy = UUID)   String id
@Column(columnDefinition="TEXT")       String content    // ← field is "content", NOT "text"
LocalDateTime createdAt
@ManyToOne(fetch=EAGER)                User author       // ← nested object, NOT flat "authorName"
@ManyToOne @JsonIgnore                 Task task
```

**Critical field mapping (source of Bug #2):**
- Backend `Comment.content` → frontend must read `comment.content` (not `comment.text`)
- Backend `Comment.author` → frontend must read `comment.author.name` (not `comment.authorName`)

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

## 6. Backend — All 18 API Endpoints

| Method | Endpoint | Auth | Authorization | Description |
|---|---|---|---|---|
| POST | `/api/auth/register` | Public | — | Register, returns JWT |
| POST | `/api/auth/login` | Public | — | Login, returns JWT |
| GET | `/api/projects` | Required | Any member | All visible projects (owned + member) |
| POST | `/api/projects` | Required | Any | Create a project |
| GET | `/api/projects/{id}` | Required | Owner or member | Project details |
| PUT | `/api/projects/{id}` | Required | Owner only | Update project name/description |
| DELETE | `/api/projects/{id}` | Required | Owner only | Delete project + cascade |
| GET | `/api/tasks/project/{id}` | Required | Member | Tasks for a project (optional ?status=) |
| GET | `/api/tasks` | Required | Any | My assigned tasks |
| POST | `/api/tasks` | Required | Member | Create a task |
| PUT | `/api/tasks/{id}` | Required | Owner or Manager | Update task |
| DELETE | `/api/tasks/{id}` | Required | Owner or Manager | Delete task |
| GET | `/api/comments/task/{id}` | Required | Member | Comments on a task (newest first) |
| POST | `/api/comments/add` | Required | Member | Add a comment |
| DELETE | `/api/comments/{id}` | Required | Comment author | Delete own comment |
| POST | `/api/project-members/invite` | Required | Owner only | Invite member by email |
| GET | `/api/project-members/{id}` | Required | Owner or member | Project members list |
| GET | `/api/dashboard/{projectId}` | Required | Member | Project stats |
| GET | `/api/dashboard/my-dashboard` | Required | Any | Personal task stats |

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
```

---

## 7. Backend — Services & Business Logic

### `AuthService`
- `register()`: existsByEmail check (409) → BCrypt encode → save User with role MEMBER → generate JWT
- `login()`: findByEmail (401 if missing) → BCrypt.matches (401 if wrong) → generate JWT

### `ProjectService`
- `getAllProjects()`: calls `findAllProjectsVisibleToUser(userId)` — DISTINCT JPQL covers owned + member
- `updateProject()`: owner-only check → update name/description → return DTO
- `deleteProject()`: owner-only check → JPA cascade handles tasks, members, comments

### `TaskService`
- `createTask()`: loads project → optionally loads assignee by email → saves Task
- `updateTask()` / `deleteTask()`: allows project owner OR ProjectMember with role MANAGER or ADMIN
- `getMyTasks()`: `findTasksAssignedToUser(userEmail)`

### `CommentService`
- `addComment()`: maps `request.getText()` → `comment.setContent(text)` (field name mismatch by design)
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
- CORS: `http://localhost:3000` hardcoded ⚠️
- Session: `STATELESS` (no server-side sessions)
- Permit all: `/api/auth/**`, `/swagger-ui/**`, `/v3/api-docs/**`
- All other requests: `authenticated()`

### Exception Handling (`@RestControllerAdvice`)
| Exception | HTTP Status |
|---|---|
| `UserNotFoundException` | 404 |
| `EmailAlreadyExistsException` | 409 |
| `MethodArgumentNotValidException` | 400 |
| `AccessDeniedException` | 403 |
| `UsernameNotFoundException` | 401 |
| `Exception` (catch-all) | 500 |

---

## 9. Frontend — Pages

### `/` — Landing Page
Auto-redirects to `/dashboard` if token in localStorage. Otherwise shows hero with "Get Started" → `/register` and "Sign In" → `/login`.

### `/login` — Login
Form: email + password. Calls `useAuth().login()`. On success: stores JWT, redirects to `/dashboard`. On 401: `toast.error()`.

### `/register` — Register
Form: name + email + password + confirmPassword. Client validates `password === confirmPassword` before API call. On success: auto-logged in, redirects to `/dashboard`.

### `/dashboard` — Dashboard
**Parallel data fetch:**
```js
const [projectsRes, dashboardRes, myTasksRes] = await Promise.all([
  projectsAPI.getAll(),
  dashboardAPI.getUserDashboard().catch(() => null),   // graceful fallback
  tasksAPI.getMyTasks()
]);
```
Shows: 4 stat cards (My Tasks, Completed, In Progress, Completion Rate %), recent 6 projects, recent 5 tasks with priority/status badges and overdue detection.

### `/projects` — Project List
CRUD for projects: create dialog, edit dialog (pencil icon per card), delete (window.confirm). All state updates are local — no page reloads. Error handling: 403 → "Only the project owner can edit".

### `/projects/[id]` — Project Workspace
**Parallel fetch on mount:**
```js
const [projectRes, tasksRes, membersRes] = await Promise.all([
  projectsAPI.getById(id),
  tasksAPI.getByProject(id),
  projectMembersAPI.getMembers(id)
]);
```
**3 tabs:**
- **Board** — `<KanbanBoard>` with drag-and-drop
- **Members** — invite by email + role, member list with join date
- **Analytics** — `<ProjectAnalytics>` with Recharts

5 stat cards: Total / To Do / In Progress / Pending / Done.

### `/my-tasks` — My Tasks
Fetches `GET /api/tasks` (tasks assigned to me). Filter tabs: ALL / To Do / In Progress / Pending / Done. Overdue badge (red) if `dueDate < today && status !== 'DONE'`. "View in Project" button → `/projects/${task.projectId}`.

---

## 10. Frontend — Components

### `KanbanBoard` — `@dnd-kit` drag and drop
**4 columns (PENDING column was missing — Bug #3):**
```js
[
  { id: 'TODO',        title: 'To Do',      color: 'border-gray-200 bg-gray-50' },
  { id: 'IN_PROGRESS', title: 'In Progress', color: 'border-blue-200 bg-blue-50' },
  { id: 'PENDING',     title: 'Pending',     color: 'border-amber-200 bg-amber-50' },
  { id: 'DONE',        title: 'Done',        color: 'border-green-200 bg-green-50' },
]
```
`onDragEnd`: determines new column from `over.id` → calls `onTaskEdit(task, { ...task, status: newStatus })` → parent calls `tasksAPI.update()`.

### `TaskModal` — Create / Edit Dialog
Props: `isOpen`, `onClose`, `onSave`, `task` (null = create), `projectMembers`, `loading`.
Resets via `useEffect([isOpen])`. Status options include PENDING (was missing — Bug #3). Assignee dropdown built from `projectMembers` array.

### `CommentSection` — Comment List
- Fetches on `isOpen=true` via `useEffect([isOpen])`
- **Correct field access:** `comment.content`, `comment.author?.name`, `comment.author?.email`
- Delete button: visible only when `comment.author?.email === currentUser.email`
- `deletingId` state for per-comment loading spinner
- Optimistic removal on delete success

### `ProjectAnalytics` — Recharts Charts
- **Completion Donut:** PieChart of `taskStatusCounts` from DashboardResponse
- **Tasks per User Bar Chart:** `tasksPerUser` map
- **7-day Trend Line:** ⚠️ fake data — `Math.random()` generated locally, not from backend
- Fallback: if `/api/dashboard/{id}` fails, computes stats from `tasks` prop locally

### `ProtectedRoute`
Reads `{ isAuthenticated, loading }` from AuthContext. Shows spinner while `loading=true`. Redirects to `/login` if `!isAuthenticated`.

### `NotificationCenter`
Bell icon dropdown with mock local notifications. ⚠️ Not connected to any backend endpoint.

### `AuthContext` (`src/contexts/AuthContext.js`)
**State:** `{ user, isAuthenticated, loading }`

**On mount:** reads `localStorage['token']` + `localStorage['user']` → rehydrates Axios default headers.

**`login()`:** calls API → stores token + user → sets Axios header → sets state.

**`logout()`:** clears localStorage → deletes Axios header → sets `user = null` → redirects to `/login`.

---

## 11. Frontend — Auth & API Layer

### Axios Instance (`src/services/api.js`)
```js
const api = axios.create({
  baseURL: 'http://localhost:6060/api',   // ⚠️ hardcoded — must change for deployment
  headers: { 'Content-Type': 'application/json' }
});
```

### Request Interceptor
```js
api.interceptors.request.use(config => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### Response Interceptor (auto logout on 401)
```js
api.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      localStorage.removeItem('token');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

### JWT Token Lifecycle
```
Login/Register
  → Backend returns JWT
  → localStorage['token'] = JWT
  → localStorage['user'] = full response
  → Axios default header set

Every Request
  → Request interceptor injects Bearer token

Token Expiry (24h)
  → Backend returns 401
  → Response interceptor clears localStorage → hard redirect /login

Page Refresh
  → AuthContext reads localStorage → rehydrates Axios header
  → ProtectedRoute waits for loading=false before redirect decision
```

---

## 12. Frontend — All 26 API Functions

### `authAPI`
```js
login: (email, password) => api.post('/auth/login', { email, password })
register: (name, email, password) => api.post('/auth/register', { name, email, password })
```

### `projectsAPI`
```js
create: (name, description) => api.post('/projects', { name, description })
getAll: () => api.get('/projects')
getById: (id) => api.get(`/projects/${id}`)
update: (id, name, description) => api.put(`/projects/${id}`, { name, description })
delete: (id) => api.delete(`/projects/${id}`)
```

### `projectMembersAPI`
```js
invite: (projectId, userEmail, role) => api.post('/project-members/invite', { projectId, userEmail, role })
getMembers: (projectId) => api.get(`/project-members/${projectId}`)
```

### `tasksAPI`
```js
create: (projectId, title, description, dueDate, status, priority, assigneeEmail) =>
  api.post('/tasks', { projectId, title, description, dueDate, status, priority, assigneeEmail })
update: (id, data) => api.put(`/tasks/${id}`, data)
getMyTasks: () => api.get('/tasks')
getByProject: (projectId, status) => {
  const params = status ? { status } : {};
  return api.get(`/tasks/project/${projectId}`, { params });
}
delete: (id) => api.delete(`/tasks/${id}`)
```

### `commentsAPI`
```js
add: (taskId, text) => api.post('/comments/add', { taskId, text })
getByTask: (taskId) => api.get(`/comments/task/${taskId}`)
delete: (id) => api.delete(`/comments/${id}`)
```

### `dashboardAPI`
```js
getProjectSummary: (projectId) => api.get(`/dashboard/${projectId}`)
getUserDashboard: () => api.get('/dashboard/my-dashboard')
```

---

## 13. Integration — Full Request Flows

### Create Task → Appears on Kanban
```
TaskModal.onSave({ title, status:"PENDING", priority:"HIGH", assigneeEmail })
  → tasksAPI.create(projectId, ...)
  → POST /api/tasks { projectId, title, status:"PENDING", priority:"HIGH", ... }
  → TaskService.createTask() → saves Task entity
  → Response: TaskDTO { id, title, status:"PENDING", ... }
  → tasks = [...tasks, response.data]
  → KanbanBoard re-renders → task appears in PENDING column (amber)
```

### Drag Task to Different Column
```
User drags card to DONE column
  → KanbanBoard.onDragEnd({ active:{id:taskId}, over:{id:'DONE'} })
  → calls onTaskEdit(task, { ...task, status:'DONE' })
  → tasksAPI.update(task.id, { status:'DONE', title:task.title, ... })
  → PUT /api/tasks/{id}
  → TaskService.updateTask() — checks owner or MANAGER
  → Response: TaskDTO { ...task, status:"DONE" }
  → tasks[] updated → task moves to DONE column
```

### Comment Field Mapping (critical — was broken since day 1)
```
Backend response:
  { "content": "Nice work", "author": { "name": "Harsh", "email": "h@b.com" } }

Frontend access (after fix):
  comment.content          (was: comment.text → undefined)
  comment.author?.name     (was: comment.authorName → undefined)
  comment.author?.email    (was: comment.authorEmail → undefined → delete button never shown)
```

### Delete Comment Flow
```
User clicks delete on own comment
  → deletingId = comment.id (spinner on that comment)
  → commentsAPI.delete(comment.id)
  → DELETE /api/comments/{id}
  → Backend checks comment.author.email === currentUserEmail
  → 204 No Content
  → comments = comments.filter(c => c.id !== comment.id)
  → deletingId = null
```

### Dashboard (Parallel Fetch — was N+1 before fix)
```
Before fix (N+1): getAll() + for each project: getByProject(id)  → 1 + N calls
After fix:        Promise.all([getAll(), getUserDashboard(), getMyTasks()]) → 3 calls
```

---

## 14. Test Suite

### Frontend — 57 tests, 5 suites

| Suite | Tests | Key Coverage |
|---|---|---|
| `api.test.js` | 20 | All 26 API functions, request/response interceptors |
| `CommentSection.test.jsx` | 11 | `comment.content` field, author nesting, delete auth, optimistic UI |
| `KanbanBoard.test.jsx` | 7 | 4 columns including PENDING, task placement |
| `TaskModal.test.jsx` | 12 | PENDING in status dropdown, create/edit modes, validation |
| `ProjectsPage.test.jsx` | 7 | Edit dialog, `projectsAPI.update()` call, local state update |

```bash
cd frontend && npm test
npm run test:coverage
```

### Backend — 12 test files

**Controller tests (integration):** `@SpringBootTest(webEnvironment=RANDOM_PORT)` + `TestRestTemplate`. Tests unauthenticated → 401 for every protected endpoint. ⚠️ Requires a running MySQL DB.

**Service tests (unit):** `@ExtendWith(MockitoExtension.class)` with mocked repositories.

| File | Scenarios |
|---|---|
| `AuthServiceTest` | Register success, 409 conflict, login success, bad password 401 |
| `ProjectServiceTest` | Create, get all, delete by owner, delete by non-owner 403 |
| `TaskServiceTest` | Create with assignee, get by project, update by MANAGER, update by non-manager 403 |
| `CommentServiceTest` | Add comment, get by task, delete by author, delete by non-author 403 |
| `ProjectMemberServiceTest` | Invite success, non-owner 403, duplicate 409, user not found 404 |
| `DashboardServiceTest` | Project dashboard stats, personal dashboard stats |

```bash
cd backend && ./mvnw test
```

---

## 15. Docker & Deployment

### `docker-compose.yml` Service Graph
```yaml
db:       MySQL 8 — port 3306 — Volume: mysql_data — Healthcheck: mysqladmin ping/10s
backend:  Spring Boot — port 6060 — depends_on: db (condition: service_healthy)
frontend: Next.js — port 3000 — depends_on: backend
```

**Startup order enforced:** MySQL healthy → backend starts → frontend starts

**Internal DNS:** `db` resolves to MySQL container. `SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/...`

**Access points:**
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:6060`
- Swagger UI: `http://localhost:6060/swagger-ui.html`
- MySQL: `localhost:3306`

### Backend Dockerfile
```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
RUN apk add --no-cache maven && mvn package -DskipTests -q

FROM eclipse-temurin:17-jre-alpine    # JRE (not JDK) for smaller image
COPY --from=builder /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Frontend Dockerfile
```dockerfile
FROM node:20-alpine AS builder
RUN npm ci --legacy-peer-deps      # handles Radix UI peer dep conflicts
RUN npm run build                  # next.config.mjs: output: 'standalone'

FROM node:20-alpine
COPY --from=builder /app/.next/standalone ./
EXPOSE 3000
CMD ["node", "server.js"]
```

### Environment Variables
| Variable | Required | Default | Notes |
|---|---|---|---|
| `DB_USERNAME` | Yes | `taskforge` | MySQL user |
| `DB_PASSWORD` | Yes | `taskforge123` | ⚠️ change in prod |
| `JWT_SECRET` | Yes | insecure default | ❌ must set, min 32 chars |
| `JWT_EXPIRATION` | No | `86400000` (24h) | ms |
| `MAIL_USERNAME` | No | empty | needed for reminder emails |
| `MAIL_PASSWORD` | No | empty | Gmail app password |
| `NEXT_PUBLIC_API_URL` | — | ❌ not read by frontend | set in compose but frontend ignores it |

---

## 16. Key Engineering Decisions

**Monorepo**  
Frontend and backend in one repo — single `git clone`, shared CI/CD config, environment variables in one `.env`.

**Stateless JWT auth**  
No server-side sessions. Tokens in localStorage with 24h expiry. Auto-redirect on 401 via Axios response interceptor. Rehydration on page refresh via AuthContext mount effect.

**Parallel data fetching**  
Dashboard uses `Promise.all()` for 3 simultaneous calls instead of sequential. Project detail page uses `Promise.all()` for project + tasks + members in parallel.

**Optimistic UI**  
Comments and project edits update local state immediately before server confirmation. On error, toast message shown but state is not automatically reverted (simple strategy for a demo app).

**Role-based authorization at service layer**  
Authorization checks live in service methods, not just controllers — ensures business rules are enforced even if a new controller is added.

**`@JsonIgnore` for circular reference prevention**  
All bidirectional JPA relationships have `@JsonIgnore` on one side so Jackson doesn't enter infinite loops serializing entities. This is why response DTOs are used for complex shapes.

**`output: 'standalone'` in Next.js**  
Produces a minimal `node server.js` output that works in Docker without `node_modules` present in the image.

---

## 17. Known Issues

### Backend
| Priority | Issue |
|---|---|
| 🔴 | `service/Impl/` — 7 empty stub classes (`AuthServiceImpl` etc.) — dead code, should be deleted |
| 🔴 | `JavaPrac.java` in root package — scratch file, should be deleted |
| 🟠 | `ddl-auto=update` — Hibernate auto-migrates schema on startup — dangerous in production |
| 🟠 | JWT secret has insecure fallback: `${JWT_SECRET:default-secret-key}` |
| 🟠 | CORS hardcoded to `http://localhost:3000` — breaks any deployment |
| 🟠 | No rate limiting on `/api/auth/**` — open to brute-force |
| 🟡 | `CommentController` returns raw entity (not DTO) — exposes internal shape |
| 🟡 | No `@Valid` on most controllers — only `AuthController` validates input |

### Frontend
| Priority | Issue |
|---|---|
| 🔴 | `baseURL: 'http://localhost:6060/api'` hardcoded — won't work deployed |
| 🟠 | JWT in localStorage — XSS risk, should be httpOnly cookie |
| 🟠 | Analytics 7-day trend is fake random data — not from backend |
| 🟡 | `window.confirm()` for delete — should be styled dialog |
| 🟡 | Notifications are mock/local — not connected to backend |
| 🟢 | No pagination — all data loaded at once |
| 🟢 | No real-time updates — board doesn't sync between users |
| 🟢 | No TypeScript or PropTypes — all components untyped |

### Integration
| Issue |
|---|
| `NEXT_PUBLIC_API_URL` set in `docker-compose.yml` but `api.js` ignores it |
| Integration tests only check unauthenticated → 401; no happy-path end-to-end tests |
| Task filter UI (status filter tabs) exists but doesn't pass `?status=` param to backend |

---

## 18. How to Run Locally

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
./mvnw spring-boot:run
# API at http://localhost:6060
# Swagger at http://localhost:6060/swagger-ui.html
```

**3. Frontend**
```bash
cd frontend
npm install
npm run dev
# App at http://localhost:3000
```

---

## 19. AI Resume Reference Block

> Copy and paste the entire block below when asking any AI to write or update the TaskForge entry in your resume, LinkedIn, or portfolio.

---

**Project:** TaskForge  
**GitHub:** https://github.com/harshcode1/TaskForge  
**Type:** Full-stack web application — monorepo

**One-line description:**  
A full-stack project management platform (Jira/Trello-inspired) with Spring Boot REST API, Next.js frontend, JWT auth, drag-and-drop Kanban board, role-based access control, and Docker Compose deployment.

**Tech stack:**
- **Backend:** Java 17, Spring Boot 3.5.3, Spring Security 6, Spring Data JPA, Hibernate, MySQL 8, JJWT (HS256), BCrypt, Spring Mail, Springdoc OpenAPI (Swagger), JUnit 5, Mockito, Maven, Docker
- **Frontend:** Next.js 14 (App Router), React 18, TailwindCSS 3.4, Axios, shadcn/ui, Radix UI, @dnd-kit, Recharts, next-themes, Jest 29, React Testing Library

**Core features:**
- Project management: create projects, invite members with role-based access (Admin / Manager / Member)
- Task management: create tasks with title, description, priority (Low/Medium/High), status (4 states), due date, and assignee
- Drag-and-drop Kanban board with 4 columns (To Do / In Progress / Pending / Done)
- Task comments with add and author-only delete
- Personal "My Tasks" page with overdue detection and status filter tabs
- Dashboard with personal stats, recent projects, completion rate
- Project analytics: task status breakdown, tasks-per-member bar chart (Recharts)
- Scheduled email reminders: daily 8 AM emails for tasks due in the next 24h (Spring Mail → Gmail SMTP)
- Dark/Light mode with system preference detection (next-themes)

**Technical highlights:**
- Stateless JWT auth: token generation (HS256), `OncePerRequestFilter` validation, auto-redirect on 401 via Axios response interceptor, localStorage rehydration on page refresh
- Role-based authorization enforced at service layer (not just controller): owner-only for project edits, author-only for comment deletes, manager+ for task updates
- `Promise.all()` for parallel API calls on dashboard and project detail — eliminated N+1 sequential fetches
- Optimistic UI for comments and project edits — state updates before server confirmation
- JPQL custom query for visibility: `SELECT DISTINCT p FROM Project p LEFT JOIN p.members m WHERE p.owner.id = :userId OR m.user.id = :userId`
- Cascade delete via JPA `orphanRemoval = true` — deleting a project removes all tasks, members, and comments atomically
- Multi-stage Docker builds: JDK → JRE (backend), node builder → standalone runner (frontend); Docker Compose with MySQL healthcheck and `depends_on: condition: service_healthy`
- 57 frontend tests (Jest + RTL) + 12 backend test files (JUnit 5 + Mockito) — covers interceptors, field mapping, authorization, PENDING status, drag-drop columns

**Numbers to use in resume bullets:**
- 18 REST API endpoints across 6 controllers
- 26 frontend API functions
- 57 frontend tests across 5 suites
- 12 backend test files (unit + integration)
- 4 task statuses, 3 project roles
- 1-command Docker Compose setup (3 containers: MySQL + Spring Boot + Next.js)

---

*Last updated: June 2026*
