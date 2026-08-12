# Claude Code 101 Labs

Welcome to Claude Code 101! This is a complete, hands-on curriculum for learning to use Claude Code effectively to build full-stack applications. Over 10 labs and one day, you'll build a complete operations dashboard (OpsDeck) from scratch.

---

## Course Overview

**Duration:** ~6 hours (1 full day)  
**Format:** Hands-on labs with Claude Code  
**Target Audience:** Engineers with JavaScript/TypeScript experience

### What You'll Build

A full-stack operations dashboard API:
- **Backend:** Express.js REST API with 4 endpoints (GET, POST, PATCH, DELETE /services)
- **Frontend:** React dashboard with search, filtering, create/edit/delete functionality
- **Testing:** Comprehensive Jest test suite
- **Polish:** Loading, error, and empty states

### What You'll Learn

1. **Claude Code Workflow:** Plan → Generate → Review → Test → Iterate
2. **Scoped Prompting:** Using file references and detailed specs for consistent output
3. **Test-Driven Debugging:** Reading test failures to diagnose and fix bugs
4. **Visual Debugging:** Using Browser DevTools to identify and fix UI issues
5. **Professional Development:** Why code review, testing, and iterative refinement matter

---

## Lab Structure

Each lab is in its own directory with complete instructions:

| Lab | Title | Topic | Time |
|-----|-------|-------|------|
| **01** | Install Claude Code CLI (Cross-OS) | Installation & verification | 30 min |
| **02** | The Core Workflow | Plan, Review, Accept, Run, Observe | 30 min |
| **03** | Project Context | CLAUDE.md and file references | 30 min |
| **04** | Backend Scaffolding | Express server entry point | 45 min |
| **05** | Routes and Validation | Building 4 API endpoints | 45 min |
| **06** | Testing and Debugging | Comprehensive test suite | 45 min |
| **07** | Components and API Binding | React components with API contracts | 45 min |
| **08** | State, Loading, and Error Handling | Polish and user feedback | 45 min |
| **09** | Visual Debugging with Browser Tools | DevTools and targeted fixes | 30 min |
| **10** | Capstone Reflection | Full-stack review and reflection | 30 min |
| | | | **~6 hours total** |

---

## How to Use This Curriculum

### For Instructors

1. **Pre-Course:** Share `prerequisites.md` with students 1-2 days before
2. **Day-Of:** Use each lab's instructions as a teaching guide
3. **Checkpoints:** After Lab 3, Lab 6, Lab 9, students should have working "checkpoint states"
4. **Backup:** Keep the `reference-repo/` as a known-good implementation for students who fall behind

### For Students

1. **Before Lab 1:** Verify you have Node.js v16+, npm, and Claude Code installed
2. **During Each Lab:** Read the lab instructions, follow the steps in order
3. **Key Point:** Don't skip the reflection and challenge sections—they reinforce learning
4. **When Stuck:** Check the `resources/` section at the end of each lab, or ask for clarification

---

## File Organization

```
disney_101/
├── README.md (this file)
├── labs/
│   ├── lab-01-install-claude-code/
│   │   ├── instructions.md
│   │   └── challenges.md
│   ├── lab-02-core-workflow/
│   │   ├── instructions.md
│   │   └── expected-output.md
│   ├── ... (labs 03-10 follow same pattern)
│   └── lab-10-capstone-reflection/
│       └── instructions.md
│
├── reference/
│   ├── prerequisites.md           (required skills before starting)
│   ├── starter-repo-structure.md  (OpsDeck blueprint & checkpoints)
│   ├── reference-repo/            (working implementation for reference)
│   └── starter-template/          (pre-configured project for students)
│
└── sessions/
    ├── curriculum-map.md          (10-lab overview)
    ├── INSTRUCTOR_QUICK_START.md  (setup guide for instructors)
    └── SESSION_HANDOFF.md         (handoff notes from curriculum-architect)
```

---

## Key Design Principles

### 1. **Learning-First**
Every prompt teaches something. Annotations explain *why* each detail matters, not just *what* the code does.

### 2. **No Artificial Failures**
Labs teach from real test output, visual bugs, startup errors—not manufactured problems. You learn what actually goes wrong.

### 3. **Detailed Prompts Guarantee Consistent Output**
By providing exact file paths, response formats, and constraints, prompts produce predictable results. This is the heart of prompt engineering education.

### 4. **Review Before Accepting**
Reviewing changes (using diffs or Plan Mode) is not overhead—it's the only way to catch bugs before they reach production.

### 5. **Test-Driven Debugging**
When something fails, read the error message carefully. It tells you exactly what's wrong. Diagnosis before guessing saves time.

---

## Prerequisites Checklist

Before starting Lab 1, confirm:

- [ ] Node.js v16+ installed (`node --version`)
- [ ] npm installed (`npm --version`)
- [ ] Claude Code CLI installed (`claude --version`)
- [ ] Authenticated to Claude Code (`claude auth`)
- [ ] Text editor or IDE (VS Code, JetBrains, etc.)
- [ ] Command-line comfort (navigating folders, running commands)
- [ ] Git installed (optional but recommended)

