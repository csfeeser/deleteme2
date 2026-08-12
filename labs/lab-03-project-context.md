# Lab 03: Project Context — CLAUDE.md and File References

## Lab Objective

**Generate and edit a CLAUDE.md project context file; learn how detailed specs improve Claude's output.**

CLAUDE.md is a project metadata file that tells Claude Code about your project structure, conventions, and constraints. When Claude understands your project, it generates better code. This lab teaches you to generate a baseline CLAUDE.md, hand-edit it to match your project, and see how file references and scoped prompts lead to more predictable output.

After this lab, you will be able to:

- Generate a CLAUDE.md file using `/init` and understand each section
- Edit CLAUDE.md to document your project's actual structure and conventions
- Reference specific files in prompts (e.g., `src/server.ts`) to scope Claude's attention
- Compare an unscoped request against a scoped one and observe the difference in quality
- Explain why detailed specs reduce ambiguity and improve consistency

## Prerequisites

Before starting this lab, make sure you have:
- Lab 01 and 02 (Claude Code workflows understood)
- The opsdeck repo cloned from Lab 02 with the logging middleware from Lab 02

## Procedure

1. **Change to the project directory.** We'll start from the opsdeck project folder where Claude Code will generate and edit the CLAUDE.md file.

    `student@bchd:~$` `cd opsdeck`

0. **Generate a baseline CLAUDE.md file.** We use Claude Code's `/init` command, which creates a template file that documents the project structure.

    `student@bchd:~/opsdeck$` `claude /init`

   > Claude will ask a few questions about your project (language, main entry point, build tools, etc.). Answer honestly—this information helps generate a relevant CLAUDE.md.
   >
   > After answering, you'll see:

   ```
   ✓ Generated CLAUDE.md in the current directory
   ```

0. **Read the generated CLAUDE.md file.** We understand what Claude thinks about our project and what sections are included.

    `student@bchd:~/opsdeck$` `cat CLAUDE.md`

   > On Windows, use `type CLAUDE.md`
   >
   > You'll see sections like:
   > - **Tech Stack:** Languages, frameworks, and dependencies
   > - **Project Structure:** Directory layout and file organization
   > - **Key Commands:** How to build, test, and run the project
   > - **Conventions:** Coding style, naming patterns, and project rules
   > - **Important Files:** Critical files that shouldn't be modified without understanding the impact

0. **Open the CLAUDE.md file in a text editor.** We review and hand-edit it. The generated baseline is good, but it needs tweaks to match our specific project.

   Open `CLAUDE.md` in your text editor (VS Code, JetBrains, Sublime, etc.)

0. **Review each section and identify what needs updating.** The generated file is generic; we need to make it specific to OpsDeck.

   Look for sections that are vague or incorrect. For example:
   - If the Tech Stack section lists technologies we don't use, remove them
   - If the Project Structure doesn't match the actual directory layout, update it
   - If Key Commands are wrong (e.g., test command), fix them

0. **Add a new section documenting API Response Format.** This helps Claude understand how we structure responses and handle errors.

   Add a new section called "API Response Format" and document that all endpoints return either:
   - Success: `{ data: <object> }` with HTTP status 200/201
   - Error: `{ error: <string>, status: <number> }` with appropriate HTTP status

   Add it to CLAUDE.md like this:

   ```markdown
   ## API Response Format

   All endpoints in src/routes/ follow a consistent response format:
   - Success response: { status: "ok", data: <payload> }
   - Error response: { error: "message", status: <http-code> }
   - No endpoints return raw arrays; always wrap in an object
   ```

0. **Update the Key Commands section.** We document the actual commands students will use in this course.

   Update or add:
   ```markdown
   ## Key Commands

   - `npm install` — Install dependencies
   - `npm run dev` — Start backend server (Express, listening on port 3000)
   - `npm run dev:frontend` — Start React frontend dev server
   - `npm test` — Run Jest test suite
   ```

0. **Add a section documenting the data layer.** Claude will understand how data is stored (in-memory for this course).

   Add:
   ```markdown
   ## Data Layer

   - In-memory store: services data is stored in a JavaScript array in src/db/seed.ts
   - Seed data: 8 services are loaded on server startup
   - Persistence: Data resets when server restarts (no database file)
   - Students should not modify src/db/seed.ts during the course
   ```

0. **Save the edited CLAUDE.md.** We ensure Claude Code can read it in future sessions.

   Save the file in your editor (Ctrl+S / Cmd+S)

0. **Verify the file was saved correctly.** We read it back to confirm.

    `student@bchd:~/opsdeck$` `cat CLAUDE.md | head -30`

   > On Windows, use `type CLAUDE.md | head -30` or just `type CLAUDE.md`

