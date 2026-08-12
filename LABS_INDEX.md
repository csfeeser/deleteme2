# Claude Code 101 Labs — Quick Index

Quick navigation for all 10 labs in the course.

---

## Lab Overview

| # | Title | Focus | Key Skills | Time |
|---|-------|-------|-----------|------|
| 1️⃣  | [Install Claude Code CLI](./labs/lab-01-install-claude-code/) | Setup | Installation, PATH, authentication | 30 min |
| 2️⃣  | [The Core Workflow](./labs/lab-02-core-workflow/) | Workflow | Plan Mode, review diffs, iterate | 30 min |
| 3️⃣  | [Project Context](./labs/lab-03-project-context/) | Context | CLAUDE.md, file references, scoped prompts | 30 min |
| 4️⃣  | [Backend Scaffolding](./labs/lab-04-backend-scaffolding/) | Architecture | Express server, middleware, startup errors | 45 min |
| 5️⃣  | [Routes and Validation](./labs/lab-05-routes-validation/) | Backend | Building 4 API endpoints, validation, test-driven debugging | 45 min |
| 6️⃣  | [Testing and Debugging](./labs/lab-06-testing-debugging/) | Testing | Comprehensive tests, parsing failures, iteration | 45 min |
| 7️⃣  | [Components and API Binding](./labs/lab-07-components-binding/) | Frontend | React components, API contracts, data binding | 45 min |
| 8️⃣  | [State, Loading, and Error Handling](./labs/lab-08-state-loading-error/) | Polish | Loading spinners, error messages, empty states | 45 min |
| 9️⃣  | [Visual Debugging](./labs/lab-09-visual-debugging/) | Debugging | Browser DevTools, evidence gathering, targeted fixes | 30 min |
| 🔟 | [Capstone Reflection](./labs/lab-10-capstone-reflection/) | Synthesis | Full-stack review, workflow reflection, lessons learned | 30 min |

**Total: ~6 hours**

---

## Lab Details

### **Lab 01: Install Claude Code CLI (Cross-OS)**
**What you'll do:** Install Claude Code on Windows/macOS/Linux, verify authentication, understand permission modes.  
**Key takeaway:** Claude Code CLI is your main tool for the course.  
**[→ Read Lab 01](./labs/lab-01-install-claude-code/instructions.md)**

---

### **Lab 02: The Core Workflow — Plan, Edit, Run, Observe**
**What you'll do:** Add request logging middleware to an Express server using the full Claude Code workflow.  
**Key takeaway:** Plan → Review → Accept → Run → Observe is the rhythm of AI-assisted development.  
**Key skills:** Plan Mode, diff review, iterative refinement  
**[→ Read Lab 02](./labs/lab-02-core-workflow/instructions.md)**

---

### **Lab 03: Project Context — CLAUDE.md and File References**
**What you'll do:** Generate and hand-edit a CLAUDE.md file; compare vague vs. detailed prompts.  
**Key takeaway:** Detailed specs and file references make Claude's output predictable.  
**Key skills:** `/init` command, file references, scoped prompting  
**[→ Read Lab 03](./labs/lab-03-project-context/instructions.md)**

---

### **Lab 04: Backend Scaffolding — Architecture and Entry Point**
**What you'll do:** Ask Claude to propose an architecture (Plan Mode), then scaffold the Express server entry point.  
**Key takeaway:** Architecture first, code second. Review before changes. Debug startup errors systematically.  
**Key skills:** Architecture review, Plan Mode for complex changes, error recovery  
**[→ Read Lab 04](./labs/lab-04-backend-scaffolding/instructions.md)**

---

### **Lab 05: Routes and Validation**
**What you'll do:** Build 4 REST API endpoints (GET, POST, PATCH, DELETE) with full validation; run tests and fix failures.  
**Key takeaway:** Test failures tell you exactly what's wrong. Read them. Diagnose systematically.  
**Key skills:** Building REST APIs, input validation, test-driven debugging  
**[→ Read Lab 05](./labs/lab-05-routes-validation/instructions.md)**

---

### **Lab 06: Testing and Debugging**
**What you'll do:** Generate a comprehensive test suite; iterate through failures until all tests pass.  
**Key takeaway:** Tests are your safety net. Writing good tests scales better than manual checking.  
**Key skills:** Test suite design, parsing Jest output, regression prevention  
**[→ Read Lab 06](./labs/lab-06-testing-debugging/instructions.md)**

---

### **Lab 07: Components and API Binding**
**What you'll do:** Build React components (ServiceDashboard, ServiceList, ServiceCard, SearchBar, ServiceForm) that consume the backend API.  
**Key takeaway:** Show Claude the exact API contract (response shape); it generates components that bind correctly.  
**Key skills:** React functional components, useState/useEffect, API contracts, data binding  
**[→ Read Lab 07](./labs/lab-07-components-binding/instructions.md)**

---

### **Lab 08: State, Loading, and Error Handling**
**What you'll do:** Add loading states (spinners), error states (error messages + retry), and empty states to frontend components.  
**Key takeaway:** These "polish" details separate professional apps from basic ones. Users need feedback at every step.  
**Key skills:** Conditional rendering, state management, UX patterns  
**[→ Read Lab 08](./labs/lab-08-state-loading-error/instructions.md)**

