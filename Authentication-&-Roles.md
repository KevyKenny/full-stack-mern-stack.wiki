**Topic:** Server-side authentication with JWT  
**Applies to:** Task Manager API (`server/`)  
**Prerequisite:** MongoDB connected, Express server running

This lesson covers how the Task Manager API identifies users, protects routes, and applies **role-based access control (RBAC)**.

> **Scope:** Backend only. Frontend login will be added in a later lesson.

---

## Learning objectives

By the end of this section, you should be able to:

- Explain the difference between **authentication** and **authorization**
- Describe the User model and the two roles (`admin`, `employee`)
- Send a JWT token in the `Authorization` header
- Test auth routes with Thunder Client or Postman
- Explain why some routes return `401` or `403`

---

## Authentication vs authorization

| Term | Meaning | Example |
|------|---------|---------|
| **Authentication** | Proving who you are | Login with email and password |
| **Authorization** | What you are allowed to do | Admin can list all users; employee cannot |

**Flow:**

```
Register / Login → receive JWT token → send token on protected requests → server verifies role
```

---

## User model

Each user is stored in MongoDB with these main fields:

| Field | Purpose |
|-------|---------|
| `firstName`, `lastName` | Display name |
| `email` | Unique login identifier |
| `password` | Hashed with bcrypt — never stored as plain text |
| `role` | `admin` or `employee` |
| `department`, `jobTitle` | Optional profile fields |
| `isActive` | `false` blocks login |

**Profile avatar:** The app does not store profile images. The UI displays the user's **initials** from their name (e.g. Jane Doe → **JD**).

---

## Roles and permissions

### Admin

- Manage users (create, update, deactivate, change roles)
- View and manage **all** tasks
- Assign tasks to other users

### Employee

- Update **own** profile and password
- Create tasks
- View, update, and delete **own** tasks only

### Registration rule

- `POST /api/auth/register` always creates an **employee**
- Only an **admin** can create another admin or change someone's role

---

## JWT tokens

After a successful login, the API returns a **JSON Web Token (JWT)**.

Protected routes require this header:

```
Authorization: Bearer <your_token_here>
```

The server verifies the token signature and loads the user before running the route.

**Rule to remember:**

> No token → `401 Unauthorized`  
> Valid token, wrong role → `403 Forbidden`

---

## Project structure (server)

| Folder / file | Responsibility |
|---------------|----------------|
| `models/User.js` | User schema and password hashing |
| `models/task.js` | Task schema (linked to users) |
| `controllers/` | Route logic (auth, users, tasks) |
| `routes/` | API endpoints |
| `middleware/authMiddleware.js` | Token check and role/permission guards |
| `config/roles.js` | Role → permission mapping |

---

## API overview

### Auth — `/api/auth`

| Method | Path | Access |
|--------|------|--------|
| `POST` | `/register` | Public |
| `POST` | `/login` | Public |
| `GET` | `/me` | Protected |
| `PUT` | `/profile` | Protected |
| `PUT` | `/password` | Protected |

### Users — `/api/users`

| Access | Description |
|--------|-------------|
| Admin only | List, create, update, deactivate users; change roles |

### Tasks — `/api/tasks`

| Access | Description |
|--------|-------------|
| Protected | All task routes require a valid token |
| Employee | Own tasks only |
| Admin | All tasks |

For full request/response examples, see the repo file `server/AUTH.md`.

---

## Lab: test with Thunder Client

1. Start the server: `npm run dev` (inside `server/`)
2. `POST /api/auth/register` or `POST /api/auth/login`
3. Copy the `token` from the response
4. Add header: `Authorization: Bearer <token>`
5. `GET /api/auth/me` — confirm user and role
6. `POST /api/tasks` — create a task while logged in
7. As an **employee**, call `GET /api/users` — expect **403**

---

## Environment setup

Add these to `server/.env`:

```env
JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=7d
```

To create the first admin account for the lab:

```bash
cd server
npm run seed:admin
```

Then start the server:

```bash
npm run dev
```

---

## Common mistakes

| Mistake | Result |
|---------|--------|
| Forgetting the `Bearer` prefix | `401` — token not read |
| Trying to set `role: admin` on public register | Ignored — always employee |
| Calling protected routes without a token | `401` |
| Employee accessing `/api/users` | `403` |
| Committing `.env` or `JWT_SECRET` to Git | Security risk |

---

## Checklist

- [ ] Can explain authentication vs authorization
- [ ] Can log in and copy a JWT token
- [ ] Can call `GET /api/auth/me` with the token
- [ ] Can create a task while authenticated
- [ ] Can explain why admin and employee see different data

---

**Related:** [[Home]] · Task Manager repo → `server/AUTH.md`

**Next (coming soon):** Connect React login to the API
