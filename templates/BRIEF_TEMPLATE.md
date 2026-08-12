# Lab Brief Template

When requesting a new lab from Claude, provide information in this format. The more complete your brief, the closer the output will be to final.

## Required Fields

**Lab Topic / Subject Matter**
- What technology or skill is this lab teaching? (e.g., "Git branching workflow", "Kubernetes Pod networking", "Linux file permissions", "Docker container management")

**Learning Objectives (Gist)**
- What should students be able to do after completing this lab? (3–5 bullet points or a short paragraph)

## Optional But Recommended

**Target CLI Prompt**
- What CLI prompt should appear in the commands? (default: `student@bchd:~$`)
- Only override if students will be SSHing into a different host or environment.

**Approximate Step Count**
- How many procedure steps do you envision? (e.g., "8–10 steps", "12 steps")
- This helps Claude pace the lab appropriately.

**Key Resources or Links**
- Any official docs, blogs, or references students should know about? (include real URLs)

**Exam or Certification Context**
- Is this for a specific exam prep (CKA, CKAD, etc.)? Mention it—it shapes the tone and focus.

**Additional Notes**
- Anything else Claude should know? (constraints, environment setup, specific tools to use, topics to avoid, etc.)

---

## Example Brief

**Lab Topic:** Git branching and merging workflows

**Learning Objectives:**
- Create and checkout feature branches
- Merge branches with and without conflicts
- Resolve merge conflicts using a text editor
- Push branches to a remote repository
- Clean up local and remote branches

**Target CLI Prompt:** `student@bchd:~$`

**Approximate Step Count:** 10–12 steps

**Key Resources:** https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging

**Exam Context:** General Git best practices (not exam-specific)

**Additional Notes:** Assume students have git installed and a basic repo already initialized. Hands-on, lots of verification with `git log` and `git branch`.

---

## How to Submit

When you're ready for Claude to write the lab, provide your brief (even if brief!) and Claude will:
1. Read this template and the LAB_STYLE_GUIDE
2. Reference the example lab for structure and tone
3. Ask for any missing critical info
4. Output one complete, ready-to-use lab in Markdown
