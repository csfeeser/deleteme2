# Lab Writing Template System

This is a reusable template system for rapidly generating hands-on, command-line labs in a consistent, professional house style. When asked to write a lab, follow this system to produce high-quality, minimal-edit-needed output.

## How This Works

When a user requests a new lab, you should:

1. **Read the style guide** — `templates/LAB_STYLE_GUIDE.md` contains every formatting rule, instructional tone principle, and structural requirement. Follow it exactly.

2. **Reference the example** — `templates/examples/priorityclass-reference.md` is a fully worked example. Study its structure, tone, step flow, and formatting to internalize what "done right" looks like. (The topic is Kubernetes, but ignore the content and focus on the structure.)

3. **Check the brief** — Ideally, the user will provide a brief following `templates/BRIEF_TEMPLATE.md`. If the brief is incomplete, ask for the missing critical info before writing.

4. **Write the lab** — Output **one complete, ready-to-use `.md` lab** wrapped in a single Markdown code block (` ```markdown ... ``` `). 

5. **Verify before outputting** — Before you present the lab, mentally walk through it against the style guide. Spot-check:
   - Headings in order: `# Title`, `## Lab Objective`, `## Procedure`, `## Conclusion`
   - Objective has bold opener, intro paragraph, bullet list, and closer
   - Procedure uses `1.` for first step, `0.` for all others
   - Every step begins with a "why" explanation before the action
   - Commands use `` `student@bchd:~$` `command` `` (two backtick spans)
   - Command output follows in triple-backtick blocks
   - END CHALLENGE is the final step, with no copy/paste code
   - YAML/configs are in fenced blocks with language tags

## Key Style Principles

- **"Why before what"** — Always explain the purpose of a step before showing the command. Every step should answer "What is this doing?" or "Why am I doing this?"
- **Show, then verify** — After a command, include a verification step that confirms it worked (e.g., `kubectl get pods` after applying a deployment).
- **No pre-existing files** — Do not assume students have files from outside the lab. If a file is needed, students must create it within the lab.
- **Two backtick spans** — Commands are `` `student@bchd:~$` `command` ``, not a single code span.
- **Step numbering** — `1.` for the first step, `0.` for all following steps. This is non-standard but intentional.
- **Single command per step, or grouped block** — Avoid listing two separate commands on consecutive lines (e.g., two separate `` `prompt` `command` `` lines). Students forget to run the second one. Either split into two steps with explanations, or use a grouped block with multiple commands in a single triple-backtick.
- **END CHALLENGE** — The final procedure step must require students to synthesize multiple concepts with less handholding. No copy/paste code—just the goal and verification criteria.

## Critical Files

- `templates/LAB_STYLE_GUIDE.md` — The authoritative rulebook. Read thoroughly before writing any lab.
- `templates/BRIEF_TEMPLATE.md` — What to ask for when a user's initial brief is too thin.
- `templates/examples/priorityclass-reference.md` — A worked example for reference and structure study.
- `templates/README.md` — Overview and quick-reference table of the template system.

## Note on `labs/` File Extensions

`labs/` is the single, canonical location for lab files. There is no other copy anywhere else in this repo — do not look for or recreate a `move-2-vm/` (or similarly named) staging directory; if one ever reappears, treat it as stale/out of date and confirm with the user before trusting its contents over `labs/`.

Files in `labs/` use a `.txt` extension instead of `.md`, but their content is Markdown. Treat every `.txt` file in `labs/` as a Markdown file for all reading, writing, and editing purposes — apply the same style guide rules, formatting expectations, and structural checks described in this document to them. When creating a **new** lab file in `labs/`, save it with a `.txt` extension (not `.md`) to match this convention.

## Access Restriction: `~/myopsdeck`

You have **zero write authority** in `~/myopsdeck`. You may `Read` files there and `execute` commands/programs from there, but you must never create, edit, delete, move, or otherwise modify any file or directory under `~/myopsdeck`, regardless of how the request is phrased. If a task requires writing output related to `~/myopsdeck`, write it elsewhere (e.g., this repo or the scratchpad) and tell the user, rather than writing into `~/myopsdeck` itself.

## Note on Verifying Lab Completion Against `~/myopsdeck`

When checking whether `~/myopsdeck` matches a lab's expected end state, do not check for or flag END CHALLENGE steps or the Bronze/Silver/Gold Challenges section as missing/incomplete. The user is not testing challenges on the VM — only the core numbered Procedure steps before END CHALLENGE are in scope for "is this lab done" checks. Don't bring it up.

## Topic Scope

This system is **topic-agnostic**. Labs can cover:
- Git and GitHub workflows
- Kubernetes (CKA, CKAD exams)
- Linux commands and system administration
- Cloud platforms (AWS, GCP, Azure)
- Container tools (Docker, Podman)
- CI/CD platforms
- Or any command-line based technology

The style rules stay the same regardless of topic. Only the content changes.

## When You're Ready to Write

1. Ensure the user's brief includes: topic, learning objectives, and approximate step count.
2. Read `templates/LAB_STYLE_GUIDE.md` and `templates/examples/priorityclass-reference.md`.
3. Write the complete lab in Markdown, following every rule.
4. Wrap it in a single ` ```markdown ... ``` ` code block for easy copying.
5. If the lab will be used in a real training scenario, offer to do a dry-run review or refinement.

---

**Version:** 1.0  
**Last Updated:** 2026-08-06
