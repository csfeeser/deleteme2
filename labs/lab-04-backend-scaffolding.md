# Lab 04: Backend Scaffolding — Architecture and Entry Point

## Lab Objective

**Propose a backend architecture in Plan Mode, then scaffold the Express server entry point.**

This lab teaches you that good architecture comes *before* code. You'll ask Claude to propose how to organize your backend files and middleware setup, review the plan, then scaffold the Express server entry point. You'll also learn how to diagnose and fix common startup errors.

After this lab, you will be able to:

- Ask Claude to propose an architecture before generating code
- Use Plan Mode to review and approve complex approaches
- Scaffold an Express server entry point with middleware and routing
- Diagnose and fix common startup errors (missing files, port conflicts, TypeScript errors)
- Understand that failing to start is not the end; it's a debugging opportunity

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-03 (Claude Code workflow and project context understood)
- The opsdeck repo with CLAUDE.md from Lab 03

## Procedure

1. **Change to the project directory.** We'll start from the opsdeck folder where Claude Code will create src/server.ts.

    `student@bchd:~$` `cd opsdeck`

0. **Start a Claude Code session.** We ask Claude to propose an architecture before we write any code, which prevents big mistakes later.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste the architecture proposal prompt.** We get Claude's approach in Plan Mode, which lets us review and approve (or refine) before any files are modified.

   Paste this prompt exactly:

   ```
   I'm building a backend API for an operations dashboard. Here's my high-level plan:

   **App:** OpsDeck (operations service dashboard)
   **Core entity:** Service (name, status, uptime, lastCheck, description)
   **Endpoints to build:**
   - GET /services (list with search/filter by name and status)
   - POST /services (create new service)
   - PATCH /services/:id (update existing service)
   - DELETE /services/:id (delete service)

   **Tech stack:** Express.js, TypeScript, Node.js

   **Data model:** In-memory array of services (no database), with 8 seed services 
   pre-loaded on startup. Data resets when the server restarts (intentional for this course).

   Before I start building, propose an architecture. Tell me:
   1. How should I organize the project files? (entry point, routes, types, middleware, seed data)
   2. What middleware do I need? (CORS, JSON parsing, error handling)
   3. Should I use a separate routes file or inline all routes in the entry point?
   4. Any other decisions I should make before I start coding?

   Use Plan Mode so I can review your approach before making any changes.
   ```

0. **Review Claude's architectural proposal.** Claude will respond with its plan in Plan Mode. You'll review it to ensure it matches your vision before any files change.

   Claude should suggest:
   - Separate files for routes, middleware, types, and seed data
   - CORS and express.json() middleware setup
   - Routes in a separate file (not inline)
   - Error handler as Express middleware
   - Port configuration via environment variables

   > Read the proposal. Does it make sense? If yes, proceed. If you want to refine, ask a follow-up question and iterate.

0. **Accept or refine Claude's plan.** After approving the architecture, we move to building the actual server entry point.

   Type to accept the plan or refine if needed.

0. **Scaffold the server entry point.** We ask Claude to build it based on the approved architecture. The detailed prompt ensures consistent, predictable output.

   Paste this scaffolding prompt:

   ```
   Now scaffold the server entry point (src/server.ts) based on the architecture we just approved.

   **Requirements:**
   - Use Express.js with TypeScript
   - Set up CORS middleware
   - Set up express.json() middleware for request body parsing
   - Add a GET /health endpoint that returns { "status": "ok" }
   - Import and use the error handler from src/middleware/errorHandler.ts
   - Import the services router from src/routes/services.ts (we'll build this in the next lab)
   - Start the server on PORT (default 3000, configurable via process.env.PORT)
   - Log "Server running on http://localhost:${PORT}" when it starts

   **File structure (confirm it matches what we approved):**
   - Entry point: src/server.ts
   - Routes: src/routes/services.ts (import it, even though it doesn't exist yet—we'll build it next)
   - Error handler: src/middleware/errorHandler.ts (already exists)
   - Types: src/types/index.ts (already exists with Service interface)
   - Seed data: src/db/seed.ts (already exists)

   **Code style:**
   - Use ES6 modules (import/export)
   - Use strict TypeScript (as configured in tsconfig.json)
   - Keep the entry point focused: just middleware setup, route registration, and startup

   **Constraints:**
   - Don't modify any other files
   - Don't create a new routes file; just import from src/routes/services.ts
   - The error handler already exists in src/middleware/errorHandler.ts; import it
   - Keep the entry point short and focused (~30 lines max)
   ```

