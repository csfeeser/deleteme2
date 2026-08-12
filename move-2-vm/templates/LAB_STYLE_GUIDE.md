# Lab Style Guide

This document defines the exact formatting and instructional tone required for all hands-on command-line labs, regardless of topic (Git, Kubernetes, Linux, cloud tools, etc.). Follow these rules precisely to ensure consistency across your training materials.

## Lab Structure

Use exactly these headings in this order:
- `# <Lab Title>` (action/skill-focused; may omit "Lab XX:" prefix)
- `## Lab Objective`
- `## Prerequisites` (optional but recommended)
- `## Procedure`
- `## Challenges` (optional)
- `## Conclusion`
- `## Resources` (optional)

## Lab Title

Use a clear, action-focused title that describes what students will learn or build. You may include "Lab XX:" as a prefix, or omit it and use just the skill/outcome (e.g., "The Core Workflow: Plan, Edit, Run, Observe" instead of "Lab 02: The Core Workflow...").

## Prerequisites (Optional)

If your lab requires prior knowledge or setup, include a short bulleted list of prerequisites:

```
## Prerequisites

Before starting this lab, make sure you have:
- Claude Code installed and authenticated
- Git installed and available in your terminal
- A text editor open and ready to edit files
```

Use the phrase "make sure you have:" to frame prerequisites as concrete requirements. Keep the list brief and specific; don't include obvious things (e.g., "a computer"). Reference prior labs only if essential (e.g., "skills from Lab 01"), not as a prerequisite item.

## Lab Objective Content

The Objective section must follow this structure:

1. **Bold opening sentence** — state the purpose in one clear sentence.
2. **Introductory paragraph** — 3–5 sentences explaining the lab's context and relevance.
3. **"In this lab, you will:" bullet list** — concrete learning outcomes (3–5 bullets).
4. **Closing sentence** — one summarizing statement about what students will be able to do after completing the lab.

**Example structure:**
```
**Learn how to control which workloads schedule first by using Kubernetes PriorityClass.**

In this lab, you will create and apply a PriorityClass to influence Pod scheduling and preemption behavior in a Kubernetes cluster. You will observe how PriorityClass differs from resource-based Quality of Service (QoS) and how it affects scheduling decisions without simulating node failure. This lab is intentionally narrow and exam-focused, covering only what is required to recognize, apply, and verify PriorityClass usage as a Kubernetes administrator. By the end of the lab, you will be able to confidently apply PriorityClass to workloads and reason about scheduling outcomes.

In this lab, you will:
- Create a custom PriorityClass resource
- Apply a PriorityClass to an existing Deployment
- Verify Pod priority using kubectl
- Inspect events related to scheduling and priority
- Distinguish PriorityClass behavior from QoS

This lab ensures you can create, apply, and validate PriorityClass usage in real exam-style scenarios.
```

## Procedure: Step Numbering

Use an ordered list with a specific numbering pattern:
- **First step** starts with `1.`
- **All following steps** start with `0.`

This creates a visual hierarchy: step 1 stands out as the entry point, and all subsequent steps are marked `0.` for a consistent, dense list.

```
1. First step description here.

0. Second step description here.

0. Third step description here.
```

## Step Content: "Why Before What"

**This is critical.** Each step must begin with a **bold action phrase** that states what the student will do, followed by a natural explanation of context and purpose, then the actionable instruction or command.

**Structure of a step:**
```
[Number]. **[Action verb + object].** [Explanation of context/purpose (1–2 sentences, including the "why" if relevant).]

    [Command or action, indented 4 spaces]
    
    [Output or additional detail, indented 4 spaces]
```

**Do not use a separate "**Why:**" label.** Avoid:
- "**Why:** We need to install X..."

**Instead, integrate the purpose into the action phrase:**
- "**Clone a starter codebase.** We will start with the OpsDeck starter repo, which contains the Express server, API routes, seed data, and everything we'll build on throughout this course."
- "**Move into the repo directory.** We'll navigate into the cloned repo directory so Claude Code can work with the project files."
- "**Install dependencies.** We verify that the project structure is in place and Node.js dependencies are installed, ensuring the server can run successfully."

Every step should answer: "What is this doing?" or "Why am I doing this?" If a step cannot answer that question naturally, rewrite it.

**Indentation rule:** Commands and code blocks must be indented exactly 4 spaces from the step number. All content within a step (explanation, commands, output) maintains this 4-space indent.

## Command Formatting

For CLI commands, use this exact format on its own line:

```
`student@bchd:~$` `git ...`
```

**Rules:**
- The prompt and the command must be **separate inline code spans** (two pairs of single backticks, not one).
- After the student changes directories (e.g., `cd opsdeck`), update the prompt to reflect the current directory: `student@bchd:~/opsdeck$`. This shows students where they are.
- Do not wrap CLI commands in triple-backtick code blocks.
- Do not include trailing commentary inside the same code span as the command.

**Example:**
```
`student@bchd:~$` `cd opsdeck`

`student@bchd:~/opsdeck$` `npm install`
```

## Command Output

If a command generates output, follow it immediately with a triple-backtick code block showing that output, indented at the same level as the CLI command.

**Example:**
```
`student@bchd:~$` `kubectl get pods`

```
NAME                   READY   STATUS    RESTARTS   AGE
web-6ff8f695b7-ght98   1/1     Running   0          20s
```

## Grouped Commands

If a student needs to run multiple similar commands that don't need individual explanation (e.g., make a directory, move into it, then list contents; or delete multiple resources), group them into a single code block:

```
`student@bchd:~$`

