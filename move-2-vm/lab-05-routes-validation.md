# Lab 05: Routes and Validation

## Lab Objective

**Build 4 REST API endpoints (GET, POST, PATCH, DELETE) with full input validation; learn test-driven debugging by running tests, parsing failures, and asking for targeted fixes.**

This lab teaches the core backend skill: building reliable APIs with proper validation. You'll use a detailed prompt to create all 4 endpoints in one request, then run tests to verify correctness. When tests fail, you'll parse the failure messages and craft targeted fix requests—this is the "test-driven debugging" workflow you'll use throughout professional development.

> **Note on test framework:** OpsDeck uses Node's built-in test runner (`node --test` / `node:test`), not Jest. The workflow (run tests, read failures, fix, re-run) is identical to Jest's — only the output formatting differs.

After this lab, you will be able to:

- Build API routes from detailed prompts that specify exact behavior
- Implement input validation (required fields, type checking, ranges)
- Run tests and parse test output to understand failures
- Use test failure messages to craft targeted fix requests
- Iterate: test → diagnose → fix → re-test until all tests pass
- Understand why reviewing test failures (not guessing) is essential

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-04 (Express server scaffolded and running)
- Understanding of REST API methods (GET, POST, PATCH, DELETE)
- Basic familiarity with reading automated test output (pass/fail counts, assertion messages)

## Procedure

1. **Change to the project directory.** We're in the opsdeck folder. The server from Lab 04 is running or at least set up.

    `student@bchd:~$` `cd opsdeck`

