# Lab 06: Testing and Debugging

## Lab Objective

**Generate a comprehensive test suite; run tests and parse output; fix failing tests using targeted prompts; understand why test-first development scales better than manual checking.**

This lab reinforces the test-driven development workflow. You'll ask Claude to generate tests covering happy paths, validation failures, error cases, and edge cases. When tests fail, you'll read the errors carefully, ask for targeted fixes, and re-run to verify no regressions. By the end, all tests pass and you have comprehensive coverage.

After this lab, you will be able to:

- Ask Claude to generate comprehensive test suites from a detailed specification
- Parse test output to identify failures and understand what went wrong
- Write targeted fix requests using exact test failure messages
- Understand test coverage and edge cases
- Recognize that tests aren't overhead; they're the safety net that allows confident refactoring
- Recognize that a failing test means *something* is wrong, but not always the code under test — sometimes the test's own expectation is the bug

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-05 (backend complete with all 5 endpoints, including GET /services/:id from Lab 05)
- Understanding of test assertions and test output (Node's built-in test runner — see Lab 05)
- Routes from Lab 05 fully working, with `npm test` passing

## Procedure

1. **Verify Lab 05 tests pass before proceeding.** We need to confirm that the backend is working correctly before adding more tests.

    `student@bchd:~/opsdeck$` `npm test`

   > You should see output like:
   > ```
   > ✔ GET /services returns list of services
   > ✔ GET /services filters by name
   > ...
   > ℹ tests 13
   > ℹ pass 13
   > ℹ fail 0
   > ```
   > 
   > If any tests fail here, **stop and debug Lab 05 before proceeding**. Lab 06+ depends on Lab 05's routes being correct. A failure now means something broke in an earlier lab, not that Lab 06 is broken.

0. **Change to the project directory.** We're in the opsdeck folder. The routes from Lab 05 are complete and functional.

    `student@bchd:~$` `cd opsdeck`

0. **Start Claude Code.** We ask it to generate a comprehensive test suite for all 4 endpoints. The detailed specification ensures complete coverage.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a detailed test specification.** We specify coverage for happy paths, validation failures, error cases, and edge cases.

   Paste this prompt:

   ```
   Generate additional test coverage for src/routes/services.ts, appended to the existing
   src/__tests__/routes.test.ts. Use Node's built-in test runner (node:test, node:assert)
   and the global fetch() against the real Express instance, following the exact pattern
   already established in that file (before()/after() start a real server on an ephemeral
   port; beforeEach() calls resetServices()). Don't rewrite or remove any existing tests.

   **Test coverage required (beyond what's already in the file):**

   **GET /services:**
   - Both filters together (search + status): returns only services matching both
   - Empty list after deleting all matching services: returns empty array with total=0

   **POST /services:**
   - Missing required field (status only, name present): returns 400
   - Invalid uptime (negative): returns 400

   **PATCH /services/:id:**
   - Invalid status: returns 400
   - Invalid uptime: returns 400
   - Partial update: only specified fields change, others stay the same

   **DELETE /services/:id:**
   - Verify service is actually gone: GET /services/:id after DELETE returns 404

   Append these as new test() blocks. Generate complete, runnable code.
   ```

0. **Review Claude's generated test suite.** Claude generates the new tests appended to the existing file. You'll review the diff to ensure it covers all the cases you specified.

   The output should include:
   - New tests covering each item above
   - Correct HTTP methods, bodies, and expected status codes
   - Assertions on both status code and response body shape
   - Existing tests left untouched

   > Accept if complete. Refine if missing important cases.

0. **Run the tests.** Most (possibly all) will pass immediately — the routes were already built and validated in Labs 04–05. That's a legitimate outcome, not a sign the lab is broken.

    `student@bchd:~/opsdeck$` `npm test`

   > Read the output carefully:
   > - Which tests pass?
   > - Which tests fail (if any)?
   > - What's the pattern (validation tests? status codes? response format?)

0. **If a test fails, don't assume the route is wrong — check the test's own logic first.** This is the trap in this lab: a red test proves *something* is inconsistent, but the bug can be in the test's assumptions, not the code it's testing.

   For example, a generated test for the combined search+status filter might assert an exact count like this:

   ```
   ✖ GET /services filters by search and status together
     AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
     2 !== 1
   ```

   Before writing a fix request, open `src/routes/services.ts` and check what the search filter actually does — in this repo, `search` matches against **both** `name` and `description` (see the `GET /services` handler). A test that only counted services whose *name* contained the search term would undercount, because services matching via `description` alone also show up. The fix here is to correct the test's expectation, not the route.

   > If your generated test happens to pass on the first run, you won't see this — but keep the lesson in mind for the rest of the course: always check whether the failure is a real bug or a wrong assumption in the test before asking Claude to "fix" the code.

0. **Ask Claude for a targeted fix — but ask it to diagnose first, not just patch.** We reference the exact test failure, and explicitly ask Claude to determine which side (route or test) is actually wrong before changing anything.

   Paste into Claude (adapt the specifics to whatever failure you actually saw):

   ```
   The test "<exact test name>" is failing:

   <paste the exact assertion error>

   Before assuming the route is wrong, check src/routes/services.ts's relevant handler
   and the seed data in src/db/seed.ts to figure out whether the route is buggy or the
   test's expectation is wrong. Fix whichever one is actually incorrect, and explain
   which one it was.
   ```

0. **Accept Claude's fix and re-run tests.** Claude diagnoses the failure and fixes whichever side was actually wrong.

    `student@bchd:~/opsdeck$` `npm test`

   > Did the previous failure pass now? Did any new failures appear?

0. **Iterate through all failing tests.** We continue with the same workflow: identify → diagnose (route or test?) → fix → verify.

   For each failing test:
   1. Read the exact error message
   2. Check whether the route or the test's expectation is wrong
   3. Ask Claude to fix using that error message
   4. Accept the fix
   5. Re-run all tests (check for regressions)
   6. Move to the next failing test

   Continue until all tests pass.

0. **Verify the final state.** All tests should pass and there are no regressions.

   Final output should show every test with a ✔, and a summary block like:

   ```
   ℹ tests 21
   ℹ pass 21
   ℹ fail 0
   ```

   > Your exact test count will differ based on what you and Claude generated — what matters is `fail 0` and no test you expect to exist is missing.

0. **END CHALLENGE: Add new test cases and fix code to match them.** You'll practice adding edge case tests. Not all of these are guaranteed to fail — that's the point: you don't know until you test.

   Add 3 new test cases for edge cases not yet covered:
   1. One for an empty/whitespace-only string in a required field (e.g. `name: "   "`) — this is likely already handled correctly; use it to confirm existing validation rather than expecting a fix.
   2. One for a very long string (e.g., name with 1000 characters) — there's currently no length cap in the code, so decide for yourself what the *correct* behavior should be (accept it? reject it?), write the test to match your decision, then implement it if the current code doesn't match.
   3. One that fires several concurrent POSTs (e.g. `Promise.all([...])`) and asserts every returned `id` is unique. Service IDs are generated as `` `svc-${Date.now()}` `` (see src/routes/services.ts) — two requests arriving in the same millisecond can collide. This one may be flaky (it depends on timing), which is itself worth discussing: a test that only fails sometimes is a real category of bug, different from a deterministic one.

   Write the test code in src/__tests__/routes.test.ts, run the tests, and see what actually happens before assuming anything is broken. Then ask Claude to fix whichever route handlers need it to make your intended behavior pass.

## Conclusion

You've generated a comprehensive test suite and learned the test-driven debugging workflow at scale. You understand that tests aren't overhead; they're the foundation of maintainable code. Every time you run tests and they all pass, you have confidence that your code works correctly.

In Lab 07, you'll move to the frontend and build React components that consume the backend API you've just tested.

## Challenges

**Bronze:** Add one more test case for an existing endpoint. Follow the pattern of existing tests. Run the suite and verify it passes.

**Silver:** Identify a real bug in one of your routes by analyzing a test failure. Write the fix request, verify the fix, and document your diagnostic process.

**Gold:** Refactor your validation logic into a separate helper function. Write a test that verifies the helper function works correctly (unit test), then verify all existing tests still pass (integration tests).

## Resources

- [Node.js Test Runner Guide](https://nodejs.org/api/test.html)
- [Node.js Assert API](https://nodejs.org/api/assert.html)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
- Reference Test Suite: See `../reference/reference-repo/src/__tests__/routes.test.ts`