```
kubectl delete deployment web
kubectl delete priorityclass low-priority
```
```

Use this pattern sparingly—only when commands are closely related and need no separate pedagogical explanation.

## YAML or Configuration File Formatting

YAML (or other configuration files) must be in a fenced code block with the appropriate language tag:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 1000
globalDefault: false
description: "Low priority workload"
```

**Rules:**
- Use the language tag (e.g., `yaml`, `json`, `dockerfile`, `bash`).
- Indent the entire code block at the same indentation level as the step text (not indented further).
- Do not include `student@bchd:~$` or other CLI prompts inside YAML/config code blocks.

## Text Editor Usage (vim)

When a step involves opening and editing a file with vim, do not create a separate step just to save and exit. Instead, include a blockquote after the YAML/file content:

```
vim filename.yaml

```yaml
[file content here]
```

> Save and exit with `Esc` and then :wq
```

This keeps the edit and save/quit action in one cohesive step.

## Interactive Prompts (Claude Code, Shell, etc.)

When a step involves sending input to an interactive prompt (e.g., Claude Code, a REPL, or interactive CLI), use `Prompt:` as a label followed by the input in a code block:

```
`Prompt:` `/plan`
```

or for multi-line prompts:

```
`Prompt:`

```
I want to add simple request logging...
```
```

This makes it clear to students what they're typing vs. what's output. Use this format for:
- Interactive Claude Code sessions
- Shell commands sent to a running REPL
- User input to interactive tools
- Single-line commands can use the first format; multi-line use the second

## GitHub Browser Navigation

When a step involves navigating the GitHub web interface, format button and link names in backticks:

```
Click `Pull Requests`, then click `New Pull Request`.
```

## Explanations and Notes

Explanations should be meaningful—they must explain the **purpose** and **reasoning**, not just restate the action. Place explanations as normal sentences within the numbered step, before the command or action.

If you need to provide additional context, a mental model, or supplementary instructions (e.g., "Press enter to send" or "If this is your first time..."), use a blockquote (prefaced with `>`):

```
> The mental model is simple: priority values are a "who gets the last seat" ranking. Higher numbers win, lower numbers get bumped when the cluster is under pressure.
```

Blockquotes work well for:
- Conditional notes ("If this is your first time...")
- Instructions about next steps ("Press enter to send the prompt")
- Explanations that support but don't replace the main step text
- Guidance on interpreting output

## Conclusion

Write a 2–3 sentence conclusion that:
- Recaps what the student accomplished in the lab.
- Connects the skills to real-world or exam-focused contexts (if applicable).
- Affirms their ability to apply the concepts independently.

**Example:**
```
In this lab, you created and applied Kubernetes PriorityClass resources to control Pod scheduling behavior. You verified PriorityClass usage on running Pods and learned how to distinguish scheduling priority from QoS-based eviction. These skills allow you to reason about workload importance and scheduling outcomes, which is exactly what is expected of a Kubernetes administrator in real-world operations and on the CKA exam.
```

## Resources (Optional)

If your lab references external documentation, tools, or reference materials, include a `## Resources` section after Challenges (or after Conclusion if there are no Challenges). Use a bulleted list with links:

```
## Resources

- [Claude Code Workflow Documentation](https://claude.ai/claude-code)
- [Plan Mode Guide](https://claude.ai/claude-code)
- [Express Middleware](https://expressjs.com/en/guide/using-middleware.html)
- OpsDeck Reference: See `../reference/starter-repo-structure.md` for the full API specification
```

Keep descriptions brief. Include external URLs and relative links to materials in the repo.

## Challenges (Optional)

If your lab includes optional challenge tiers, use the following format:

```
## Challenges

**🥉 Bronze:** [Challenge description]

**🥈 Silver:** [Challenge description]

**🥇 Gold:** [Challenge description]
```

Place the medal emoji before the tier name, followed by a space and the tier name and colon. Use these three tiers in ascending order of difficulty:
Bronze is the easiest, Silver is intermediate, Gold is the hardest.

The goal of each challenge requires the learner to apply multiple concepts with less handholding than earlier steps.

**Rules for challenges:**
- Do not provide copy/paste YAML or configuration.
- Instead, tell students what to build and what to verify.
- Require them to use multiple concepts introduced in the lab.
- This is their capstone: they should be able to do it independently by synthesizing earlier steps.
- Bronze challenges should be a direct application of what the lab just had the student complete, in a slightly different context.
- Silver challenges should be a more difficult version of what the lab just had the student complete.
- Gold challenges encourage students to push past what they learned in the current lab.

**Example:**
```
**🥉 Bronze:** Create a new Deployment that uses the low-priority PriorityClass and runs an nginx image. Scale it to 3 replicas. Verify that all three Pods are running and that the PriorityClass is correctly assigned. Then clean up both the Deployment and the PriorityClass.
```

## Teaching Style Notes

- **Show, then verify** — after demonstrating a command or action, include a verification step that shows the output or proof that it worked.
- **No pre-existing files** — do not assume students have files from prior labs or setup steps outside the lab. If a file is needed, students must create it within the lab itself.
- **Exam-focused mindset** — if the lab is designed for a certification, frame steps and explanations with exam scenarios in mind.
- **Avoid bloat** — keep steps focused and atomic; don't combine unrelated actions.

**Note:** These rules apply regardless of the lab's topic. Whether you're writing about Git, Kubernetes, Linux, cloud platforms, or any command-line tool, follow this structure and formatting exactly.

## Formatting Rules to Avoid

Do not use horizontal lines (`---` or `***`) anywhere in the lab. No horizontal rules between sections, before Conclusion, or anywhere else. Markdown section headings (`##`) provide sufficient visual separation.
