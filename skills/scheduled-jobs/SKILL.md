---
name: scheduled-jobs
description: "Use when a task should run on its own and report back."
---

# Work that runs without you

A scheduled job is a task the agent runs on a timetable, whether or not the laptop is open and whether or not the student remembered. This is the point where the agent stops being a tool they pick up and starts being one that works for them.

## When to schedule

Schedule a task when it is **all three**:

1. **Repetitive** — it happens on a rhythm (daily, weekly, every Monday morning).
2. **Bounded** — you can say exactly what "done" looks like.
3. **Worth interrupting someone for** — the output is something they will read.

If it is not worth reading, do not schedule it. A routine nobody reads is a routine that fails silently for a month.

## Create one

```bash
hermes cron create '0 9 * * 1' "Summarise anything new in ~/agent-workspace/inbox and write it to ~/agent-workspace/output/weekly.md" --name "Weekly summary" --deliver local
```

- The first argument is the schedule: `0 9 * * 1` is 09:00 every Monday.
- `--deliver` says where the result goes. `local` writes it to a file; a platform name (e.g. `telegram`) sends it to them.
- `--paused` creates the job without starting it. **Use it the first time**, then `hermes cron resume <job>` once the student has read what it will do.

## Manage them

```bash
hermes cron list                 # what is scheduled
hermes cron runs <job>           # what actually happened, run by run
hermes cron pause <job>          # stop it without losing the definition
hermes cron doctor               # health check across all jobs
```

## Rules

- **Start paused.** Nothing runs unattended until the student has read the job and agreed to it.
- **Deliver somewhere they will see.** A job that writes to a file nobody opens is not working.
- **Make it safe to run twice.** If it runs late or twice, nothing should break. Never have a scheduled job send something to a customer without a human reading it first.
- **Check it ran.** Look at `hermes cron runs` in the first week. The failure mode of automation is silence, not errors.
- **Pin the timezone when the time matters.** Otherwise the job follows whatever timezone the machine is in.
- **Never schedule anything that spends money or contacts a customer without the student's explicit sign-off**, in writing, in `boundaries.md`.
- **Write down why it exists.** A job with no stated purpose gets deleted in six months by someone who cannot tell whether it matters.
