# Lab 06: Testing and Debugging

## Lab Objective

**Generate a comprehensive test suite; run tests and parse output; fix failing tests using targeted prompts; understand why test-first development scales better than manual checking.**

This lab reinforces the test-driven development workflow. You'll ask Claude to generate tests covering happy paths, validation failures, error cases, and edge cases. When tests fail, you'll read the errors carefully, ask for targeted fixes, and re-run to verify no regressions. By the end, all tests pass and you have comprehensive coverage.

After this lab, you will be able to:

- Ask Claude to generate comprehensive test suites from a detailed specification
- Parse Jest test output to identify failures and understand what went wrong
- Write targeted fix requests using exact test failure messages
- Understand test coverage and edge cases
- Recognize that tests aren't overhead; they're the safety net that allows confident refactoring

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-05 (backend complete with all 4 endpoints)
- Understanding of Jest assertions and test output
- Routes from Lab 05 fully working

## Procedure

1. **Change to the project directory.** We're in the opsdeck folder. The routes from Lab 05 are complete and functional.

    `student@bchd:~$` `cd opsdeck`

0. **Start Claude Code.** We ask it to generate a comprehensive test suite for all 4 endpoints. The detailed specification ensures complete coverage.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a detailed test specification.** We specify coverage for happy paths, validation failures, error cases, and edge cases.

   Paste this prompt:

   ```
   Generate a comprehensive test suite for src/routes/services.ts in src/__tests__/routes.test.ts.
   Use Jest and supertest for HTTP testing.

   **Test coverage required:**

   **GET /services:**
   - Happy path: returns list of all 8 seed services
   - Filter by search: returns only services matching name
   - Filter by status: returns only services with that status
   - Both filters: returns services matching both search and status
   - Empty list (after deletion): returns empty array with total=0

   **POST /services:**
   - Happy path: creates service with valid data, returns 201
   - Missing required field (name): returns 400 with error message
   - Missing required field (status): returns 400
   - Missing required field (uptime): returns 400
   - Invalid status: returns 400
   - Invalid uptime (negative): returns 400
   - Invalid uptime (>100): returns 400
   - Response format: { service: {...} } (not bare Service object)

   **PATCH /services/:id:**
   - Happy path: updates service, returns 200
   - Service not found: returns 404
   - Invalid status: returns 400
   - Invalid uptime: returns 400
   - Partial update: only specified fields are updated
   - Response format: { service: {...} }

   **DELETE /services/:id:**
   - Happy path: deletes service, returns 200 with { message: "Deleted" }
   - Service not found: returns 404
   - Verify service is actually deleted (GET returns 404 after DELETE)

   **Test setup:**
   - Use supertest to make HTTP requests
   - Test against localhost:3000 (server running during tests)
   - Reset test data before each test (or use separate test data)
   - Use describe() for grouping, it() for individual tests

   **Import statements:**
   ```typescript
   import request from "supertest";
   import { services } from "../db/seed";
   ```

   Generate a complete, runnable test file.
   ```

0. **Review Claude's generated test suite.** Claude generates the test suite. You'll review the diff to ensure it covers all the cases you specified.

   The output should include:
   - Tests for all 4 endpoints
   - Happy path tests
   - Validation failure tests
   - Error case tests (404, 400)
   - Edge cases

   > Accept if complete. Refine if missing important cases.

0. **Run the tests.** Some will pass (the code works), some will likely fail (edge cases not yet handled).

    `student@bchd:~/opsdeck$` `npm test`

   > Read the output carefully:
   > - Which tests pass?
   > - Which tests fail?
   > - What's the pattern (validation tests? status codes? response format?)

0. **Identify the first failing test and read its error message.** The error message is your debugging guide.

   Look for the first failed test in the output. For example:

   ```
   ✗ POST /services rejects uptime > 100
     Expected status 400, received 201
   ```

   > This tells you: the test sent uptime=101 and expected a 400 error, but got 201 success (validation didn't work).

0. **Ask Claude for a targeted fix.** We reference the exact test failure for precise fixes.

   Paste into Claude:

   ```
   The test "POST /services rejects uptime > 100" is failing:
   Expected status 400, received 201
   
   The test is sending: { name: "test", status: "healthy", uptime: 101 }
   Expected: 400 response with error message
   Actual: 201 response (validation didn't reject it)
   
   Fix the validation in src/routes/services.ts POST handler to reject uptime values > 100.
   ```

0. **Accept Claude's fix and re-run tests.** Claude identifies the validation bug and fixes it.

    `student@bchd:~/opsdeck$` `npm test`

   > Did the previous failure pass now? Did any new failures appear?

0. **Iterate through all failing tests.** We continue with the same workflow: identify → diagnose → fix → verify.

   For each failing test:
   1. Read the exact error message
   2. Ask Claude to fix using that error message
   3. Accept the fix
   4. Re-run all tests (check for regressions)
   5. Move to the next failing test

   Continue until all tests pass.

0. **Verify the final state.** All tests should pass and there are no regressions.

   Final output should show:

   ```
   Tests: 20+ passed, 20+ total
   Test Suites: 1 passed, 1 total
   ```

0. **END CHALLENGE: Add new test cases and fix code to match them.** You'll practice adding edge case tests.

   Add 3 new test cases for edge cases not yet covered:
   1. One for an empty string in a required field
   2. One for a very long string (e.g., name with 1000 characters)
   3. One for a concurrent request (two POSTs to the same endpoint)

   Write the test code in src/__tests__/routes.test.ts, run the tests (they'll fail), then ask Claude to fix the route handlers to pass all tests.

## Conclusion

You've generated a comprehensive test suite and learned the test-driven debugging workflow at scale. You understand that tests aren't overhead; they're the foundation of maintainable code. Every time you run tests and they all pass, you have confidence that your code works correctly.

In Lab 07, you'll move to the frontend and build React components that consume the backend API you've just tested.

## Challenges

**Bronze:** Add one more test case for an existing endpoint. Follow the pattern of existing tests. Run the suite and verify it passes.

**Silver:** Identify a real bug in one of your routes by analyzing a test failure. Write the fix request, verify the fix, and document your diagnostic process.

**Gold:** Refactor your validation logic into a separate helper function. Write a test that verifies the helper function works correctly (unit test), then verify all existing tests still pass (integration tests).

## Resources

- [Jest Documentation](https://jestjs.io/)
- [Supertest for HTTP Testing](https://github.com/visionmedia/supertest)
- [Jest API Assertions](https://jestjs.io/docs/en/expect)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
- Reference Test Suite: See `../reference/reference-repo/src/__tests__/routes.test.ts`
