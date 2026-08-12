# The Core Workflow: Plan, Edit, Run, Observe

## Lab Objective

**Execute a complete Claude Code workflow by adding request logging to an Express server.**

Claude Code works by proposing changes, you reviewing them, accepting them, then running and observing the results. This lab walks you through that entire loop using a simple task: adding a logging middleware to the backend server. You'll learn the workflow by doing it, and you'll understand why reviewing changes before accepting them prevents bugs.

After this lab, you will be able to:

- Explain the Claude Code workflow: Plan → Review → Accept → Run → Observe
- Use Plan Mode to preview changes before they modify your files
- Review generated code diffs and decide whether to accept or reject them
- Run the server and verify that changes work as expected
- Refine your request if the initial output isn't quite what you wanted

## Prerequisites

Before starting this lab, make sure you have:
- Claude Code installed and authenticated
- Git installed and available in your terminal
- A text editor open and ready to edit files

## Procedure

1. **Clone the OpsDeck starter repository.** We will start with the OpsDeck starter repo, which contains the Express server, API routes, seed data, and everything we'll build on throughout this course.

    `student@bchd:~$` `git clone https://github.com/csfeeser/opsdeck.git`

    ```
    Cloning into 'opsdeck'...
    remote: Enumerating objects: 42, done.
    ...
    Receiving objects: 100% (42/42), done.
    ```

0. **Move into the repo directory.** We'll navigate into the cloned repo directory so Claude Code can work with the project files.

    `student@bchd:~$` `cd opsdeck`

0. **Install Node.js dependencies.** We verify that the project structure is in place and Node.js dependencies are installed, ensuring the server can run successfully.

    `student@bchd:~/opsdeck$` `npm install`

    ```
    up to date, audited 87 packages in 2s
    ```

    > If this is your first time in this repo, npm will install dependencies. If they're already installed, you'll see "up to date."

0. **Review the project structure.** Claude Code works from inside a project directory, and it's helpful to review what files exist before Claude makes changes.

    `student@bchd:~/opsdeck$` `ls -la src/`

    On Windows, use:

    `student@bchd:~/opsdeck$` `dir src`

    You should see:

    ```
    server.ts
    routes/
    db/
    middleware/
    types/
    ```

    > This tells you the backend structure. The `server.ts` file is where we'll add the logging middleware.

0. **Launch Claude Code in the project directory.** Claude Code needs to know where to work. Opening a Claude Code session in the project directory lets it see the file structure and make informed changes.

    `student@bchd:~/opsdeck$` `claude`

0. **Enter Plan Mode.** Plan Mode shows Claude's proposed approach *without* modifying files. This gives you a chance to review and approve (or reject) before anything changes. Activate it with the `/plan` command.

    `Prompt:` `/plan`

0. **Request logging middleware with Plan Mode.** We tell Claude exactly what we want and ask it to propose the change in Plan Mode first (before modifying any files). This is the safest approach for any change. Copy and paste the following prompt exactly into Claude Code:

    `Prompt:`

    ```
    I want to add simple request logging to the Express server in src/server.ts. 
    Before any changes, tell me your approach in Plan Mode.

    Add a middleware that logs the HTTP method and path of every incoming request 
    in the format: "[METHOD] path".

    Example output in the console when a request comes in:
      [GET] /services
      [POST] /services
      [DELETE] /services/svc-001

    Add the middleware to src/server.ts just after app.use(express.json()) 
    and before the routes. Use a simple inline middleware function, not an external module.

    Don't change any other files. Just add the middleware.
    ```

    > Press `enter` to send the prompt.

0. **Review Claude's proposed approach.** Plan Mode shows Claude's proposed approach *without* modifying files. This gives you a chance to review and approve (or reject) before anything changes. Claude will show you its plan. You should see something like:

    ```
    I'll add a simple request logging middleware to src/server.ts that logs 
    the HTTP method and path for each incoming request. The middleware will 
    use a simple format: [METHOD] path.

    The middleware will be added right after app.use(express.json()) and 
    before the routes are registered. This ensures it runs for all incoming requests.
    ```

   > Read this and confirm: does the approach make sense? Will it do what you asked? If yes, select `2. Yes, manually approve edits`. If no, select `3. Tell Claude what to change`. Then press `enter`.

