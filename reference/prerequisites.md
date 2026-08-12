# Prerequisites for Claude Code 101

**Target Audience:** Engineers with professional programming experience in JavaScript/TypeScript

**Minimum Skills Required (before Lab 1):**

---

## Required

### 1. JavaScript/TypeScript Fundamentals
- Variables, functions, arrow functions
- Basic object and array operations
- Promise and async/await (for API calls in frontend)
- ES6 modules (import/export)
- **Why:** All code throughout the course is TypeScript. Students need to read and understand type annotations, not write them from scratch, but foundational JS/TS literacy is non-negotiable.

### 2. Node.js and npm
- Install packages globally and locally (`npm install`, `npm install -g`)
- Understand `package.json` structure and run scripts (`npm run dev`, `npm test`)
- Know how to check Node version and upgrade if needed
- **Why:** Every lab uses `npm` to install dependencies and run the app.

### 3. Command-Line Basics
- Navigate directories (`cd`, `ls`/`dir`)
- Understand absolute vs. relative paths
- Run commands and read basic error output
- **Why:** Labs are run from the terminal; students debug by reading CLI output.

### 4. Basic Git Workflow
- Initialize a repo (`git init`)
- Stage and commit changes (`git add`, `git commit`)
- Understand .gitignore
- **Why:** Labs 2–3 involve reading and editing a CLAUDE.md file; students should commit their work.

### 5. Text Editor or IDE
- Open, edit, and save files in VS Code, JetBrains, or similar
- Install extensions (optional but helpful: ES Lint, Prettier, TypeScript)
- **Why:** Students read generated code and hand-edit CLAUDE.md; a good editor prevents syntax errors.

---

## Strongly Recommended (but not required before Lab 1)

### 6. React Basics (for Lab 7+)
- Component syntax: functional components with hooks
- `useState` and `useEffect` hooks
- Props and passing data down
- Conditional rendering and lists
- **Why:** Labs 7–9 build React components. If students have *no* React experience, they'll need extra help reading component code. Recommend a quick React tutorial (30 min) before starting Lab 7.
- **Not required for:** Labs 1–6 (purely backend and DevTools)

### 7. Browser Developer Tools (for Lab 9)
- Open Inspector/DevTools (F12 or right-click → Inspect)
- Navigate the Elements tab to inspect HTML/CSS
- Open the Console tab to read error messages
- Use the Network tab to see API requests and responses
- **Why:** Lab 9 explicitly teaches diagnosing layout bugs with DevTools. If students haven't used DevTools before, they'll struggle.
- **Not required for:** Labs 1–8 (backend and frontend development, but not debugging)

### 8. Reading Test Output (for Labs 5–6)
- Understand Jest test output: which tests pass/fail, assertion error messages
- Read stack traces to find the line where a test failed
- Recognize common assertion patterns: `expect(x).toBe(y)`, `expect(fn).toThrow()`
- **Why:** Labs 5–6 teach test-driven debugging. Students must parse test failures to craft fix requests to Claude Code.
- **Not required for:** Labs 1–4 (no tests yet)

### 9. Express.js Basics (helpful for Lab 4+)
- Route handlers: `app.get('/path', (req, res) => {...})`
- Middleware concept: functions that process requests before they reach routes
- HTTP methods: GET, POST, PATCH, DELETE and when to use each
- Request body and query parameters
- **Why:** Lab 4 scaffolds an Express server. Understanding basic Express patterns helps students review and validate Claude Code's output.
- **Not required for:** Labs 1–3

---

## Pre-Course Checklist

Before starting Lab 1, students should confirm:

- [ ] Node.js v16+ installed (`node --version`)
- [ ] npm installed (`npm --version`)
- [ ] A text editor or IDE open and working
- [ ] Can navigate the terminal and run basic commands
- [ ] Git installed (`git --version`, optional but recommended)
- [ ] Claude Code CLI installed (`claude --version`)
- [ ] Authenticated to Claude Code (can run `claude ask "test prompt"`)

---

## For Instructors: What to Emphasize

1. **JavaScript/TypeScript is the baseline.** If a student has never written JavaScript, recommend a 1–2 hour primer before the course starts (no need to be fluent, but they need to recognize syntax).

2. **React and Express are learned *during* the course.** Students don't need to be experts. They learn by reading Claude Code's generated code and tweaking it. Pre-course React/Express familiarity is a bonus, not a requirement.

3. **DevTools and test output are taught in the labs themselves.** Labs 5–6 and Lab 9 explicitly walk through these skills. Students won't be blindsided.

4. **Bring Node.js and npm.** These are non-negotiable. They're the only real dependency before Lab 1. If a student's Node version is old, update before starting.

5. **Normalize using Claude Code to scaffold code.** By Lab 4, students will be pasting detailed prompts into Claude Code. Before that, emphasize that this is *how* they'll learn to write good specs—not by memorizing syntax, but by seeing Claude Code's output and learning to refine their requests.

---

## Optional Pre-Course Prep

For students who want to get ahead:

1. **React:** "React 18 Quick Start" (official docs, 30 min)
2. **Express:** "Building a REST API with Express" (MDN or Scrimba, 45 min)
3. **Testing:** "Jest Basics" (official docs, 30 min)

But these are *optional*. The course is self-contained.
