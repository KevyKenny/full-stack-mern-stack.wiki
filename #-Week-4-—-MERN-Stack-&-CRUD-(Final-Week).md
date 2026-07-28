
**Duration:** 1 week (5 teaching days) | **Study time:** 20–28 hours | **Prerequisite:** [[Week-03-CSS3]]

> **Goal this week:** Introduce the **MERN** frameworks and ship one **functional full-stack app** with **Create, Read, Update, Delete (CRUD)** — a Task Manager the student built end-to-end.

---

## What Is MERN?

| Letter | Technology | Role |
|--------|------------|------|
| **M** | **MongoDB** | Database — stores tasks permanently |
| **E** | **Express.js** | Backend framework — routes and API |
| **R** | **React** | Frontend framework — UI the user sees |
| **N** | **Node.js** | Runtime — runs JavaScript on the server |

---

## Learning Objectives

By the end of this week, the student will be able to:

- Explain what each part of MERN does in plain language
- Use enough JavaScript (variables, functions, arrays, objects, `fetch`, `async/await`) to power React and Express
- Build a React UI with components, props, and state
- Create a REST API with Express (CRUD endpoints)
- Connect MongoDB with Mongoose and persist data
- Wire frontend ↔ backend into one working Task Manager
- Describe the request flow for Create / Read / Update / Delete

---

## Concepts by Day

| Day | Focus | Outcome |
|-----|--------|---------|
| **1** | JavaScript essentials + MERN map | Student can use JS basics and draw the MERN diagram |
| **2** | React frontend | Task list UI works with local state (no API yet) |
| **3** | Node + Express API | CRUD API works in Postman / Thunder Client |
| **4** | MongoDB + connect React | Tasks save in the database; UI talks to API |
| **5** | Polish, README, demo | Capstone Task Manager complete |

---

## Project: Task Manager (Capstone)

**Name:** `task-manager`

### Features (must ship)

| Operation | What the user can do |
|-----------|----------------------|
| **Create** | Add a new task (title required) |
| **Read** | See all tasks in a list |
| **Update** | Mark complete / edit title |
| **Delete** | Remove a task |

### Suggested folder structure

```
task-manager/
  client/          ← React (Vite)
    src/
      App.jsx
      components/
        TaskForm.jsx
        TaskList.jsx
        TaskItem.jsx
  server/          ← Node + Express
    index.js
    models/
      Task.js
    routes/
      tasks.js
  README.md
```

### Tech choices (lock these — don’t switch mid-week)

| Layer | Tool |
|-------|------|
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Database | MongoDB Atlas + Mongoose |
| API testing | Thunder Client (VS Code) or Postman |
| HTTP from React | `fetch` |

---

# Day 1 — JavaScript Essentials + Meet MERN

**Theme:** “Enough JavaScript to unlock the frameworks.”

> Students finished HTML/CSS. Day 1 is a **fast, practical JS bridge** — not a full JS course. Only what MERN needs this week.

## Teach

| Topic | Keep it simple |
|-------|----------------|
| Variables | `const` / `let` |
| Types | string, number, boolean, array, object |
| Functions | declaration + arrow functions |
| Arrays | `.map`, `.filter`, `.push` |
| Objects | properties, destructuring basics |
| Async | `async/await` + `fetch` intro |
| MERN map | Draw client → server → database |

## Do Together

1. Create `day1-practice.js` and run with `node day1-practice.js`
2. Build a tiny in-memory task array:

```js
const tasks = [
  { id: 1, title: "Learn HTML", done: true },
  { id: 2, title: "Learn CSS", done: true },
  { id: 3, title: "Learn MERN", done: false },
];

function addTask(title) {
  const task = { id: Date.now(), title, done: false };
  tasks.push(task);
  return task;
}

function toggleTask(id) {
  const task = tasks.find((t) => t.id === id);
  if (task) task.done = !task.done;
}

console.log(tasks);
addTask("Build Task Manager");
console.log(tasks);
```

## Student Work (Day 1)

| Task | Details |
|------|---------|
| 1 | Write functions: `addTask`, `listTasks`, `deleteTask` on an array |
| 2 | Use `.map` to print all titles |
| 3 | Practice a `fetch` call to any public API (e.g. `https://jsonplaceholder.typicode.com/todos/1`) with `async/await` |
| 4 | Draw and label: React ↔ Express ↔ MongoDB |
| 5 | Commit: `Add Day 1 JS practice for MERN` |

