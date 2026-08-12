# Lab Templates Directory

This directory contains the reusable template system for writing hands-on, command-line labs in your training company's house style.

## What's in Here?

### `LAB_STYLE_GUIDE.md` ⭐
The authoritative rulebook for all labs, regardless of topic. Contains:
- Exact heading structure (Lab Title, Objective, Procedure, Challenges, Conclusion)
- Objective content rules (bold opener, intro, bullet list, closer)
- Procedure step numbering (1st step starts with `1.`, all others with `0.`)
- **"Why before what" principle** — every step must explain its purpose before showing the action
- Command formatting rules (`` `student@bchd:~$` `command` `` — two backtick spans, not one)
- Output and grouped command rules
- YAML/config file rules (fenced, language-tagged, indented with step)
- vim editing conventions
- GitHub browser navigation formatting
- Challenge tier structure (Bronze/Silver/Gold with varying difficulty)
- Teaching best practices (show, then verify; no pre-existing files; exam-focused mindset)

**Read this first when writing any new lab.**

### `BRIEF_TEMPLATE.md`
A short intake form describing what info to provide when requesting a new lab:
- Topic / subject matter
- Learning objectives or gist
- Target CLI prompt (if not `student@bchd:~$`)
- Approximate step count
- Resources/links
- Exam or certification context
- Any additional constraints or notes

The more complete your brief, the fewer edits the generated lab will need.

### `examples/priorityclass-reference.md`
A worked example of a complete lab following all the style rules. **The topic is Kubernetes/CKA, but ignore the content—study the structure, tone, command formatting, and how "why before what" flows.** Use this as a visual reference for how your labs should look.

---

## How to Use This System

### 1. When You Want to Write a New Lab

**Provide a brief** using the template in `BRIEF_TEMPLATE.md`. For example:

```
Lab Topic: Undoing changes with Git reset and revert
Learning Objectives: 
  - Understand the difference between reset and revert
  - Use git reset to undo commits in local repos
  - Use git revert to undo commits in shared repos
  - Verify undo operations with git log
Approximate Step Count: 8–10 steps
```

**Claude will then:**
1. Read `LAB_STYLE_GUIDE.md` for formatting rules
2. Reference `examples/priorityclass-reference.md` for tone and structure
3. Ask for any missing critical info
4. Output one complete lab wrapped in a single Markdown code block

### 2. When You Want to Add a New Example Lab

As you write labs on new topics (Docker, AWS, Linux, etc.), save a finished example here:
- `examples/docker-networks-reference.md`
- `examples/aws-iam-reference.md`
- etc.

Label each one at the top as a "FORMATTING REFERENCE ONLY" so future brief-writers don't mistake it for a template.

### 3. When You Update the Style Guide

If you refine the style rules (e.g., change step-numbering, add a new formatting convention), update `LAB_STYLE_GUIDE.md` first, then update `examples/priorityclass-reference.md` to match the new rules.

---

## Quick Reference: Key Rules

| Element | Rule |
|---------|------|
| **Step numbering** | 1st step: `1.`, all others: `0.` |
| **Commands** | `` `student@bchd:~$` `command` `` (two backtick pairs) |
| **Command output** | Follow with triple-backtick code block, same indentation |
| **Grouped commands** | Multiple related commands in one triple-backtick block; use when no explanation needed |
| **YAML/configs** | Triple-backtick with language tag (e.g., ` ```yaml`), indented with step |
| **Step flow** | Always: [Why/purpose] → [Action/command] → [Verification if needed] |
| **vim edits** | Include save/quit in a blockquote within the same step (> Save and exit...) |
| **Challenges** | Optional tiers (🥉 Bronze, 🥈 Silver, 🥇 Gold); each requires synthesis; no copy/paste code |
| **Conclusion** | 2–3 sentences: recap + real-world connection + affirm capability |

---

## Environment Assumptions

- Students start in a `tmux` session or plain shell (mention tmux only if needed)
- Default CLI prompt is `student@bchd:~$` (override only if the lab requires a different host/environment)
- No pre-existing files unless created within the lab
- All commands are real, tested commands (use real docs links, not placeholders)

---

## Example: Anatomy of a Good Step

```
0. Before we continue, let's understand what PriorityClass numbers mean. The `value` is just an integer score that Kubernetes uses to decide which Pods are more important when the scheduler has to make hard choices.

   * A higher number means higher priority.
   * Kubernetes uses these values for scheduling order and preemption.
   * System components use extremely large values so they're favored over normal workloads.

   > The mental model is simple: priority values are a "who gets the last seat" ranking.
```

Notice:
- **Starts with "why"** — "let's understand what PriorityClass numbers mean"
- **Explains the concept** — three bullet points of context
- **Uses a blockquote** — reinforces the mental model
- **No command yet** — this is a teaching step; it prepares for the next action step
