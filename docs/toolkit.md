# Express Note-Taking API — Toolkit Document

## 1) Title & Objective

**Tech:** Node.js + Express.js  
**Objective:** Build a minimal REST API for notes to learn backend development and document the process using Generative AI.

---

## 2) Quick Summary of the Technology

**Node.js**  
JavaScript runtime that allows JS to run on the server. Strengths: asynchronous I/O, large ecosystem, simple to learn.

**Express.js**  
Minimal and flexible web framework for building backend services.

**Real-world usage:** Many production systems use Node/Express for scalable services.

---

## 3) System Requirements

- OS: Windows/macOS/Linux
- Node.js v18+
- npm (ships with Node)
- Editor: VS Code (recommended)
- Deps: express

---

## 4) Installation & Setup

```bash
# clone repo
git clone <your-repo-url>
cd express-capstone-project

# install
npm install

# start
npm start
```

Server will run at `http://127.0.0.1:3000`.

---

## 5) Minimal Working Example

**Endpoints**

- GET /notes → list all notes
- POST /notes → create a note `{ id, title, content }`

**Example**

```
# start with an empty array
GET /notes
-> []

# create a note
POST /notes
{ "title": "Hello", "content": "This is my first note" }

-> 201 Created
{
  "id": 1,
  "title": "Hello",
  "content": "This is my first note",
  "createdAt": "2025-..."
}

# GET /notes now returns the note in the array
```

---

## 6) AI Prompt Journal (with refined prompts)

See `docs/ai-prompt-journal.md` for full prompts, responses, and reflections.

**Snapshot**
| Step | Prompt Theme                            | Key Takeaways                               |
| ---: | --------------------------------------- | ------------------------------------------- |
|    1 | Conceptual understanding (Express/Node) | Middleware, routing, request lifecycle      |
|    2 | Deep-dive (async & modularization)      | async/await, modular routes/services        |
|    3 | Guided implementation (CRUD)            | Validation, response codes, in-memory store |
|    4 | Verification                            | Testing routes, error handling improvements |

## 7) Common Issues & Fixes

| Issue                     | Cause                               | Fix                                 |
| ------------------------- | ----------------------------------- | ----------------------------------- |
| Port already in use       | Previous instance running           | Stop old process or change PORT     |
| `undefined` request body  | Missing `express.json()` middleware | Add `app.use(express.json())`       |
| Crashes on missing fields | No validation                       | Add checks and return 400           |
| CORS blocked              | No CORS headers                     | Install & enable `cors` if required |

---

## 8) References

- Express.js official docs: https://expressjs.com
- Node.js official docs: https://nodejs.org
- MDN Web Docs
