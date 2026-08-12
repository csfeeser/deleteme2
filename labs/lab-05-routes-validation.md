# Lab 05: Routes and Validation

## Lab Objective

**Build 4 REST API endpoints (GET, POST, PATCH, DELETE) with full input validation; learn test-driven debugging by running tests, parsing failures, and asking for targeted fixes.**

This lab teaches the core backend skill: building reliable APIs with proper validation. You'll use a detailed prompt to create all 4 endpoints in one request, then run tests to verify correctness. When tests fail, you'll parse the failure messages and craft targeted fix requests—this is the "test-driven debugging" workflow you'll use throughout professional development.

After this lab, you will be able to:

- Build API routes from detailed prompts that specify exact behavior
- Implement input validation (required fields, type checking, ranges)
- Run Jest tests and parse test output to understand failures
- Use test failure messages to craft targeted fix requests
- Iterate: test → diagnose → fix → re-test until all tests pass
- Understand why reviewing test failures (not guessing) is essential

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-04 (Express server scaffolded and running)
- Understanding of REST API methods (GET, POST, PATCH, DELETE)
- Basic Jest test output reading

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

   **Database:** Import { services } from "../db/seed.js" (the in-memory array is pre-loaded).

   **Type definitions:** Import { Service } from "../types/index.js" (the interface is pre-defined).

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

0. **Run the test suite.** We see which tests pass and which fail. Test output tells us exactly what needs to be fixed.

   In a terminal (server still running in another terminal):

    `student@bchd:~/opsdeck$` `npm test`

   > You'll see output like:

   ```
   PASS  src/__tests__/routes.test.ts
     Services API
       ✓ GET /services returns list of services (15ms)
       ✗ POST /services creates a new service
       ✗ POST /services rejects invalid data
       ✗ PATCH /services/:id updates a service
       ...
   ```

0. **Read the first failing test carefully.** The error message tells us exactly what went wrong (expected vs. actual).

   Look for the test that failed first. Read the error message. It should tell you:
   - What the test expected
   - What actually happened
   - Where the assertion failed

   > Example error:
   ```
   Expected status 201, received 400
   Expected response { service: {...} }, received { error: "..." }
   ```

0. **Ask Claude for a targeted fix.** We use the exact test failure message for a targeted fix, which is more efficient than guessing.

   Copy the exact test failure. Paste it into Claude with a fix request:

   ```
   The POST /services test is failing:
   
   Expected status 201, received 400
   Expected response: { service: {...} }
   
   The test is sending valid data: { name: "test", status: "healthy", uptime: 99 }
   
   Check src/routes/services.ts POST handler:
   - Verify validation logic is correct
   - Verify the 201 status is returned on success
   - Verify the response format is { service: ... }
   
   Debug and fix the issue.
   ```

0. **Accept Claude's fix and re-run tests.** Claude reviews the routes, identifies the bug, and proposes a fix.

   Accept the fix, then:

    `student@bchd:~/opsdeck$` `npm test`

   > Did the previous failure pass now? Did any new failures appear (regression)?

0. **Iterate through all failing tests.** We continue with the test → diagnose → fix → re-test workflow until all tests pass.

   Repeat steps 6-8 for each failing test:
   1. Run `npm test` and identify the first failing test
   2. Read the exact failure message
   3. Ask Claude to fix using the exact error output
   4. Accept the fix
   5. Re-run tests
   6. Check for regressions (did fixing one test break another?)

0. **Document the final state.** All tests should pass when the routes are fully implemented.

   Final test output should show:

   ```
   PASS  src/__tests__/routes.test.ts
     Services API
       ✓ GET /services returns list of services
       ✓ GET /services filters by name
       ✓ GET /services filters by status
       ✓ POST /services creates a new service
       ✓ POST /services rejects invalid name
       ✓ POST /services rejects invalid status
       ✓ POST /services rejects invalid uptime
       ✓ PATCH /services/:id updates a service
       ✓ PATCH /services/:id returns 404 for missing service
       ✓ DELETE /services/:id deletes a service
       ✓ DELETE /services/:id returns 404 for missing service

   Tests: 11 passed, 11 total
   ```

0. **END CHALLENGE: Build a new endpoint from scratch.** You'll practice building a GET /services/:id endpoint.

   Add a new endpoint: GET /services/:id (fetch a single service by id)
   - Response: { service: Service } with HTTP status 200
   - Return 404 if service not found
   - Validation: :id is required (already enforced by Express routing)

   Write a detailed prompt that:
   - Shows the current route file structure
   - Specifies the exact endpoint behavior
   - Includes expected response format and status codes
   - Specifies error handling (404 for missing)

   Paste into Claude, accept the changes, run tests, and verify the new endpoint works and doesn't break existing tests.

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
- [Jest Test Output Guide](https://jestjs.io/docs/en/getting-started)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
- Reference Routes: See `../reference/reference-repo/src/routes/services.ts`