0. **Create a vague request to see how ambiguity affects Claude's output.** We'll write a vague request first, then compare it to a detailed one.

   Create a text file called `vague-request.txt` with this content:

   ```
   Update the database code to add a new field called "owner" to the Service object.
   This field should be a string and should be required.
   ```

   This request is vague because:
   - It doesn't specify which file to modify
   - It doesn't show the current structure
   - It doesn't specify the exact location where "owner" should be added
   - It doesn't show an example of the new Service interface

0. **Paste the vague request into Claude Code.** We observe the output to teach ourselves what ambiguity produces.

    `student@bchd:~/opsdeck$` `claude`

   Paste the vague request:

   ```
   Update the database code to add a new field called "owner" to the Service object.
   This field should be a string and should be required.
   ```

   > Claude will likely ask for clarification or produce output that's close but not perfect. Note what it generates.

0. **Reject this output and rewrite with file references.** We craft a scoped request with exact specifications for much better output.

   Type or paste a refined request:

   ```
   In src/types/index.ts, add "owner" field to the Service interface.
   The owner field should be a required string property that represents 
   the team responsible for this service.

   Current Service interface (approximate):
   interface Service {
     id: string;
     name: string;
     status: "healthy" | "degraded" | "down";
     uptime: number;
     lastCheck: Date;
     description?: string;
   }

   Add owner as a required string between description and the closing brace.
   Update the seed data in src/db/seed.ts to include owner: "platform" for all services.
   ```

   Submit this request and observe the output. Compare it to the vague request:
   - Is it more precise?
   - Does Claude modify exactly the right files?
   - Does it understand the exact location where the change should go?

0. **Document what you learned by comparing the two approaches.** This reflection helps you understand why detailed specs matter.

   Answer these questions:
   - How did the vague request's output differ from the scoped request?
   - What details in the scoped request made Claude's output better?
   - Did the scoped request reduce ambiguity? How?
   - Which request would you feel more confident accepting?

0. **Reject both changes.** We're not actually adding the owner field to this project; we're just learning. Focus on the learning goals.

   Type "reject" or exit Claude Code without accepting changes. No files should be modified.

0. **END CHALLENGE: Write your own scoped request from scratch.** You'll practice writing a detailed prompt to add one new feature to the OpsDeck backend. Examples:
   - Add a "lastUpdated" timestamp field to the Service object
   - Add query parameter filtering to GET /services for the "owner" field
   - Add a new endpoint GET /services/:id to fetch a single service

   Your prompt must include:
   - The exact file path to modify (e.g., src/routes/services.ts)
   - The current code (or approximate structure)
   - The exact change you want (not "add something", but "add this specific line in this specific place")
   - An example of the expected output
   - Any constraints (e.g., "don't modify other endpoints", "use existing patterns")

   Paste your prompt into Claude Code, review the output, and decide if the scoped request produced better results than a vague one would have.

## Conclusion

You've generated and hand-edited a CLAUDE.md project context file, which tells Claude about your project structure and conventions. You've learned how file references and detailed specs dramatically improve Claude's output quality. By providing context and scoping requests tightly, you reduce ambiguity and get consistent, predictable results.

In the next lab, you'll apply these skills to a real backend task: scaffolding the Express server entry point with proper middleware setup and error handling.

## Challenges

**Bronze:** Add one new section to your CLAUDE.md that documents a convention used in your project. Examples:
- "Error Handling: all error responses follow { error: string, status: number } format"
- "Imports: routes are imported in src/server.ts, not inline"
- "Testing: all test files live in src/__tests__/ directories"

Commit your CLAUDE.md to git.

**Silver:** Write two versions of the same prompt: a weak version (vague) and a strong version (detailed with file references). Paste both into Claude Code, observe the differences in output, and document:
1. What the weak version generated (and what was wrong with it)
2. What the strong version generated (and why it's better)
3. Three specific details in the strong version that made the difference

**Gold:** Review your CLAUDE.md and identify three places where it could be more specific. Rewrite those sections with more detail. Then test how your improved CLAUDE.md affects Claude Code's output on a new task (compare before and after).

## Resources

- [CLAUDE.md Format Guide](https://claude.ai/claude-code)
- [Claude Code File References](https://claude.ai/claude-code)
- [Prompt Engineering Best Practices](https://docs.anthropic.com/en/docs/build-a-chatbook)
- OpsDeck Structure: See `../reference/starter-repo-structure.md`
- Generated CLAUDE.md: See your local CLAUDE.md file in the starter repo
