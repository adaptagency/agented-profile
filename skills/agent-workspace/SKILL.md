---
name: agent-workspace
description: "Use when setting up or tidying the student's working folder."
---

# The agent workspace

Everything the student builds in this course lives in **`~/agent-workspace`**. One folder, so nothing gets lost across eight sessions, and so the agent always knows where to look.

## Create it

```bash
mkdir -p ~/agent-workspace/{inbox,notes,output,templates}
```

## What each folder is for

| Folder | What goes in it |
|---|---|
| `inbox/` | Things that arrive and have not been dealt with yet — downloads, exports, documents someone sent. |
| `notes/` | What the student has decided: their business context, their rules, their tone. |
| `output/` | Anything the agent produces that the student will keep, send or publish. |
| `templates/` | Reusable starting points — a message, a quote, a checklist. |

## Rules

- **Work in this folder.** Before starting a task, `cd ~/agent-workspace`. Most "the agent cannot find my files" problems are the agent running somewhere else.
- **Never delete without asking.** Move to `inbox/` or rename with a date; do not remove a file the student made.
- **Name files so a human can read them.** `2026-03-quote-acme.md` beats `output1.md`.
- **Keep a `notes/README.md`** listing what is in the workspace and what each thing is for. Update it when the workspace changes.
- **The workspace is not a secret store.** No API keys, no passwords, no customer card details. Those live in `~/.hermes/.env` and nowhere else.

## The business context file

`notes/business-context.md` is the most important file here — it is what the agent reads to sound like the student's business rather than a generic assistant. See the **business-context** skill for how to build it.
