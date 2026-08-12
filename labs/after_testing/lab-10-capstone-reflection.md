# Lab 10: Capstone — Reflect on Your Full-Stack Application and Workflow

## Lab Objective

**Walk through your completed full-stack application; reflect on the Claude Code workflow you've practiced all day; discuss when AI assistance was essential and when human judgment was critical; understand that AI output is a draft, not finished code.**

This final lab isn't about coding—it's about reflection. You've built a complete application from scratch in one day using Claude Code. Now you'll review what you built, articulate what you learned, and recognize that the workflow—Plan, Generate, Review, Test, Iterate—is what makes AI-assisted development work. AI generates code; you ensure it's correct.

After this lab, you will be able to:

- Walk through a full-stack application and explain how data flows end-to-end
- Articulate the Plan → Generate → Review → Test → Iterate workflow
- Identify moments where you rejected Claude's output and refined the request
- Explain where Claude Code saved time and where human judgment was essential
- Recognize that reviewing AI output is not overhead; it's the only way to ship safely

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-09 (complete full-stack application built)
- Working backend API (src/server.ts, src/routes/services.ts)
- Working frontend dashboard (React components with loading/error/empty states)
- Passing test suite (all tests green)

## Procedure

1. **Set up three terminals for the full application.** We'll walk through the application end-to-end. First, navigate to the opsdeck directory and ensure both the backend and frontend are running.

    `student@bchd:~$` `cd opsdeck`

   Terminal 1: Backend
    `student@bchd:~/opsdeck$` `npm run dev`

   Terminal 2: Frontend
    `student@bchd:~/opsdeck$` `npm run dev:frontend`

   Terminal 3: Tests (optional)
    `student@bchd:~/opsdeck$` `npm test`

0. **Verify ServiceForm supports edit mode.** Edit/Delete wiring depends on ServiceForm already accepting an `initialService` prop and switching its title to "Edit Service" when editing. Check this before proceeding.

   Open `frontend/src/components/ServiceForm.tsx` in your editor and look for:
   - `initialService?: Service` in the props
   - Logic that checks `if (initialService)` to set up edit mode (pre-populate fields, change title)

   > If you see these, great — ServiceForm already supports edit mode from Lab 07. If ServiceForm doesn't have this, you need to ask Claude to add it before attempting the Edit/Delete wiring below. The wiring prompt assumes it exists.

0. **Add Edit and Delete actions if you haven't already.** Lab 07 explicitly deferred these ("No action buttons yet — we'll add those in a challenge") and no lab since has come back to build them. Before the walkthrough below can exercise the full CRUD flow, wire them in now if `ServiceCard.tsx` doesn't already have Edit/Delete buttons:

   ```
   The dashboard is missing Edit and Delete actions on each service — ServiceForm already
   supports edit mode via its initialService prop, but nothing in the UI triggers it, and
   there's no delete button anywhere.

   1. Add "Edit" and "Delete" buttons to ServiceCard.tsx. Add props
      onEdit: (service: Service) => void and onDelete: (service: Service) => void,
      called with the card's own service when clicked.
   2. Update ServiceList.tsx to accept and forward onEdit/onDelete props to each ServiceCard.
   3. Update ServiceDashboard.tsx to:
      - Track which service (if any) is being edited, so ServiceForm can be opened in edit
        mode with initialService set, and its title becomes "Edit Service"
      - On edit submit, PATCH http://localhost:3000/services/:id with the changed fields
        instead of POST, then refetch and close the form
      - On delete, call DELETE http://localhost:3000/services/:id, then refetch (add a
        simple confirm() before deleting)
      - Pass onEdit and onDelete down through ServiceList
   4. In ServiceForm.tsx, make sure the uptime <input type="number"> has step="any" — uptime
      values from the seed data include decimals (e.g. 99.99), and the browser's default
      number-input step (1) silently rejects decimal values and blocks form submission with
      no console error. This is easy to miss since nothing visibly fails except the form
      just not closing.

   Keep this scoped to wiring in edit/delete — don't change the visual design beyond what's
   needed.
   ```

   > Review the diff, then test it: click Edit on a service, change something, submit — the form should close and the change should appear in the list. Click Delete on a service — after confirming, it should disappear. If a submit silently does nothing (form stays open, no request in the Network tab), check the uptime field's `step` attribute first — that's the most likely cause.

0. **Open the frontend and test the full data flow.** We make test requests to see the end-to-end flow.

   Open your frontend dev server's URL (check the terminal — typically http://localhost:5173, but may differ if that port was busy).

   Perform these actions and observe the flow:
   - **Observe the initial load:** The dashboard fetches the service list and displays 8 seed services
   - **Search/filter:** Use the SearchBar to filter services by name or status
   - **Create a service:** Use the form to add a new service
   - **Edit a service:** Update an existing service's name or status
   - **Delete a service:** Remove a service
   - **Observe the updated list:** After each action, the list updates