0. **Review the diff before accepting changes.** As changes are made, a diff will display exactly what lines were added, removed, or changed. Since we selected manual review of changes, we can read and confirm before selecting `1. Yes` to continue with the edit (or `3. No` if we see an issue). Reviewing the diff is your last chance to catch mistakes before the files are saved to disk. You should see a diff showing something like:

    ```diff
      app.use(cors());
      app.use(express.json());
    + app.use((req, res, next) => {
    +   console.log(`[${req.method}] ${req.path}`);
    +   next();
    + });

      app.use("/services", servicesRouter);
    ```

0. **Accept the changes and exit.** After accepting the changes, the files are saved. Exit Claude.

    `Prompt:` `/exit`

0. **Start the server.** Now we run the server to verify the logging middleware works correctly. The server should start and display the output shown below:

    `student@bchd:~/opsdeck$` `npm run dev`  

    ```
    Server running on http://localhost:3000
    ```

    > Leave this terminal running. Open a new terminal to make test requests.

0. **Make a test request to trigger logging.** We make test API requests to trigger the logging middleware. Every request will be logged to the server console. In a new terminal (keep the server running in the first terminal), run:

    `student@bchd:~/opsdeck$` `curl http://localhost:3000/services`

    You should see output like:

    ```json
    {
      "services": [...],
      "total": 8
    }
    ```

    Now look at the server terminal. You should see the log:

    ```
    [GET] /services
    ```

0. **Test with a different HTTP method.** Let's make another request to further verify the logging works for different HTTP methods and paths. In the same terminal as your last `curl` command enter:

    `student@bchd:~/opsdeck$` `curl -X POST http://localhost:3000/services -H "Content-Type: application/json" -d '{"name":"test-svc","status":"healthy","uptime":99}'`

    In the server terminal, you should see:

    ```
    [POST] /services
    ```

0. **Reflect on the complete workflow.** We observe the complete workflow by reflecting on what happened. This reinforces the cycle: plan → review → accept → run → observe. Answer these questions:
    - Did Claude's proposed approach match your request exactly?
    - How detailed did the prompt need to be for Claude to get it right?
    - Did the middleware get placed in the right location in the server file?
    - Did the logging format match the example you provided?
    - Could you imagine a scenario where you'd reject the initial output and ask for changes?

0. **Clean up.** You can close your extra terminal and stop your server. Well done!

## Challenges

**🥉 Bronze:** Run the logging task twice in the same Claude Code session. Note whether Claude's output is identical or different the second time. Explain why Claude might generate slightly different code on the second attempt (hint: conversation context).

**🥈 Silver:** Reject the logging middleware Claude generated and ask for a different approach. Document:
1. What you asked for the first time
2. Why you rejected it
3. What you asked for in your refinement
4. What changed in the output
5. Why the refinement was better (or worse)

**🥇 Gold:** Use Plan Mode to preview an approach, reject it (without accepting the changes), refine your request, and review the new plan before accepting. Explain what Plan Mode prevented you from doing (what mistake would have happened if you didn't review?).

## Conclusion

You've executed the complete Claude Code workflow:

1. **Plan:** You asked Claude to propose an approach (in Plan Mode) before making changes
2. **Review:** You reviewed the proposed changes and the resulting diff
3. **Accept:** You approved the changes and they were saved to the file
4. **Run:** You started the server and verified it worked
5. **Observe:** You made requests and saw the logging middleware in action

This cycle—Plan → Review → Accept → Run → Observe—is the foundation of all Claude Code work. In the next lab, you'll learn how to scope requests even more tightly using project context (CLAUDE.md) and file references, making Claude's output even more predictable.

## Resources

- [Claude Code Workflow Documentation](https://claude.ai/claude-code)
- [Plan Mode Guide](https://claude.ai/claude-code)
- [Express Middleware](https://expressjs.com/en/guide/using-middleware.html)
- OpsDeck Reference: See `../reference/starter-repo-structure.md` for the full API specification
