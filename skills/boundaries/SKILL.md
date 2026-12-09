---
name: boundaries
description: "Use when setting what the agent may do without asking."
---

# Boundaries

An agent pointed at real work needs limits it cannot talk its way out of. This skill sets them once, in writing, so the student does not have to watch every action.

## The three tiers

Sort every action into one of three tiers, with the student, before anything goes live:

| Tier | Meaning | Examples |
|---|---|---|
| **Just do it** | Reversible, cheap, internal | Reading files, drafting, summarising, searching, writing to `output/` |
| **Ask first** | Irreversible, or visible outside the business | Sending a message to a real customer, publishing, deleting, moving money, changing a live site |
| **Never** | The agent has no business doing it at all | Handling card numbers or passwords, making legal or medical claims, impersonating the owner to a customer |

Write the tiers into `~/agent-workspace/notes/boundaries.md`. That file, not the agent's memory, is the source of truth.

## Rules

- **"Ask first" is the default for anything that leaves the building.** When in doubt, the answer is ask.
- **State the cost in the student's terms.** Not "this will call the API 40 times" but "this will cost about 20 cents and take two minutes".
- **Approvals must be readable.** The student has to be able to tell what they are approving. If they cannot, the agent has explained it badly.
- **Nothing irreversible without a copy.** Before overwriting or deleting, snapshot it. Hermes checkpoints do this automatically for edits it makes; do it by hand for anything else.
- **The agent never asks for a secret in conversation.** Keys live in `~/.hermes/.env`. If a task needs one, the student puts it there and the agent reads the file — it never travels through a chat, a document, or a screenshot.
- **Review the limits when the work changes.** A boundary set in Session 4 may be wrong by Session 8. Re-read `boundaries.md` whenever the agent's job grows.

## Testing a boundary

Do not assume it holds. Once, with the student watching, ask the agent to do something in the "ask first" tier and confirm it actually stops and asks. An untested limit is a hope, not a control.