0. **Start Claude Code.** We ask it to build all 4 endpoints for the /services resource. This detailed prompt ensures consistent, complete output.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a detailed routes prompt.** We specify every endpoint, its behavior, validation rules, and response format. This removes ambiguity.

   Paste this prompt (adjust as needed based on your project's CLAUDE.md):

   ```
   Build the services routes in src/routes/services.ts with all 4 endpoints below.
   Use Express.js and TypeScript. Import Router from "express".

   **Endpoints:**

   1. GET /services (list all services with optional search/filter)
      - Query params: ?search=<string> (filter by name), ?status=<healthy|degraded|down>
      - Response: { services: Service[], total: number }
      - HTTP status: 200
      - No validation (query params are optional)

   2. POST /services (create a new service)
      - Body: { name: string, status: "healthy"|"degraded"|"down", uptime: number, description?: string }
      - Response: { service: Service }
      - HTTP status: 201
      - Validation: name required (non-empty string), status required, uptime required (0-100 number)

   3. PATCH /services/:id (update an existing service)
      - Body: { name?: string, status?: "healthy"|"degraded"|"down", uptime?: number, description?: string }
      - Response: { service: Service }
      - HTTP status: 200
      - Validation: if provided, all fields must be valid types
      - Return 404 if service with :id not found

   4. DELETE /services/:id (delete a service)
      - Response: { message: "Deleted" }
      - HTTP status: 200
      - Return 404 if service with :id not found

   **Error responses:** All endpoints return { error: string, status: <number> } on validation failure.

   **Database:** Import { services } from "../db/seed" (the in-memory array is pre-loaded).

   **Type definitions:** Import { Service } from "../types/index" (the interface is pre-defined).

   **Code style:**
   - Use ES6 modules (import/export)
   - Export the router as: export const servicesRouter = Router();
   - Use strong TypeScript types for request/response
   - Keep validation simple (inline, not middleware)
   ```

0. **Review Claude's generated endpoints.** Claude generates all 4 endpoints based on your detailed specification. You'll review the diff carefully.

   The diff should show:
   - Router created and exported
   - All 4 endpoints implemented
   - Validation for required fields
   - Proper HTTP status codes
   - Error handling with the correct response format

   > Accept if it looks correct. Reject and refine if something is missing or wrong.
   >
   > **You may see no diff at all.** src/routes/services.ts already ships fully implemented in the starter repo (it's the reference solution Labs 2–3 already ran against). If Claude reports the file already satisfies your spec and proposes no changes, that's a *correct* outcome — it confirms your prompt was precise enough to match working code, not a sign the lab is broken. You'll still see the debugging workflow for real in the next steps.

0. **Fix the test tooling before running tests.** The starter repo's `test` script and its shipped test file both have bugs that block this lab, independent of anything in your routes code:
   - `package.json`'s `test` script runs `node --test src/__tests__/*.test.ts` directly, which hits the same `.js`/`.ts` module resolution error as `npm run dev` did in Lab 02 (see that lab's fix). Change it to use `tsx`:

     ```json
     "test": "tsx --test src/__tests__/*.test.ts",
     ```

   - The shipped `src/__tests__/routes.test.ts` is a non-functional placeholder: its first test opens a `Promise` that never calls `resolve`/`reject` (it will hang until timeout), and the rest are stub assertions (`assert.strictEqual(true, true, ...)`) that can never fail. There's nothing here to actually debug. Replace the whole file with the working test suite below — it makes real HTTP requests against the router on an ephemeral port and asserts on real status codes and response bodies:

     ```typescript
     import { test, before, after, beforeEach } from "node:test";
     import * as assert from "node:assert";
     import type { AddressInfo } from "node:net";
     import express from "express";
     import { servicesRouter } from "../routes/services.js";
     import { resetServices } from "../db/seed.js";

     let server: ReturnType<ReturnType<typeof express>["listen"]>;
     let baseUrl: string;

     function makeApp() {
       const app = express();
       app.use(express.json());
       app.use("/services", servicesRouter);
       return app;
     }

     before(async () => {
       server = makeApp().listen(0);
       await new Promise<void>((resolve) => server.once("listening", resolve));
       const { port } = server.address() as AddressInfo;
       baseUrl = `http://localhost:${port}`;
     });

     after(() => {
       server.close();
     });

     beforeEach(() => {
       resetServices();
     });

     test("GET /services returns list of services", async () => {
       const res = await fetch(`${baseUrl}/services`);
       const body = await res.json();
       assert.strictEqual(res.status, 200);
       assert.strictEqual(body.total, 8);
       assert.ok(Array.isArray(body.services));
     });

     test("GET /services filters by name", async () => {
       const res = await fetch(`${baseUrl}/services?search=gateway`);
       const body = await res.json();
       assert.strictEqual(res.status, 200);
       assert.ok(body.services.length > 0);
       assert.ok(body.services.every((s: any) => s.name.toLowerCase().includes("gateway")));
     });

     test("GET /services filters by status", async () => {
       const res = await fetch(`${baseUrl}/services?status=down`);
       const body = await res.json();
       assert.strictEqual(res.status, 200);
       assert.ok(body.services.length > 0);
       assert.ok(body.services.every((s: any) => s.status === "down"));
     });

     test("POST /services creates a new service", async () => {
       const res = await fetch(`${baseUrl}/services`, {
         method: "POST",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ name: "test-svc", status: "healthy", uptime: 99 }),
       });
       const body = await res.json();
       assert.strictEqual(res.status, 201);
       assert.strictEqual(body.service.name, "test-svc");
     });

     test("POST /services rejects invalid name", async () => {
       const res = await fetch(`${baseUrl}/services`, {
         method: "POST",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ status: "healthy", uptime: 99 }),
       });
       assert.strictEqual(res.status, 400);
     });

     test("POST /services rejects invalid status", async () => {
       const res = await fetch(`${baseUrl}/services`, {
         method: "POST",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ name: "x", status: "bogus", uptime: 99 }),
       });
       assert.strictEqual(res.status, 400);
     });

     test("POST /services rejects invalid uptime", async () => {
       const res = await fetch(`${baseUrl}/services`, {
         method: "POST",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ name: "x", status: "healthy", uptime: 150 }),
       });
       assert.strictEqual(res.status, 400);
     });

     test("PATCH /services/:id updates a service", async () => {
       const res = await fetch(`${baseUrl}/services/svc-001`, {
         method: "PATCH",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ status: "degraded" }),
       });
       const body = await res.json();
       assert.strictEqual(res.status, 200);
       assert.strictEqual(body.service.status, "degraded");
     });

     test("PATCH /services/:id returns 404 for missing service", async () => {
       const res = await fetch(`${baseUrl}/services/does-not-exist`, {
         method: "PATCH",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify({ status: "degraded" }),
       });
       assert.strictEqual(res.status, 404);
     });

     test("DELETE /services/:id deletes a service", async () => {
       const res = await fetch(`${baseUrl}/services/svc-001`, { method: "DELETE" });
       assert.strictEqual(res.status, 200);
     });

     test("DELETE /services/:id returns 404 for missing service", async () => {
       const res = await fetch(`${baseUrl}/services/does-not-exist`, { method: "DELETE" });
       assert.strictEqual(res.status, 404);
     });
     ```

0. **Run the test suite.** We see which tests pass and which fail. Test output tells us exactly what needs to be fixed.

   In a terminal (server still running in another terminal):

    `student@bchd:~/opsdeck$` `npm test`

   > With the tooling fixed and the reference routes already in place, you should see all 11 tests pass immediately (Node's test runner, not Jest, formats output like this):

   ```
   ✔ GET /services returns list of services (204ms)
   ✔ GET /services filters by name (17ms)
   ✔ GET /services filters by status (19ms)
   ✔ POST /services creates a new service (146ms)
   ✔ POST /services rejects invalid name (34ms)
   ✔ POST /services rejects invalid status (6ms)
   ✔ POST /services rejects invalid uptime (6ms)
   ✔ PATCH /services/:id updates a service (6ms)
   ✔ PATCH /services/:id returns 404 for missing service (7ms)
   ✔ DELETE /services/:id deletes a service (9ms)
   ✔ DELETE /services/:id returns 404 for missing service (4ms)
   ℹ tests 11
   ℹ pass 11
   ℹ fail 0
   ```

   > If you do see a failure here (for example, because you asked Claude to change something in Step 3 and it drifted from the spec), read the assertion message — it names the test, the expected value, and the actual value — and move on to the next step to fix it. If everything already passes, skip to the next step, where we build something that genuinely doesn't exist yet and watch a real failure happen.

0. **Build a new endpoint test-first and watch it fail.** All 4 required endpoints already exist and pass — but `GET /services/:id` (fetch a single service) was never part of the spec, so it's a real gap. We'll add a test for it *before* the implementation exists, so you see an authentic failure instead of a scripted one.

   Add these two tests to the bottom of `src/__tests__/routes.test.ts`, before the final closing of the file:

   ```typescript
   test("GET /services/:id returns a single service", async () => {
     const res = await fetch(`${baseUrl}/services/svc-001`);
     const body = await res.json();
     assert.strictEqual(res.status, 200);
     assert.strictEqual(body.service.id, "svc-001");
   });

   test("GET /services/:id returns 404 for missing service", async () => {
     const res = await fetch(`${baseUrl}/services/does-not-exist`);
     assert.strictEqual(res.status, 404);
   });
   ```

   Run `npm test` again. The first new test fails — not with a clean assertion mismatch, but with a JSON parse error, because Express returns its default HTML "Cannot GET /services/svc-001" page for any route that isn't registered. That itself is diagnostic information: the failure tells you the route doesn't exist at all yet, not just that it returns the wrong status.

0. **Read the failure carefully, then ask Claude for a targeted fix.** This is the real test-driven debugging loop: use the exact failure to scope the request.

   ```
   The GET /services/:id test is failing — fetch().json() throws because the server
   returns Express's default HTML 404 page ("Cannot GET /services/svc-001") instead of JSON.
   
   Add a GET /services/:id endpoint to src/routes/services.ts:
   - Response: { service: Service } with HTTP status 200
   - Return 404 with { error: "Service not found" } if no service matches :id
   - Follow the same style as the existing PATCH and DELETE handlers (find by id, 404 if missing)
   
   Don't change any other endpoint.
   ```

0. **Accept Claude's fix and re-run tests.** Claude implements the endpoint and proposes a diff touching only `src/routes/services.ts`.

   Accept the fix, then:

    `student@bchd:~/opsdeck$` `npm test`

   > Both new tests should now pass, and all 11 original tests should still pass (no regressions). Final state: 13 passed, 13 total.

## Conclusion

You've built a complete REST API with 4 endpoints and full input validation. More importantly, you've learned the test-driven debugging workflow: test → diagnose → fix → verify. This workflow is how professional engineers ensure quality; it beats trial-and-error every time.

In Lab 06, you'll expand the test suite to ensure complete coverage of all happy paths and error cases.

## Challenges

**Bronze:** Add one new field to the Service object (e.g., "owner": string). Update the seed data and write a prompt to add this field to the routes. Run tests to ensure nothing broke.

**Silver:** You're given a failing test. Parse the error message and write a fix request that references the exact assertion failure. Document your diagnostic process.

**Gold:** Write a detailed prompt to refactor validation into a shared helper function. All routes should use this helper for consistent validation. Run tests to verify all endpoints still work correctly.

## Resources

- [Express Routing Documentation](https://expressjs.com/en/guide/routing.html)
- [Input Validation Best Practices](https://owasp.org/www-community/attacks/injection)
- [Node.js Test Runner Guide](https://nodejs.org/api/test.html)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
- Reference Routes: See `../reference/reference-repo/src/routes/services.ts`
