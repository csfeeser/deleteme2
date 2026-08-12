# OpsDeck Lab Editing — Quick Start

## What's Here

This directory has all the labs for the OpsDeck course. You're here to edit and improve them.

## Before You Start

1. **Read CLAUDE.md** — It has the context you need: what the course teaches, lab structure, style principles, and how to test.
2. **Read templates/LAB_STYLE_GUIDE.md** — This is the rulebook. Follow it exactly when editing labs.
3. **Check templates/examples/priorityclass-reference.md** — Study the structure (ignore the Kubernetes content).

## Workflow

### Editing a Lab
1. Open the lab file (e.g., `lab-04-backend-scaffolding.md`)
2. Make changes following the LAB_STYLE_GUIDE
3. Save it

### Testing a Lab
Open a second terminal and run the lab steps exactly as written. When you hit a problem, note it and fix the lab.

### Iterate
Edit → Test → Fix → Repeat

## Directory Structure

```
move-2-vm/
├── CLAUDE.md                           # Lab editing context (read this first)
├── README.md                            # You are here
├── lab-04-backend-scaffolding.md        # Labs to edit
├── lab-03-project-context.md
├── ... (more labs)
└── templates/
    ├── LAB_STYLE_GUIDE.md               # The rulebook
    ├── BRIEF_TEMPLATE.md                # Structure for lab briefs
    ├── README.md                         # Template system overview
    └── examples/
        └── priorityclass-reference.md   # Worked example (study structure, not content)
```

## Quick Reminders

- **Two backtick spans** for commands: `` `prompt` `command` ``
- **Step numbering:** `1.` for first, `0.` for all others
- **"Why before what"** — Explain the purpose before showing the action
- **No copy/paste in END CHALLENGE** — Just goal and verification criteria
- **Verify everything** — After each command, show expected output

## Need Help?

If you're stuck:
1. Check CLAUDE.md (context)
2. Check templates/LAB_STYLE_GUIDE.md (rules)
3. Check templates/examples/priorityclass-reference.md (structure model)
4. Test the lab in a separate terminal (find real breakpoints)
