# OpsDeck Labs — Lab Editing Context

This directory contains the labs for the OpsDeck course. You're editing these labs to improve their quality, clarity, and pedagogical value.

## What This Course Teaches

**OpsDeck** is a hands-on, progressive course on full-stack development with Claude. Students build a simple operations monitoring dashboard backend and frontend across multiple labs. The course emphasizes:
- Learning Claude Code workflows (Plan Mode, detailed prompts, file references)
- Building incrementally (scaffolding → routes → testing → frontend)
- Understanding that failing is part of debugging, not the end

## Lab Writing Template System

When editing or creating labs, follow this system for consistency and quality:

### Key Files
- **templates/LAB_STYLE_GUIDE.md** — The authoritative rulebook for formatting, tone, and structure. Read this before editing any lab.
- **templates/examples/priorityclass-reference.md** — A worked example showing structure, tone, and step flow (topic is Kubernetes, but ignore content and study structure).
- **templates/BRIEF_TEMPLATE.md** — What to request when a lab brief is incomplete.
- **templates/README.md** — Quick reference for the template system.

### Lab Structure (Must Follow)

Every lab has this structure:
```
# Title

## Lab Objective
**Bold opener**, intro paragraph, bullet list of learning outcomes, closer.

## Procedure
1. First step (numbered as "1.")
0. All other steps (numbered as "0." — non-standard but intentional)
   - Each step starts with a "why" explanation before the action
   - Commands use two backtick spans: `prompt` `command`
   - Command output in triple-backtick blocks
   - Verification step after each action
   - END CHALLENGE as final step (no copy/paste code, just goal + criteria)

## Conclusion
Summary of what was accomplished and why it matters.

## Challenges
Bronze, Silver, Gold levels (optional depending on lab)
```

### Style Principles

- **"Why before what"** — Always explain *why* before showing *how*. Every step should answer "What is this doing?" or "Why am I doing this?"
- **Show, then verify** — After a command, include a verification step (e.g., `curl` after starting server).
- **No pre-existing files** — If a file is needed, students must create it within the lab. Don't assume files from outside.
- **Two backtick spans** — Commands are `` `prompt` `command` ``, not single spans. This is the house style.
- **Single command per step** — Avoid two separate commands on consecutive lines; students forget to run the second. Either split into steps or use a code block.
- **Step numbering** — `1.` for first step, `0.` for all others. Non-standard but intentional.
- **END CHALLENGE** — The final procedure step requires synthesis with less handholding. No copy/paste—just goal and verification criteria.

### When Editing Labs

1. **Read the style guide** (templates/LAB_STYLE_GUIDE.md) before making changes.
2. **Reference the worked example** (templates/examples/priorityclass-reference.md) to internalize structure.
3. **Check the lab's objective** — Does it do what it claims?
4. **Test the flow** — Do all steps make sense and lead to a working result?
5. **Spot-check formatting** — Headings in order, two backtick spans, step numbering correct.
6. **Watch for vagueness** — Commands, file paths, and expected output must be precise.
7. **Verify no circular dependencies** — Labs should not break earlier labs; each lab assumes a clean state or explicitly states dependencies.

## Testing Labs

When you test a lab on a separate VM:

1. **Follow the lab exactly as written** — Don't skip steps or guess at details.
2. **Note what breaks** — If a step fails, the lab needs fixing, not you.
3. **Report back** — Describe what went wrong, what you expected, and what actually happened.
4. **Iterate** — We edit the lab, you test again, repeat until clean.

## Course Structure (What You're Building)

- **Lab 01–03:** Learn Claude Code workflows (Plan Mode, file references, detailed prompts)
- **Lab 04:** Set up a Node.js/TypeScript project, scaffold the server entry point
- **Lab 05–06:** Build the REST API routes (GET, POST, PATCH, DELETE)
- **Lab 07–09:** Build a React frontend, bind it to the API
- **Reference repo:** An opsdeck instance in the main project shows the complete working solution

## Questions or Blockers?

If you're stuck on:
- **Structure/formatting** → Check templates/LAB_STYLE_GUIDE.md
- **Tone/clarity** → Check templates/examples/priorityclass-reference.md
- **What the course teaches** → Check this file
- **Specific lab bugs** → Test the lab and report what breaks