---

### **Lab 09: Visual Debugging with Browser Tools**
**What you'll do:** Use Browser DevTools (Inspector, Console, Network) to diagnose visual bugs; bring evidence to Claude for targeted fixes.  
**Key takeaway:** Gather evidence first. Screenshots, console errors, and network logs guide diagnosis.  
**Key skills:** Browser DevTools, visual debugging, evidence-driven problem solving  
**[→ Read Lab 09](./labs/lab-09-visual-debugging/instructions.md)**

---

### **Lab 10: Capstone — Reflect on Your Full-Stack Application and Workflow**
**What you'll do:** Walk through your completed application; reflect on the workflow; discuss AI strengths and limits.  
**Key takeaway:** AI generates code quickly. Human judgment through review, testing, and iteration ensures quality.  
**Key skills:** Articulating workflows, critical thinking, professional judgment  
**[→ Read Lab 10](./labs/lab-10-capstone-reflection/instructions.md)**

---

## Reference Materials

### Prerequisites & Setup
- **[Prerequisites](./reference/prerequisites.md)** — Required and recommended skills before Lab 1
- **[Starter Repo Structure](./reference/starter-repo-structure.md)** — OpsDeck blueprint and checkpoint states

### Key Commands

**Lab 01:**
```bash
node --version           # Verify Node.js v16+
npm --version           # Verify npm
npm install -g claude   # Install Claude Code CLI
claude --version        # Verify installation
claude auth             # Authenticate
```

**Labs 2-6 (Backend):**
```bash
cd starter-repo
npm install             # Install dependencies
npm run dev             # Start backend server (http://localhost:3000)
npm test                # Run Jest tests
claude                  # Start Claude Code session
```

**Labs 7-9 (Frontend):**
```bash
npm run dev:frontend    # Start frontend dev server (http://localhost:3001)
# Browser: Open http://localhost:3001
# DevTools: F12 or right-click → Inspect
```

---

## Checkpoints (If You Fall Behind)

If you join late or need to catch up, use these checkpoint states:

| Checkpoint | Completed Labs | Starter State |
|------------|---|---|
| After Lab 3 | Installation + Workflow + Context | Server shells, CLAUDE.md generated |
| After Lab 6 | Backend complete | 4 endpoints built, all tests passing |
| After Lab 9 | Full-stack complete | Frontend built, loading/error states, visual debugging done |

See `starter-repo-structure.md` for details.

---

## Common Questions

**Q: I'm stuck on a lab. What do I do?**
1. Re-read the lab instructions carefully
2. Check the Resources section at the end of the lab
3. Look at the reference-repo for examples
4. Use Claude Code (ask it for help!)

**Q: Do I have to do all the challenges?**
- **Bronze & Silver:** Highly recommended (they reinforce learning)
- **Gold:** Optional but valuable (they extend your skills)

**Q: What if I don't finish by the end of the day?**
- Use checkpoint states to catch up on future runs
- Focus on understanding the workflow (Labs 1-3 and Lab 10)
- Backend (Labs 4-6) is more important than polish (Lab 8)

**Q: Can I skip a lab?**
- Labs 1-3 are prerequisites; don't skip
- Labs 4-9 build on each other; don't skip
- Lab 10 is synthesis; worth doing even if rushed

---

## Success Criteria

By the end of Lab 10, you should be able to:

✅ Install and authenticate Claude Code CLI  
✅ Execute the Plan → Generate → Review → Test → Iterate workflow  
✅ Write detailed, scoped prompts that produce consistent output  
✅ Build REST APIs with proper validation and error handling  
✅ Write and run comprehensive test suites  
✅ Build React components that bind to API responses  
✅ Add loading, error, and empty states for UX polish  
✅ Use Browser DevTools to diagnose and fix visual bugs  
✅ Explain why reviewing AI output is essential, not overhead  

---

## Quick Links

- **Main README:** [README.md](./README.md)
- **Lab 01 Instructions:** [Lab 01](./labs/lab-01-install-claude-code/instructions.md)
- **Lab 02 Instructions:** [Lab 02](./labs/lab-02-core-workflow/instructions.md)
- **Lab 03 Instructions:** [Lab 03](./labs/lab-03-project-context/instructions.md)
- **Lab 04 Instructions:** [Lab 04](./labs/lab-04-backend-scaffolding/instructions.md)
- **Lab 05 Instructions:** [Lab 05](./labs/lab-05-routes-validation/instructions.md)
- **Lab 06 Instructions:** [Lab 06](./labs/lab-06-testing-debugging/instructions.md)
- **Lab 07 Instructions:** [Lab 07](./labs/lab-07-components-binding/instructions.md)
- **Lab 08 Instructions:** [Lab 08](./labs/lab-08-state-loading-error/instructions.md)
- **Lab 09 Instructions:** [Lab 09](./labs/lab-09-visual-debugging/instructions.md)
- **Lab 10 Instructions:** [Lab 10](./labs/lab-10-capstone-reflection/instructions.md)

---

**Start with Lab 01 → Read the instructions → Follow the steps → Reflect on what you learned.**

Good luck! 🚀