0. **Review Claude's generated server entry point.** Claude shows you the diff. You'll review it carefully to ensure it matches your requirements.

   The diff should show:
   - Express app creation
   - CORS and JSON middleware setup
   - Health endpoint
   - Services router import
   - Error handler registration
   - Server startup on port 3000

   > If the diff looks correct, accept it. If not, reject and refine.

0. **Verify the file was created and run the server.** We check if it starts successfully.

    `student@bchd:~/opsdeck$` `npm run dev`

   > If successful, you'll see:

   ```
   Server running on http://localhost:3000
   ```

   > If it fails, skip to the troubleshooting step below.

0. **Test the server with a health endpoint request.** We make a request to verify it's working correctly.

   In a new terminal:

    `student@bchd:~/opsdeck$` `curl http://localhost:3000/health`

   > Expected response:

   ```json
   {"status":"ok"}
   ```

   > If this works, the server is running correctly. If not, see the troubleshooting steps below.

0. **Troubleshoot if needed.** If the server doesn't start, diagnose the error and ask Claude for a targeted fix. Common errors and their solutions:

   **Error: "Cannot find module 'src/routes/services.ts'"**
   
   > Ask Claude:
   ```
   The server can't start because src/routes/services.ts doesn't exist yet. 
   Create a placeholder routes file that just exports an empty router so the server can start:

     import { Router } from "express";
     export const servicesRouter = Router();

   This lets the server start while we build the full routes in Lab 5.
   ```

   **Error: "Cannot find name 'Router'" or "Cannot find module '@types/express'"**
   
   > Ask Claude:
   ```
   I'm getting a TypeScript error about Router. Check and fix:
   - Make sure you're importing { Router } from "express" in src/server.ts
   - Verify @types/express is in package.json
   If missing, I'll run: npm install --save-dev @types/express
   ```

   **Error: "Port 3000 is already in use"**
   
   > Either kill the existing process or run on a different port:
    `student@bchd:~/opsdeck$` `PORT=3001 npm run dev`

   **Error: "Cannot read property 'listen' of undefined"**
   
   > Ask Claude:
   ```
   The app is undefined. Check src/server.ts:
   - Make sure you import express: import express from "express"
   - Make sure you create the app: const app = express()
   - Make sure you call app.listen() at the end
   ```

0. **Keep the server running.** We'll proceed to the next lab with the placeholder routes file. This lets the server start while we build the full routes in Lab 05.

   Keep the server running. In the next lab, you'll build the full routes file.

0. **END CHALLENGE: Enhance the server entry point.** You'll practice refining it for a real-world use case.

   The server is running, but add one enhancement:
   - Add a startup timestamp to the console log
   - Add a request logger middleware (you learned this in Lab 02)
   - Add a new endpoint GET /info that returns { "name": "OpsDeck", "version": "1.0.0" }

   Write a detailed prompt that specifies:
   - The exact file to modify (src/server.ts)
   - The current state (how the code looks now)
   - The exact change you want (where to add it, what it should do)
   - An example of the expected output

   Paste it into Claude Code, accept the changes, run the server again, and verify your enhancement works.

## Conclusion

You've executed the complete backend scaffolding process:

1. **Proposed architecture** in Plan Mode (reviewed before any changes)
2. **Scaffolded the server** entry point with proper middleware setup
3. **Diagnosed and fixed** startup errors (if any occurred)
4. **Tested the server** with a health endpoint

The server is now running and ready for routes. In Lab 05, you'll build the 4 API endpoints (GET, POST, PATCH, DELETE /services) using the same detailed prompt approach.

## Challenges

**Bronze:** Add one middleware to the server entry point following the lab's style. Document:
1. Why the middleware is needed
2. Where it should be placed
3. What output it produces
4. Write the detailed prompt for Claude
5. Run the server and verify it works

**Silver:** Compare two architectures:
1. Everything inline in src/server.ts (routes, middleware, error handling)
2. Everything modular in separate files (current approach)

Write a short reflection on the pros/cons of each. Which is better for this course? Why?

**Gold:** Make the server configurable. Write a detailed prompt that:
- Reads environment variables for PORT, HOSTNAME, LOG_LEVEL
- Creates a simple config module at src/config.ts
- Uses the config in src/server.ts
- Test it by running: `PORT=3001 LOG_LEVEL=debug npm run dev`

## Resources

- [Express.js Official Docs](https://expressjs.com/)
- [Express Middleware Guide](https://expressjs.com/en/guide/using-middleware.html)
- Lab 04 Detailed Prompts: See "The Prompt to Paste Into Claude Code" section above
- OpsDeck Specification: See `../reference/starter-repo-structure.md`
- Error Handler Reference: See `src/middleware/errorHandler.ts` in the starter repo
