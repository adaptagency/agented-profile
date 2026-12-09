---
name: saving-a-skill
description: "Use when the student repeats a procedure and wants it kept."
---

# Saving a skill

A skill is a procedure the agent writes down once and follows every time after. This is how the student stops re-explaining the same task. It is the difference between an agent that forgets and one that gets better.

## When to save one

Save when **all three** are true:

1. The student has now explained the same procedure **more than once**.
2. It has a **stable shape** — same steps, even if the inputs change.
3. Getting it wrong has a cost (a real message goes out, money moves, a file gets overwritten).

If it has only happened once, do not save it yet. Wait for the second time.

## How to write one

Skills live in `~/.hermes/skills/<name>/SKILL.md`. Write the frontmatter, then the procedure:

```markdown
---
name: weekly-supplier-order
description: "Use when placing the weekly order with our main supplier."
---

# Weekly supplier order

## When this runs
## Steps
1. ...
## Rules
- Never order more than X without asking.
## What good looks like
```

## Rules

- **Write the procedure, not the story.** Steps and rules. No "we decided in March that…".
- **One skill, one job.** If it needs "and" in the name, it is two skills.
- **Say what to do when it goes wrong.** A skill that only describes the happy path will fail quietly the first time reality intervenes.
- **State the limits explicitly** — what the agent must ask before doing. This is where the student's boundaries get enforced every time, without them having to remember.
- **Write down the lesson, not the incident.** "Ask before ordering more than X" — not "on 3 March the order was too big".
- **Keep it short.** If it is longer than a page, it is doing too much.
- **Tell the student it now exists**, in one sentence, and where to find it.

## Improving one

When a skill misfires, fix the skill rather than correcting the agent each time. Add the missing rule. That is the whole point of the mechanism.
