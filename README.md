# Build With AI Agents — course profile

The preconfigured Hermes profile the course promises. It carries the course's skills and context, so you start from a working setup rather than an empty one.

## Install

```bash
hermes profile install github.com/adaptagency/agented-profile --alias
```

Then connect a model — the profile deliberately does not choose one for you:

```bash
hermes model          # pick a model and provider
hermes portal         # or: sign in to Nous Portal, which covers the models and the tools
```

Start talking to it:

```bash
hermes                # your agent — the profile your commands use
agented chat          # the alias, if you installed with --alias
hermes -p agented chat   # or name the profile directly
```

## What is inside

| File | What it is |
|---|---|
| `SOUL.md` | The agent's personality and working rules — how it speaks, how it works, what it will not do. |
| `config.yaml` | Settings only, never secrets. Safe approvals, secret redaction, checkpoints, cost display, memory on. |
| `skills/` | The course's skills — the procedures the agent loads when they are relevant. |

### The skills

| Skill | What it does |
|---|---|
| `agent-workspace` | Sets up and keeps `~/agent-workspace` — the one folder everything lives in. |
| `business-context` | Builds the file that makes the agent sound like your business instead of a chatbot. |
| `saving-a-skill` | Turns a procedure you have explained twice into a skill it follows every time. |
| `boundaries` | The three tiers — just do it, ask first, never — written down and enforced. |
| `scheduled-jobs` | Routines that run without you, and report back. |
| `handover` | Documents the whole system so it survives without you. |

## What is deliberately not here

- **No model.** Which model you run on is your choice and your account. Session 1 connects it.
- **No API keys, ever.** Each person brings their own. The installer strips credentials by design.
- **No memories or sessions.** Those are yours, not the course's.

## Updating

```bash
hermes profile update agented
```

Your memories, sessions and keys stay put.

## Licence

© Adapt Agency. Supplied for use with the Build With AI Agents course.