## Day 1 Deliverable

- [ ] Can explain MERN in one sentence each letter
- [ ] Can run a Node script that adds/lists/deletes from an array
- [ ] Has seen one successful `fetch` + `console.log`


## Day 1 Common Mistakes

- Trying to learn all of JavaScript before touching React — **don’t**; stay practical  
- Skipping the diagram — students who can’t draw the flow get lost on Day 4  
<img width="645" height="404" alt="image" src="https://github.com/user-attachments/assets/184d6f86-de5f-4927-829e-19208ae0cc22" />


---

# Day 2 — React (Frontend UI)

**Theme:** “The screen the user clicks.”

## Teach

| Topic | What to cover |
|-------|----------------|
| Why React | Components reuse UI; state updates the screen |
| Vite + React | `npm create vite@latest client -- --template react` |
| JSX | HTML-like syntax inside JavaScript |
| Components | Function components; one job per component |
| Props | Parent → child data |
| State | `useState` — tasks live in state |
| Forms | Controlled input; submit adds a task |
| Lists | `.map` to render `<TaskItem />` + `key` |

## Do Together

1. Scaffold React app in `client/`
2. Build Task Manager UI with **local state only** (no backend yet):

```jsx
import { useState } from "react";

function App() {
  const [tasks, setTasks] = useState([]);
  const [title, setTitle] = useState("");

  function handleAdd(e) {
    e.preventDefault();
    if (!title.trim()) return;
    setTasks([...tasks, { id: Date.now(), title, done: false }]);
    setTitle("");
  }

  return (
    <main>
      <h1>Task Manager</h1>
      <form onSubmit={handleAdd}>
        <input value={title} onChange={(e) => setTitle(e.target.value)} />
        <button type="submit">Add</button>
      </form>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

3. Split into `TaskForm`, `TaskList`, `TaskItem` when the student is comfortable.

## Student Work (Day 2)

| Task | Details |
|------|---------|
| 1 | Create Vite React app; run `npm run dev` |
| 2 | Add task form + list (Create + Read in the UI) |
| 3 | Toggle complete (Update in UI) |
| 4 | Delete button (Delete in UI) |
| 5 | Basic CSS so it looks like Week 3 (clean, readable) |
| 6 | Commit: `Add React Task Manager UI with local state` |

## Day 2 Deliverable

- [ ] App runs in browser
- [ ] Can add, show, toggle, and delete tasks **in memory**
- [ ] Refreshing the page clears tasks (expected — no database yet)

## Day 2 Homework

- Read [React Quick Start](https://react.dev/learn) — “Your First Component” + “Adding Interactivity”
- Write in README: “Today tasks live in React state. Tomorrow they will live on a server.”

## Day 2 Common Mistakes

- Mutating state (`tasks.push(...)`) instead of creating a new array  
- Missing `key` on list items  
- Forgetting `e.preventDefault()` on form submit  
- Installing Create React App instead of Vite — stick to Vite  

---

# Day 3 — Node.js + Express (REST API)

**Theme:** “The kitchen that prepares the data.”

## Teach

| Topic | What to cover |
|-------|----------------|
| Node + npm | Backend runs with Node; packages via npm |
| Express | Tiny server; listen on a port |
| REST | URL + HTTP method = action |
| CRUD mapping | POST create, GET read, PUT/PATCH update, DELETE delete |
| `req` / `res` | Request in, response out |
| JSON | `express.json()` middleware |
| CORS | Allow React (different port) to call the API |
| Testing | Thunder Client / Postman — no React needed yet |

### API design (lock this)

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks/:id` | Get one task |
| `POST` | `/api/tasks` | Create task `{ title }` |
| `PUT` | `/api/tasks/:id` | Update task |
| `DELETE` | `/api/tasks/:id` | Delete task |

## Do Together

1. `mkdir server && cd server && npm init -y`
2. `npm install express cors`
3. In-memory CRUD first (array) — prove routes work before MongoDB:

```js
import express from "express";
import cors from "cors";

const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get("/api/tasks", (req, res) => {
  res.json(tasks);
});

app.post("/api/tasks", (req, res) => {
  const task = { id: Date.now().toString(), title: req.body.title, done: false };
  tasks.push(task);
  res.status(201).json(task);
});

// add PUT + DELETE together with the student

app.listen(5000, () => console.log("API on http://localhost:5000"));
```