0. **Trace the data flow from API to frontend.** We understand how data moves end-to-end to help explain what you built.

   For each action above, trace the data flow:
   - **User action:** What did you click or type?
   - **Frontend code:** Which component handled it?
   - **Backend request:** Which endpoint was called (GET, POST, PATCH, DELETE)?
   - **Database change:** How did the in-memory data change?
   - **Frontend update:** How did the component re-render?

0. **Review the backend code and architecture.** We understand the structure by reading src/server.ts and src/routes/services.ts.

   Read through the code. Answer these questions:
   - How many lines of code are in src/server.ts? (Should be ~30, focused on middleware setup)
   - How many lines of code are in src/routes/services.ts? (Should be ~100-150, with all 4 endpoints)
   - How is validation handled? (Inline in each route, or separate middleware?)
   - How are errors handled? (ErrorHandler middleware at the end)

0. **Review the frontend component structure.** We understand the implementation by reading frontend/src/components/ServiceDashboard.tsx.

   Read through the code. Answer these questions:
   - How does the component fetch data? (useEffect with fetch)
   - How does it handle the three states? (loading, error, empty)
   - How does it bind API response data to component state? (useState)
   - How does the component communicate with child components? (props)

0. **Review the test suite.** We understand what was verified by reading src/__tests__/routes.test.ts.

   Count the tests:
   - How many total tests? (Should be 15-20+)
   - How many test happy paths? (successful requests)
   - How many test validation failures?
   - How many test error cases (404, 400)?
   - What would happen if you removed the test suite? (You'd ship broken code)

0. **Reflect on the Claude Code workflow.** We discuss the workflow you practiced all day.

   **The Workflow:** Plan → Generate → Review → Test → Iterate

   Answer these reflection questions:
   1. **Did the plan step help?** In Labs 2, 4, 7, did you use Plan Mode? Did reviewing the plan before accepting changes prevent mistakes?
   2. **Was the review step valuable?** How many times did you reject or refine Claude's output? What made you reject it?
   3. **Did testing catch bugs?** In Labs 5-6, how many bugs did the test suite find? Would you have shipped broken code without tests?
   4. **How much time did iteration save?** When you asked Claude to refine a request, how much faster was it compared to starting from scratch?
   5. **Where did Claude excel?** What parts of the code were generated quickly and correctly?
   6. **Where did you have to step in?** What parts required human judgment or debugging?

0. **Identify key moments when reviewing AI output mattered.** We discuss specific instances throughout the labs.

   Reflect on these moments:
   - **Lab 2:** Did Claude's logging middleware match your exact format, or did you have to refine it?
   - **Lab 4:** Did the server start on the first try, or did you diagnose and fix errors?
   - **Lab 5:** How many test failures did you have to fix?
   - **Lab 7:** Did the components bind to API data correctly, or did you have to adjust field names?
   - **Lab 9:** Did you find visual bugs that Claude's output had?

0. **Discuss when and how AI assistance was essential.** We assess the value Claude Code provided.

   Think about these questions:
   - **Scaffolding:** How long would it take you to write all this code from scratch? How long did Claude Code take?
   - **Iteration:** When you asked Claude to refine a request, how much faster was it than manual edits?
   - **Testing:** Would you have written a comprehensive test suite by hand? How much time did Claude save?
   - **Boilerplate:** How much of the code is boilerplate (middleware setup, component structure) vs. business logic?

0. **Discuss what's missing for production.** We recognize the gap between course projects and shipping production code.

   Your application works, but is it production-ready? What's missing?

   - **Logging:** No structured logging (just console.log)
   - **Monitoring:** No error tracking or performance monitoring
   - **Authentication:** No user login or authorization
   - **Database:** Data is in-memory; no persistence
   - **Deployment:** No Docker, Kubernetes, or deployment config
   - **Security:** No rate limiting, input sanitization, CORS config
   - **Documentation:** No API docs (Swagger/OpenAPI)
   - **Performance:** No caching, compression, or optimization

   > **Why didn't Claude generate these?** Because they weren't in your requirements. Claude responds to your prompts; it doesn't add features you didn't ask for (which would waste time). Production hardening is a human decision, not AI automation.

0. **Discuss model choice and cost.** We assess the economics of AI-assisted development.

   You used Claude Code with a specific model. Answer these questions:

   - **Speed vs. capability:** Would a faster/cheaper model have worked? What might have gone wrong?
   - **Code quality:** Did the model generate high-quality code, or did you have to refactor?
   - **Error recovery:** When things failed, was it easy to diagnose and ask for targeted fixes?
   - **Cost:** How much did running this course cost in API calls? (Discuss Claude's pricing)

0. **Recognize that AI output is a draft, not finished code.** We establish a key principle for AI-assisted work.

   Reflect on these statements:
   - "Accepting AI output without review is the failure mode" — Do you agree? Why?
   - "The workflow (Plan → Review → Accept → Run → Observe) is more important than the tool" — Do you agree? Why?
   - "Testing is the only way to verify AI output works correctly" — How many bugs did tests catch?
   - "Human judgment is still essential" — When did you have to make decisions Claude couldn't?

0. **END CHALLENGE: Write your own reflection on the workflow.** You'll document what you learned.

   Write a one-page reflection (2-3 paragraphs) answering these questions:

   1. **Workflow Learning:** What did the Plan → Generate → Review → Test → Iterate workflow teach you? How would you use it in your own projects?

   2. **AI Strengths & Limits:** Where did Claude Code excel? Where did it fall short? When did human judgment make the difference?

   3. **Code Review Matters:** How confident are you in the code you generated? What would you check before shipping to production?

   4. **Next Steps:** How would you apply this workflow to a real project? What would you do differently?

   Save your reflection to a text file and share it with your team (if applicable).

## Conclusion

You've completed a full-stack application from scratch in one day using Claude Code. More importantly, you've learned a workflow—Plan, Generate, Review, Test, Iterate—that works for any coding task. This workflow ensures that AI assistance accelerates your work without sacrificing quality.

The key insight: **AI is a tool for drafting, not for shipping.** Review every change. Test everything. Use human judgment to decide when AI suggestions are worth accepting and when they need refinement.

## Reflection Questions (for Discussion)

**On the workflow:**
- Did Plan Mode prevent mistakes? When?
- How many times did you reject Claude's first attempt and ask for refinement?
- Did the test suite catch bugs you would have missed?
- Did the review step feel like overhead, or did it catch real issues?

**On code quality:**
- If you had to explain this code to a colleague, how much would you have to edit first?
- Would you be comfortable shipping this to production right now? What would you add?
- Did Claude generate code that matches your project's style and conventions?

**On learning:**
- What's one thing about backend development you didn't understand before this course?
- What's one thing about React components you now understand better?
- How has your view of "AI-assisted development" changed after this experience?

**On the tool:**
- Does Claude Code feel like an IDE, a copilot, or something else?
- When would you reach for Claude Code vs. writing code by hand?
- What features would make Claude Code more useful for your workflow?

## Resources

- [Claude Code Workflow Documentation](https://claude.ai/claude-code)
- [Prompt Engineering Best Practices](https://docs.anthropic.com/en/docs/build-a-chatbook)
- [Full-Stack Development Patterns](https://expressjs.com/)
- [React Best Practices](https://react.dev/)
- [Testing in Production](https://en.wikipedia.org/wiki/Shift-left_testing)
- [Code Review Culture](https://google.github.io/eng-practices/review/)

## Course Summary

**What You Built:**
- OpsDeck: A full-stack operations dashboard
- Backend: Express.js API with 4 endpoints (GET, POST, PATCH, DELETE /services)
- Frontend: React dashboard with search, filtering, create/edit/delete, loading/error/empty states
- Testing: Comprehensive test suite (Node's built-in test runner) covering happy paths, validation failures, and error cases

**What You Learned:**
1. **Plan Mode:** Review approaches before changes
2. **File References:** Scope requests to specific files for predictability
3. **Detailed Prompts:** Specifications reduce ambiguity
4. **Test-Driven Debugging:** Tests guide you to the root cause
5. **Visual Debugging:** Browser DevTools reveal what CSS/JS issues cause bugs
6. **State Management:** Loading, error, and empty states make apps professional
7. **API Contracts:** Show Claude the exact data shape; it binds correctly
8. **Code Review:** Never ship code without reviewing it

**Time Breakdown (Estimated):**
- Lab 1: Installation & setup (30 min)
- Lab 2-3: Workflow & context (45 min)
- Lab 4-6: Backend (90 min)
- Lab 7-9: Frontend (90 min)
- Lab 10: Reflection (30 min)
- **Total: 6 hours**

**Success Criteria:**
✅ Backend API with 4 working endpoints
✅ Frontend dashboard displaying services
✅ Full test suite (all tests passing)
✅ Loading, error, and empty states
✅ Visual debugging practice
✅ Understanding of the Claude Code workflow

**Congratulations!** You've completed Claude Code 101. You now understand how to use AI assistance effectively in your development workflow. The tools and techniques you've learned apply to any coding task: always plan, review before accepting, test thoroughly, and iterate when needed. Good luck with your future projects!
