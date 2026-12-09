---
name: handover
description: "Use when documenting the agent so it can be operated or handed on."
---

# Handover

The last session's job is to make the system survivable without the person who built it. That means writing down what exists, what it costs, how to stop it, and what to do when it breaks.

## The handover file

Write it to `~/agent-workspace/notes/handover.md`. Someone competent who has never seen this system should be able to operate it from this file alone.

```markdown
# <Business> — agent handover
Last updated: <date>

## What this system does
One paragraph, plain language. What it is for.

## What it is made of
| Piece | Where it lives | What it does |
|---|---|---|
| The agent | `~/.hermes/` | ... |
| Skills | `~/.hermes/skills/` | ... |
| The workspace | `~/agent-workspace/` | ... |
| Scheduled jobs | `hermes cron list` | ... |
| Channels | (Telegram, etc.) | ... |

## What it costs
Model usage, any subscriptions, any per-message fees. A monthly figure.

## How to stop it
Every way to turn it off, in order of severity — pause the jobs, stop the
gateway, uninstall. Include this even if nobody ever needs it.

## How to update it
## When it breaks
The three things that go wrong most often and what to do.

## What is NOT automated
The things a human still does. This matters more than the rest — it is the
list of what breaks first when someone leaves.

## Who owns it
Name, contact, and where the credentials are held (never the credentials
themselves).
```

## Rules

- **Write it for a stranger.** Not for the student next week — for whoever inherits it.
- **Include the costs.** An undocumented running cost is the most common way a system like this gets shut down in a panic.
- **Include how to stop it.** Someone must be able to turn it off at 2am without reading the code.
- **Name the credentials' location, never the values.** "In the password manager under X" — never the key itself.
- **List what is still manual.** That list is the honest measure of how much has actually been automated.
- **Date it, and say who wrote it.** An undated handover is assumed current when it is not.
- **Re-read it before anything changes hands.** A handover document that has drifted is worse than none.