If you're missing any of these, start with Lab 01 or see `prerequisites.md` in the reference folder.

---

## Checkpoint States (For Late-Joining Students)

If a student joins late or falls behind, provide the starter template at a checkpoint state:

- **After Lab 3:** Basic CLAUDE.md generated, server shells in place
- **After Lab 6:** Backend complete, all tests passing
- **After Lab 9:** Frontend complete, loading/error/empty states working

See `starter-repo-structure.md` in the reference folder for detailed checkpoint documentation.

---

## Expected Outcomes

### By Lab 3
- Claude Code CLI is installed and working
- Plan Mode is understood and practiced
- CLAUDE.md is generated and hand-edited
- Students understand file references and scoped prompting

### By Lab 6
- Express.js server scaffolded with proper middleware
- 4 API endpoints (GET, POST, PATCH, DELETE) fully working
- Input validation implemented
- Comprehensive test suite (all passing)
- **Checkpoint:** Backend is production-ready (for this course)

### By Lab 9
- React dashboard with 5+ components
- Components bind correctly to API responses
- Loading, error, and empty states implemented
- Visual debugging practiced with Browser DevTools
- **Checkpoint:** Full-stack application is feature-complete

### By Lab 10
- Students can articulate the Plan → Generate → Review → Test → Iterate workflow
- Students understand when to trust AI output and when to review carefully
- Students recognize that human judgment is essential in engineering

---

## Common Challenges & Solutions

**Q: The server won't start. What do I do?**  
A: See "Failure Recovery" section in Lab 04. Diagnose the error using the provided scenarios. Common causes: missing routes file, Node version mismatch, port already in use.

**Q: Tests are failing. Where do I start?**  
A: Read the exact test failure message. It tells you what was expected vs. what happened. Use that exact message in a follow-up prompt to Claude Code. See Lab 05 for examples.

**Q: The frontend components don't display correctly. How do I debug?**  
A: Use Browser DevTools (Inspector, Console, Network). Gather evidence (screenshot, HTML/CSS, error messages) before asking Claude for a fix. See Lab 09 for full debugging workflow.

**Q: I'm stuck on a lab. What should I do?**  
A: 1) Read the lab instructions again carefully. 2) Check the Resources section at the end of the lab. 3) Look at the reference-repo for examples. 4) Ask Claude Code for help (your main debugging partner all day).

---

## Time Management Tips

- **Labs 1-3:** Go slow and practice. These are foundation labs.
- **Labs 4-6:** These move faster now that you understand the workflow.
- **Labs 7-9:** Frontend labs are similar to backend; parallelization possible (though not recommended for learning).
- **Lab 10:** Don't skip reflection. It cements the learning.

**If you're running short on time:**
- Skip the "Gold" challenges (do Bronze and Silver)
- Skim optional resources
- Do Lab 10 reflection quickly (10 min instead of 30)
- Focus on getting all core tasks done, polish later

---

## Instructor Notes

### Pacing Guide

- **Morning (0-3 hours):** Labs 1-6 (foundation through backend complete)
- **Lunch break:** 30-60 min
- **Afternoon (3-6 hours):** Labs 7-10 (frontend through reflection)

### Demo Live Before Students Start

- **Lab 2:** Walk through the workflow live on screen (Plan Mode, review diff, run server)
- **Lab 4:** Demonstrate troubleshooting a startup error (show the error message, show how to ask Claude for a fix)
- **Lab 9:** Demo Browser DevTools on a broken component (Inspector, Console, Network tabs)

### Common Student Mistakes

- **Rejecting valid output too quickly:** Encourage students to try the code first, then refine if needed
- **Not reading error messages:** Emphasize that error messages are your guide to diagnosis
- **Skipping the review step:** Reinforce that reviewing diffs prevents bugs from entering the codebase
- **Guessing at fixes instead of diagnosing:** Encourage evidence-first debugging

---

## References

- **Claude Code Documentation:** https://claude.ai/claude-code
- **Express.js Guide:** https://expressjs.com/
- **React Documentation:** https://react.dev/
- **Jest Testing:** https://jestjs.io/
- **Browser DevTools:** https://developer.mozilla.org/en-US/docs/Tools/

---

## Support & Feedback

If you have questions, suggestions, or improvements for this curriculum:

1. Check the lab's Resources section first
2. Refer to the reference-repo for examples
3. Ask Claude Code (it's your copilot for the day!)
4. Consult with peers or instructors

---

## Course Summary

This curriculum teaches a single, powerful workflow: **Plan, Generate, Review, Test, Iterate**. By the end of the day, you'll be able to apply this workflow to any coding task using Claude Code. You'll understand that AI is a tool for drafting code quickly, but human judgment—through review, testing, and iteration—is what ensures quality. Good luck!
