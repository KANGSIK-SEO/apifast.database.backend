# Together To-Do Board

**Field:** AI/SW Fundamentals · Database and Backend · Elective · 60 hours
A server-rendered web service where FastAPI dependency injection separates login authentication from protected routes, implementing member–project–task relationships and completion-status transitions.

## Implemented Features

- Email/password login and logout, with a shared navigation bar that reflects login state
- Login-required project/task screens with per-owner data access control
- Project creation/listing/detail, task registration/lookup within a project
- In-progress ↔ completed status transitions with on-screen result display
- 404 notice for projects/tasks that don't exist or aren't owned by the current user
- Jinja2 SSR, SQLAlchemy ORM, SQLite storage

## Data Relationships and Structure

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    PROJECT ||--o{ TASK : contains
    USER {
        int id
        string email
        string name
        string password_hash
    }
    PROJECT {
        int id
        int owner_id
        string name
        string description
    }
    TASK {
        int id
        int project_id
        string title
        string status
    }
```

`User.projects` and `Project.owner`, and `Project.tasks` and `Task.project`, are bidirectionally mapped via `back_populates`. ORM `all, delete-orphan` and DB foreign-key cascades are configured so that deleting a user cascades to delete their projects and tasks, and deleting a project deletes only its own tasks. Task status is restricted to `in_progress` or `completed`, and status transitions are performed at the service layer.

```text
auth/          Session-based auth dependencies, password hashing
models/        User, Project, Task ORM models and relationships
repositories/  SQLAlchemy data access
services/      Authentication, ownership checks, project/task business logic
routers/       Handling of login and protected project requests
templates/     Home, login, project list/detail/registration, 404 SSR screens
tests/         Verification of relational data and service behavior
```

## Authentication and Access Policy

The Starlette session middleware stores only the user ID in a signed cookie, and for every protected request `Depends(get_current_user)` re-queries the member from the DB. Passwords are hashed and stored using PBKDF2-HMAC-SHA256 from the Python standard library. The server-session approach was chosen because it clearly separates authentication from domain authorization using FastAPI's `Request` and dependency flow, without needing to add a separate JWT dependency.

| Path | Access | Behavior |
|---|---|---|
| `GET /` | Public | Service introduction, with a start link depending on login state |
| `GET /login`, `POST /login` | Public | Login form and authentication |
| `POST /logout` | Public | End the current session |
| `GET /projects/` | Login required | List of my projects |
| `GET /projects/new`, `POST /projects/` | Login required | Create a project |
| `GET /projects/{project_id}` | Login required · owner check | View a project and its associated tasks |
| `POST /projects/{project_id}/tasks` | Login required · owner check | Create a task |
| `POST /projects/{project_id}/tasks/{task_id}/toggle` | Login required · owner check | Toggle a task between completed/in-progress |

If a user who isn't logged in accesses a protected route, they are redirected to the login screen with a 303. Projects or tasks owned by another member are returned as a 404, so as not to reveal their existence.

## Demo Accounts

The following accounts are created in the database when the app starts. Passwords are not stored in plain text.

| Email | Password |
|---|---|
| `alice@example.com` | `alice1234` |
| `bob@example.com` | `bob1234` |

Each account has separate example projects created for it. Try adding your own projects and registering tasks within them to toggle their status.

## Development Environment and How to Run

- Python 3.10 or later
- FastAPI `>=0.115,<1.0`
- SQLAlchemy `>=2.0,<3.0`
- Uvicorn `>=0.30,<1.0`
- Jinja2 `>=3.1,<4.0`
- python-multipart `>=0.0.9,<1.0`
- itsdangerous `>=2.2,<3.0` (Starlette signed session cookies)

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. The SQLite file `taskboard.db`, its tables, and the demo accounts are automatically prepared on first run. You can change the SQLAlchemy connection URL with the `DATABASE_URL` environment variable.

In production, be sure to set an unpredictable `SESSION_SECRET` as an environment variable, and set `COOKIE_HTTPS_ONLY=true` to match HTTPS. The default session key is for local learning only.

## Tests

```bash
python -m unittest discover -s tests -v
```