4. Test every route in Thunder Client before touching React.

## Student Work (Day 3)

| Task | Details |
|------|---------|
| 1 | Create Express server on port 5000 |
| 2 | Implement all 5 CRUD routes (in-memory) |
| 3 | Test Create, Read, Update, Delete in Thunder Client |
| 4 | Return proper status codes (`200`, `201`, `404`) |
| 5 | Commit: `Add Express CRUD API (in-memory)` |

## Day 3 Deliverable

- [ ] `GET /api/tasks` returns JSON array
- [ ] Can create, update, and delete via Thunder Client
- [ ] Student can explain which HTTP method does which CRUD letter

## Day 3 Homework

- Write a table in README: Method → Path → CRUD letter
- Finish MongoDB Atlas free cluster + get connection string (for Day 4)
- Add `.env` to `.gitignore` **before** adding secrets

## Day 3 Common Mistakes

- Forgetting `express.json()` → `req.body` is empty  
- Wrong port / server not running while testing  
- CORS errors tomorrow blamed on React — install `cors` today  
- Putting Mongo URI in code or committing `.env`  

---

# Day 4 — MongoDB + Connect React to API

**Theme:** “Save forever, then connect the UI.”

## Teach

| Topic | What to cover |
|-------|----------------|
| MongoDB Atlas | Cloud database; connection string |
| Mongoose | Schema + Model = shape of a Task |
| Replace array | DB instead of `let tasks = []` |
| `fetch` from React | Call `http://localhost:5000/api/tasks` |
| `useEffect` | Load tasks when the page opens |
| Loading / error | Simple messages so the UI doesn’t feel broken |
| Environment vars | `dotenv` + `MONGODB_URI` |

### Task schema

```js
import mongoose from "mongoose";

const taskSchema = new mongoose.Schema(
  {
    title: { type: String, required: true, trim: true },
    done: { type: Boolean, default: false },
  },
  { timestamps: true }
);

export default mongoose.model("Task", taskSchema);
```

## Do Together

1. Connect Express to Atlas with Mongoose
2. Swap in-memory routes to `Task.find()`, `Task.create()`, etc.
3. In React, replace local-only state with API calls:

```js
async function loadTasks() {
  const res = await fetch("http://localhost:5000/api/tasks");
  const data = await res.json();
  setTasks(data);
}

async function addTask(title) {
  const res = await fetch("http://localhost:5000/api/tasks", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title }),
  });
  const newTask = await res.json();
  setTasks((prev) => [...prev, newTask]);
}
```

4. Wire Update + Delete the same way.

## Student Work (Day 4)

| Task | Details |
|------|---------|
| 1 | Add Task model + connect MongoDB |
| 2 | All Express routes use the database |
| 3 | React loads tasks on mount (`useEffect`) |
| 4 | Add / toggle / delete call the API |
| 5 | Refresh the browser — tasks still there |
| 6 | Commit: `Connect React to Express and MongoDB CRUD` |

## Day 4 Deliverable

- [ ] Full CRUD works through the UI
- [ ] Data persists after refresh
- [ ] Server + client both running locally
- [ ] No secrets committed to Git

## Day 4 Homework

- Record a 60-second screen demo (add → edit → delete)
- Add loading text: “Loading tasks…”
- Handle empty title (don’t send blank tasks)

## Day 4 Common Mistakes

- Atlas IP not allowing the student’s computer (`0.0.0.0/0` for learning is OK with mentor guidance)  
- React calling wrong URL / server not running  
- Using `_id` from Mongo but still looking for `id` in the UI — pick one and be consistent  
- `useEffect` infinite loop (missing dependency array `[]`)  

---

# Day 5 — Polish, Demo & Course Finish

**Theme:** “Ship it like a junior developer.”

## Teach

| Topic | What to cover |
|-------|----------------|
| UX polish | Empty state, disable button while saving, confirm delete (optional) |
| Error handling | `try/catch` + show a simple error message |
| README | How to run client + server; screenshots |
| Architecture recap | Student explains CRUD flow out loud |
| What’s next | Auth (JWT), deploy, React Native — future learning path |
| Portfolio | This Task Manager is Project #1 on their GitHub |

