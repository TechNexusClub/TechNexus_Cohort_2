<div align="center">

# 🚀 TaskFlow - Backend Engineering Workshop

### Teaching FastAPI Through a Task Manager App (CRUD + Authentication)

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge)
![JWT](https://img.shields.io/badge/Auth-JWT-black?style=for-the-badge&logo=jsonwebtokens)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Axios-61DAFB?style=for-the-badge&logo=react&logoColor=black)

**Prepared for:** TechNexus - Full-Stack Track (Backend Module)
**Prepared by:** Bonson Alo, Backend Lead
**Duration:** 7 Days

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Learning Objectives](#-learning-objectives)
- [Tech Stack](#-tech-stack)
- [Environment Setup](#-environment-setup)
- [Project Structure](#-project-structure)
- [Program Schedule](#-program-schedule)
- [Day 1 — Foundations + Environment Setup](#day-1--foundations--environment-setup)
- [Day 2 — Database Setup](#day-2--database-setup)
- [Day 3 — Authentication & Protecting Routes (Part 1)](#day-3--authentication--protecting-routes-part-1)
- [Day 4 — Authentication & Protecting Routes (Part 2)](#day-4--authentication--protecting-routes-part-2)
- [Day 5 — CRUD: Create & Read](#day-5--crud-create--read)
- [Day 6 — CRUD: Update & Delete](#day-6--crud-update--delete)
- [Day 7 — Frontend Integration + Wrap-Up](#day-7--frontend-integration--wrap-up)
- [Assessment & Completion Criteria](#-assessment--completion-criteria)
- [Stretch Goals](#-stretch-goals)

---

## 📖 Overview

> **TaskFlow** is a simple Task Manager API used to teach backend engineering from scratch — no prior coding experience required. It's a one-to-many app (`User → Task`) with authentication and full CRUD, deliberately kept small: no payments, no file uploads, no third-party integrations.

**Why this project:**
- Small enough to complete in 7 days
- Touches every core backend concept: auth, database design, CRUD
- Maps naturally to apps students already use daily
- A task list is personal by nature → makes authentication/ownership checks intuitive, not abstract

Before any code, Day 1 opens with the foundational concepts every student needs first:

- **What is software?** A set of instructions a computer follows to perform a task.
- **Client-server model** — the browser/app (client) sends requests; a server processes them and sends back responses.
- **Frontend vs backend** — frontend is what users see/interact with; backend is the logic, data storage, and rules powering it.
- **What is an API?** A contract defining how frontend and backend talk to each other.
- **What is a database?** Where persistent data lives, separate from the backend code itself.

> 💡 **Analogy:** A restaurant. Customer = client, waiter = API, kitchen = backend, fridge = database.

---

## 🎯 Learning Objectives

By the end of the module, students should be able to:

- [ ] Explain what a REST API is and how endpoints map to actions
- [ ] Build a FastAPI project from scratch
- [ ] Write basic SQL and design a simple relational schema
- [ ] Implement registration and login with hashed passwords, access tokens, and refresh tokens
- [ ] Build protected CRUD endpoints tied to the logged-in user
- [ ] Connect the API to a React frontend using Axios, understanding the flow via browser DevTools

---

## 🛠 Tech Stack

| Layer | Tool | Why |
|---|---|---|
| Framework | **FastAPI** | Fast to learn, auto-generates interactive docs, async support |
| Database | **SQLite** | Zero setup required — ideal for teaching |
| ORM | **SQLAlchemy** | Industry-standard; introduced after students learn raw SQL |
| Auth | **OAuth2 + JWT** (`python-jose`, `passlib`) | Industry-standard auth pattern |
| Validation | **Pydantic** | Built into FastAPI |
| Testing | **Swagger UI** (`/docs`) + Postman | Visual, beginner-friendly |
| Server | **Uvicorn** | FastAPI's standard ASGI server |
| Frontend | **React + Axios** | Handled by frontend track; integrated on Day 7 |

---

## ⚙️ Environment Setup

```bash
# 1. Install Python 3.11+

# 2. Create virtual environment
python -m venv venv

# 3. Activate it
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows

# 4. Install dependencies
pip install fastapi uvicorn sqlalchemy pydantic[email] passlib[bcrypt] python-jose python-multipart

# 5. Run the app
uvicorn main:app --reload
```

> 💡 **Teaching tip:** Have students hit `http://localhost:8000/docs` immediately after Hello World — seeing the auto-generated docs early builds momentum.

---

## 📁 Project Structure

```
taskflow/
├── main.py
├── database.py
├── models.py
├── schemas.py
├── auth.py
├── crud.py
└── routers/
    ├── users.py
    └── tasks.py
```

| File | Responsibility |
|---|---|
| `models.py` | Database shape (SQLAlchemy models) |
| `schemas.py` | What the API accepts/returns (Pydantic) |
| `crud.py` | Database operations |
| `routers/` | Endpoints |

This is a simplified version of the layered architecture (controller / service / repository) used in production systems.

---

## 🗓 Program Schedule

| Day | Focus |
|---|---|
| 1 | Foundations + Environment Setup |
| 2 | Database Setup (SQL → SQLAlchemy) |
| 3 | Authentication & Protecting Routes — **Part 1** |
| 4 | Authentication & Protecting Routes — **Part 2** |
| 5 | CRUD — Create & Read |
| 6 | CRUD — Update & Delete |
| 7 | Frontend Integration + Wrap-Up |

---

## Day 1 — Foundations + Environment Setup

- [ ] Client-server model, frontend vs backend, what an API is
- [ ] Restaurant analogy + whiteboard diagram of the request/response cycle
- [ ] Python + virtual environment + dependency installation
- [ ] Build a Hello World FastAPI endpoint (`GET /`)
- [ ] Explore Swagger UI (`/docs`)

**✅ Deliverable:** Working FastAPI project running locally, Hello World endpoint live in Swagger.

---

## Day 2 — Database Setup

- [ ] What a database is: tables, rows, columns, primary/foreign keys
- [ ] Raw SQL basics: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- [ ] Why we move from raw SQL to an ORM (repetition, injection risk, maintainability)
- [ ] Introduce project folder structure
- [ ] Build `database.py` (SQLAlchemy engine/session)
- [ ] Build `models.py` (`User` and `Task` models + relationship)

**✅ Deliverable:** Comfort writing basic SQL by hand, plus SQLAlchemy models defined and the `.db` file created with the correct schema.

---

## Day 3 — Authentication & Protecting Routes (Part 1)

- [ ] Why passwords are hashed, not stored plain
- [ ] Build `POST /register`
- [ ] What a JWT is and how it's structured (header.payload.signature)
- [ ] Access token vs refresh token, and why both exist
- [ ] Build `POST /login` (issues both tokens)
- [ ] Build `POST /refresh`

**✅ Deliverable:** Register, login, and refresh endpoints fully working, with both tokens issued and understood.

---

## Day 4 — Authentication & Protecting Routes (Part 2)

- [ ] What `Depends()` does (dependency injection)
- [ ] Authentication vs authorization
- [ ] Build `get_current_user` dependency
- [ ] How FastAPI's OAuth2 flow works under the hood (`OAuth2PasswordBearer`)
- [ ] Apply protection to a test route
- [ ] Edge cases: expired / tampered / invalid tokens

**✅ Deliverable:** Solid understanding of dependency injection and auth guarding, with a protected route fully working.

---

## Day 5 — CRUD: Create & Read

- [ ] What CRUD means, mapped to HTTP methods
- [ ] Build `TaskCreate` / `TaskOut` schemas
- [ ] Build `create_task()` and `get_tasks_for_user()`
- [ ] Build `POST /tasks` and `GET /tasks` (protected, scoped to owner)
- [ ] Test that users can't see each other's tasks

**✅ Deliverable:** Create and list task endpoints working, correctly scoped per user.

---

## Day 6 — CRUD: Update & Delete

- [ ] Build `PUT /tasks/{id}` with ownership check
- [ ] Build `DELETE /tasks/{id}` with ownership check
- [ ] Ownership checks as real-world authorization
- [ ] Full end-to-end manual test: register → login → create → list → update → delete
- [ ] Review common student mistakes (missing `Depends`, wrong status codes, not filtering by owner)

**✅ Deliverable:** Fully functional CRUD API, tested end-to-end.

---

## Day 7 — Frontend Integration + Wrap-Up

- [ ] CORS: what it is and why it blocks requests (`CORSMiddleware`)
- [ ] Axios setup in React (base instance pointing to FastAPI)
- [ ] Login flow demo (DevTools Network tab)
- [ ] Attaching access token to requests (Axios request interceptor)
- [ ] Refresh token flow demo (401 → refresh → retry, via response interceptor)
- [ ] Backend/frontend contract alignment exercise
- [ ] README documentation + stretch goal suggestions

**✅ Deliverable:** A working React frontend calling the FastAPI backend, with the full login → protected request → token refresh flow demonstrated live, and each student's README complete.

> 💡 **Teaching tip:** The DevTools Network tab is the single best teaching tool for Day 7 — students see the token move from response → storage → next request header, making the abstract concept concrete.

---

## ✅ Assessment & Completion Criteria

A student has completed the module if they can:

- [ ] Register and log in a user via the API
- [ ] Create, view, update, and delete their own tasks
- [ ] Explain what a JWT is, and the difference between an access token and a refresh token
- [ ] Explain why passwords are hashed rather than stored directly
- [ ] Explain the full request/response cycle end-to-end, including how the frontend authenticates against the backend

---

## 🌱 Stretch Goals

For students who finish early or want to go further after the module ends:

- [ ] Add task categories or tags
- [ ] Add pagination to the task list endpoint
- [ ] Migrate from SQLite to PostgreSQL
- [ ] Deploy the API to Render or Railway for a live demo link
- [ ] Add role-based access control (admin vs. regular user)
- [ ] Try a variation project — a Personal Bookmark Manager — using the same architecture, for a repeat cohort

> **Note:** This program is modular — Days 3+4 (auth) or Days 5+6 (CRUD) can each be compressed into a single longer session if the schedule shrinks to 5 days.

---

<div align="center">

Built for **[Club Name]** · Backend Engineering Module · FastAPI Track

</div>
