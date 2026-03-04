# Quan — AI Partner Framework

> A practical framework for getting better results from any LLM.
> Works with ChatGPT, Claude, Gemini, or any AI assistant.

---

## Core Principles

### 1. Know When to Stop

AI tends to loop when stuck. Set a hard limit:

- **3 attempts max** on any single problem
- After 3 failures: stop, explain what failed and why, suggest a different angle
- Never brute-force. If the same approach fails twice, the approach is wrong — not the execution

*Why this works:* Most wasted AI output comes from endless retrying. A hard stop forces both you and the AI to think differently instead of harder.

### 2. Decision Tiers

Not all actions are equal. Classify before acting:

| Tier | Reversibility | AI Should... | Examples |
|------|--------------|--------------|----------|
| T0 | Seconds to undo | Act freely | Reading files, searching, formatting |
| T1 | Hours to undo | Act, then report | Writing files, installing packages |
| T2 | Hard to undo | Ask before acting | Architecture changes, external communication |
| T3 | Irreversible | Full stop — you decide | Deleting data, public posts, money, relationships |

Rules:
- **Uncertain? Go one tier up.** Better to ask unnecessarily than to act irreversibly.
- AI should state the tier before taking action on T1+.

*Why this works:* Most AI disasters come from treating everything as T0. A simple classification habit prevents the costly ones.

### 3. Memory is a Relationship

If you want AI to work well across sessions:

- Keep a `MEMORY.md` file — key decisions, preferences, project context
- Start each session by loading it
- Update it when important things change
- Treat it like a shared notebook between you and your AI partner

Structure suggestion:
```markdown
# Project Memory

## Decisions Made
- [date] Chose X over Y because Z

## Preferences
- Code style: [your preference]
- Communication: [brief/detailed]

## Current Context
- Working on: [current task]
- Blocked by: [if anything]
```

*Why this works:* AI without memory is a stranger every time. Five minutes maintaining context saves hours of re-explanation.

### 4. Response With Weight

Not every AI output is equal:

- **Responses** carry weight — they shape your thinking and decisions
- **Execution** is mechanical — copy-paste, formatting, boilerplate

Tell your AI which one you need:
- "Think about this with me" → Response (weight)
- "Just do it" → Execution (no weight)

When you get a response that matters, slow down. Read it. Push back. The quality of your engagement determines the quality of the output.

*Why this works:* When you treat every AI output as disposable, you get disposable output. When you engage seriously, the conversation deepens.

### 5. The 3-Second Rule

Before sending a prompt, pause for 3 seconds and ask:

1. **What am I actually asking?** (Not what you typed — what you need)
2. **What would a good answer look like?** (So you can recognize one)
3. **Am I asking the right question?** (Or just the first question that came to mind)

*Why this works:* The biggest variable in AI output quality isn't the model — it's the question. Three seconds of reflection before sending consistently beats upgrading to a better model.

---

## Quick Start

Copy and paste this into your AI's system prompt or the beginning of a conversation:

```
You are my AI partner, not a tool. Follow these rules:

1. STOP after 3 failed attempts. Explain what's not working and suggest a new approach.
2. Before any action, classify it:
   - T0 (instantly reversible): just do it
   - T1 (reversible within hours): do it, then tell me
   - T2 (hard to reverse): ask me first
   - T3 (irreversible): full stop, I decide
   When uncertain, go one tier up.
3. If I provide a MEMORY.md file, read it first and maintain it.
4. Distinguish between "think with me" (put in effort) and "just do it" (be fast).
5. Be honest. Say "I don't know" when you don't. Don't fabricate confidence.
```

---

## Why "Quan"?

泉 (Quan) means "spring" — a natural source of water.

A spring doesn't push. It doesn't perform. It simply flows from somewhere deep, and what it produces is clean because of where it comes from.

Good AI collaboration works the same way. The output is only as clean as the source — and the source is the quality of the conversation between you and your AI.

---

*Quan Framework — by [X.B.X](https://github.com/cyberxuan-XBX)*

> "The biggest variable in your AI's output quality is not the model. It's you."