## Student Work (Day 5)

| Task | Details |
|------|---------|
| 1 | Empty state: “No tasks yet — add one!” |
| 2 | Basic error message if API is down |
| 3 | Clean README with setup steps |
| 4 | Final commit + push |
| 5 | Live demo to mentor (2–3 minutes) |
| 6 | Stretch: deploy API (Render) + client (Vercel) |

## Day 5 Deliverable — Course Capstone Complete

- [ ] Working MERN Task Manager with full CRUD
- [ ] README a stranger could follow
- [ ] Student can explain Create / Read / Update / Delete through the stack
- [ ] Code on GitHub

---

## Capstone Acceptance Checklist

| Requirement | Done? |
|-------------|-------|
| React UI for tasks | |
| Express REST API | |
| MongoDB persistence | |
| **Create** works | |
| **Read** works | |
| **Update** works | |
| **Delete** works | |
| Data survives refresh | |
| README + GitHub | |
| Student demo completed | |

---

## Week 4 Assessment Quiz

**Passing score:** 8/10 (course completion)

1. What does each letter in MERN stand for?
2. Which part of MERN does the user see and click?
3. Which HTTP method usually **creates** a resource?
4. Which HTTP method usually **deletes** a resource?
5. What is the difference between React state and MongoDB?
6. What does `useState` do?
7. What does `useEffect` do in our Task Manager?
8. Why do we need CORS when React runs on port 5173 and API on 5000?
9. What is a Mongoose schema?
10. **Practical:** Write the `fetch` options (method + headers + body) to create a task titled `"Study"`.

<details>
<summary><strong>Answer Key (Mentor Only)</strong></summary>

1. MongoDB, Express, React, Node  
2. React (frontend)  
3. `POST`  
4. `DELETE`  
5. State is temporary in the browser; MongoDB stores data permanently on the server  
6. Lets a component remember and update values; changing state re-renders the UI  
7. Loads tasks from the API when the page first opens  
8. Browsers block cross-origin requests unless the server allows them  
9. The shape/rules for documents (e.g. Task must have a title)  
10. Example:  
`fetch("http://localhost:5000/api/tasks", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ title: "Study" }) })`

</details>

---

## Mentor Notes

### How to teach this final week

- **One layer at a time:** JS → React UI → API → Database → Connect. Do not introduce MongoDB on Day 2.
- **Always show something working** before adding the next piece.
- Day 3 in-memory API is intentional — isolates Express from database pain.
- Pair-program the first `fetch` from React; let the student repeat Update/Delete alone.
- End Day 5 with a **demo ritual** — clap, push, celebrate. This is the course finish line.

### Pace tips

| If student is… | Do this |
|----------------|---------|
| Moving fast | Add task due dates, or simple filter (All / Done / Open) |
| Struggling with React | Keep everything in `App.jsx` — skip component split |
| Stuck on MongoDB Atlas | Mentor creates cluster; student only pastes URI into `.env` |
| Out of time on Day 5 | Skip deploy; local CRUD + README is enough to “finish” |

### Stop / support triggers

- Cannot explain props vs state → extra 30 min before API work  
- Thunder Client CRUD fails → do not start React connection  
- Atlas connection errors > 20 min → mentor shares a working URI setup checklist  

### After this course (optional next steps)

1. JWT authentication (register/login)  
2. Deploy client + server  
3. Second app: Notes or Expense Tracker (same pattern)  
4. React Native companion later  

---

## Resources

| Resource | Link |
|----------|------|
| React Learn | https://react.dev/learn |
| Vite Guide | https://vitejs.dev/guide/ |
| Express Hello World | https://expressjs.com/en/starter/hello-world.html |
| MongoDB Atlas | https://www.mongodb.com/cloud/atlas |
| Mongoose Docs | https://mongoosejs.com/docs/guide.html |
| MDN — Using Fetch | https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch |

---

## Week 4 / Course Completion Checklist

- [ ] Day 1–5 deliverables complete  
- [ ] Capstone Task Manager: full CRUD on MERN  
- [ ] Quiz ≥ 80%  
- [ ] GitHub repo pushed with README  
- [ ] Student demo given  
- [ ] (Optional) Live deployment URL  

---

**Previous week:** [[Week-03-CSS3]]

**Status:** 🎉 **Final week — course complete when the Task Manager checklist is done.**
