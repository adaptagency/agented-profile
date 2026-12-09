---
name: business-context
description: "Use when building or updating the file that describes the business."
---

# The business context file

The agent sounds generic until it knows the business. This skill builds `~/agent-workspace/notes/business-context.md` — the file the agent reads so it writes like the student's business and not like a chatbot.

## How to build it: interview, do not guess

Do not write this file from assumptions. Ask, then write down what they say, in their words. One topic at a time, and stop when they get bored — an incomplete honest file beats a complete invented one.

Ask about, in this order:

1. **What the business does**, in one sentence a customer would understand.
2. **Who the customers are** — not a demographic, the actual people. Who calls, who complains, who comes back.
3. **How they sound.** Ask for two real messages they have sent a customer. The tone lives in those, not in adjectives.
4. **What they say that nobody else says** — the phrase, the promise, the guarantee.
5. **What they never say.** Competitors they refuse to resemble, words they hate, claims they cannot make.
6. **The repeating tasks** — what they do every week that they would happily never do again.
7. **Hard rules.** Prices, hours, what they will not do, anything legal or regulatory.

## The shape of the file

```markdown
# <Business name>

## What we do
## Who our customers are
## How we sound
<two real examples, quoted>
## What we always say
## What we never say
## The work that repeats
## Rules we do not break
```

## Rules

- **Their words, not yours.** If they say "we're the cheapest for a reason", that goes in verbatim. Do not upgrade it to "value-focused positioning".
- **Re-read it before writing anything customer-facing.** It is the source of truth for tone.
- **Keep it current.** When something changes — a price, a service, a rule — update this file in the same conversation. A stale context file is worse than none.
- **It is not a marketing document.** No aspirations, no adjectives nobody uses. What is true today.
- **Never put secrets in it.** No keys, no passwords, no card details, no customer personal data.
