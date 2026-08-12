# Backend Scaffolding — Set Up and Entry Point

## Lab Objective

**Set up a new Node.js/TypeScript project, then build the Express server entry point.**

You'll create a fresh project directory, initialize dependencies, and scaffold the server with basic middleware. This lab teaches you to start with a clean slate and build incrementally. You'll also learn how Plan Mode helps you think through architecture before writing code.

After this lab, you will be able to:

- Initialize a Node.js project with TypeScript
- Set up Express.js with standard middleware (CORS, JSON parsing)
- Scaffold a server entry point with middleware and routing
- Run and test a basic Express server
- Diagnose and fix common startup errors

## Prerequisites

Before starting, make sure you have:
- Node.js and npm installed (check with `node --version` and `npm --version`)
- A terminal open and ready
- Claude Code installed

## Procedure

1. **Create a new project directory.** We'll set up the project and build the server entry point from scratch in this fresh folder.

    `student@bchd:~$` `mkdir myopsdeck && cd myopsdeck`

0. **Initialize the project.** We create a package.json and set up git.

    `student@bchd:~/myopsdeck$` `npm init -y`

    `student@bchd:~/myopsdeck$` `git init`

0. **Install dependencies.** We add Express and TypeScript, which we'll need for the server.

    `student@bchd:~/myopsdeck$` `npm install express cors`

    `student@bchd:~/myopsdeck$` `npm install --save-dev typescript @types/node @types/express`

0. **Initialize TypeScript configuration.** We create a tsconfig.json so the project knows how to compile TypeScript.

    `student@bchd:~/myopsdeck$` `npx tsc --init`

0. **Create the source directory structure.** We set up folders for our code.

    `student@bchd:~/myopsdeck$` `mkdir -p src/middleware src/routes src/types src/db`

0. **Start Claude Code.** We'll use Claude to help us build the server architecture and entry point.

    `student@bchd:~/myopsdeck$` `claude`

0. **Enter Plan Mode.** We'll think through the architecture before writing code.

    `Prompt:` `/plan`

0. **Plan the server entry point only.** Paste this into Plan Mode — this is very specific to avoid planning beyond Lab 04:

   ```
   I'm building OpsDeck, a service monitoring dashboard backend. I'm ONLY setting up the server entry point (src/server.ts). I'm NOT planning routes, seed data, or other files yet — those come in later.

   For src/server.ts specifically, here's my plan:
   - Import Express.js
   - Create an Express app
   - Set up CORS middleware (app.use(cors()))
   - Set up JSON parsing middleware (app.use(express.json()))
   - Add a GET /health endpoint that returns { "status": "ok" }
   - Import and use an error handler from src/middleware/errorHandler.ts
   - Import and mount the services router from src/routes/services.ts
   - Start the server on port 3000 (or use process.env.PORT)
   - Log "Server running on http://localhost:3000" when it starts

   Does this approach for the server entry point make sense? Any issues with this plan before I start coding?
   ```

    Review Claude's response. It should just confirm the plan without suggesting major changes.

0. **Build the server entry point.** Paste this prompt to have Claude create src/server.ts based on the plan:

    ```
    Now build src/server.ts based on the plan we just approved.

    **Exact requirements:**
    - Import Express from "express"
    - Import CORS from "cors"
    - Import errorHandler from "./middleware/errorHandler.js"
    - Import servicesRouter from "./routes/services.js"
    - Create an Express app
    - Apply CORS middleware
    - Apply JSON parsing middleware
    - Add GET /health endpoint returning { "status": "ok" }
    - Mount the services router at /services
    - Register the error handler middleware
    - Listen on port 3000 (or process.env.PORT)
    - Log "Server running on http://localhost:3000" when it starts
    - Use ES6 modules (import/export)
    - Keep it around 30 lines
    ```

    Review the code. If it looks right, accept it. Claude will create src/server.ts, src/routes/services.ts, and src/middleware/errorHandler.ts automatically.

0. **Update package.json.** Replace the entire contents of package.json with this:

    ```json
    {
      "name": "myopsdeck",
      "version": "1.0.0",
      "description": "",
      "main": "index.js",
      "scripts": {
        "dev": "tsx watch src/server.ts",
        "build": "tsc",
        "test": "echo \"Error: no test specified\" && exit 1"
      },
      "keywords": [],
      "author": "",
      "license": "ISC",
      "type": "module",
      "dependencies": {
        "cors": "^2.8.6",
        "express": "^5.2.1"
      },
      "devDependencies": {
        "@types/cors": "^2.8.19",
        "@types/express": "^5.0.6",
        "@types/node": "^26.2.0",
        "tsx": "^4.23.12",
        "typescript": "^7.0.2"
      }
    }
    ```

0. **Run the server.** Test that everything starts correctly.

    `student@bchd:~/myopsdeck$` `npm run dev`

    You should see:
    ```
    Server running on http://localhost:3000
    ```

0. **Test the health endpoint.** In another terminal, make a request to verify it works.

    `student@bchd:~/myopsdeck$` `curl http://localhost:3000/health`

    Expected response:
    ```json
    {"status":"ok"}
    ```

    If you see that, the server is running!

0. **Troubleshoot if needed.** Common issues:

   **Error: "Cannot find module 'express'"**
   > You skipped the npm install step. Run: `npm install express cors @types/express`

   **Error: "Cannot find module 'src/routes/services.ts'"**
   > Claude should have created this file automatically. If it's missing, create it manually with: `import { Router } from "express"; export const servicesRouter = Router();`

   **Error: "Port 3000 is already in use"**
   > Use a different port: `PORT=3001 npm run dev`

   **Error: "tsconfig.json not found"**
   > Run: `npx tsc --init` to create it.

0. **Close everything out.** Before moving to the next step, cleanly shut down what you've opened:

   In the terminal running the server (where you ran `npm run dev`):
   
   `Ctrl+C` to stop the server

   In Claude Code:

   `Prompt:` `/exit`

   Close any extra terminal windows you opened for testing.

## Challenges

1. **Before you start:** Commit your work so you can roll back if needed:

    `student@bchd:~/myopsdeck$` `git add -A && git commit -m "Lab complete: working server with health endpoint"`

2. If you mess up a challenge, roll back to this point with:

    `student@bchd:~/myopsdeck$` `git reset --hard HEAD`

**Bronze:** Add a startup timestamp. Modify the server to log the current date/time when it starts (e.g., "Server running on http://localhost:3000 at 2025-01-15T10:30:00Z").

**Silver:** Create the types and seed data files. Without Claude's help, manually create:
- src/types/index.ts with a Service interface: `id: string, name: string, status: "healthy" | "degraded" | "down", uptime: number, lastCheck: Date, description?: string`
- src/db/seed.ts with an array of 8 sample services (realistic service names: API Gateway, Database, Cache, Auth Service, etc.)

**Gold:** Set up the database file with functions. Build:
- A services array that starts with 8 seed entries
- A resetServices() function that resets the array back to seed data
- Export both so routes can import and use them (in another lab)

## Conclusion

You've built a working Express server from scratch with:
- A clean project structure (separate folders for routes, middleware, types)
- Proper middleware setup (CORS, JSON parsing, error handling)
- A health check endpoint
- Placeholder files ready for the next steps

In another lab, you'll build the actual service routes (GET, POST, PATCH, DELETE). The server structure is ready.

## Resources

- [Express.js Docs](https://expressjs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Node.js ES Modules](https://nodejs.org/api/esm.html)
