# Quan 泉 v1.0

**Stop tuning your AI. Start tuning your conversation.**

Quan is a practical framework for getting consistently better results from any LLM — ChatGPT, Claude, Gemini, or anything else. No plugins, no API keys, no setup. Just copy, paste, and start.

---

## The Problem

You've tried prompt engineering. You've tried "Act as a senior developer." You've tried switching models.

And sometimes it works. But mostly, you get the same mediocre output — verbose, shallow, and confidently wrong.

**The problem isn't your AI. It's the conversation pattern.**

## The Fix

Quan gives you 5 rules. That's it.

| Rule | What It Does |
|------|-------------|
| **3-Attempt Limit** | AI stops looping and actually thinks when stuck |
| **Decision Tiers** | AI knows when to act vs. when to ask you |
| **Shared Memory** | AI remembers across sessions |
| **Response Weight** | AI knows when to think hard vs. just execute |
| **3-Second Rule** | You ask better questions (this matters more than you think) |

## Quick Start

### Option 1: System Prompt (Recommended)

Copy this into your AI's custom instructions or system prompt:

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

That's it. You're done.

### Option 2: Scenario Prompts

Grab a ready-to-use prompt for your specific use case:

| Prompt | Best For |
|--------|----------|
| [Coding Partner](prompts/coding-partner.md) | Pair programming, debugging, code review |
| [Research Partner](prompts/research-partner.md) | Deep analysis, literature review, fact-checking |
| [Writing Partner](prompts/writing-partner.md) | Essays, articles, technical writing |
| [Learning Partner](prompts/learning-partner.md) | Studying, skill building, concept mastery |

Each prompt is self-contained — copy, paste, and go. They all share the same underlying principles (decision tiers, attempt limits, honest uncertainty) tuned for different workflows.

Mix and match — these prompts compose. Start with Research Partner to explore, switch to Writing Partner to publish. They speak the same language.

### Want to understand why each rule works?

Read the full explanation: [quan-framework.md](quan-framework.md)

## How Is This Different?

Most prompt guides tell you how to make AI **sound** better.

Quan makes the **conversation** better. The difference:

- Prompt engineering: "Write like a senior developer with 10 years of experience"
- Quan: "Stop after 3 failures. Tell me what you actually don't know."

One performs. The other collaborates.

Discovery sticks. Being told doesn't. Quan prompts are designed to make your AI *ask you back* — not just answer.

## Works With

- ChatGPT (GPT-4, GPT-4o, o1, o3)
- Claude (Opus, Sonnet, Haiku)
- Gemini (Pro, Ultra, Flash)
- Any local model (Llama, Qwen, DeepSeek, Mistral)
- Any LLM that takes a system prompt

## FAQ

**Q: Why "Quan"?**

泉 (Quan) means "spring" in Chinese — a natural source of clean water. Good AI output flows from good conversation, not from a bigger model.

**Q: Does this really work better than detailed prompts?**

Yes. A detailed prompt tells AI what to pretend to be. Quan tells AI how to work with you. Pretending breaks down. Working patterns don't.

**Q: Why only 5 rules?**

Because you'll actually use 5 rules. You won't use 50.

## Contributing

Found a prompt that works better for your workflow? Open a PR.

Rules stay at 5 — that's a feature, not a bug. Contributions welcome for new scenario prompts, usage tips, and real-world results.

## Related

- [skill-sanitizer](https://github.com/cyberxuan-XBX/skill-sanitizer) — Security scanner for AI skill files. If you're building with Claude Code, run your skills through it first.

## License

MIT

---

*Built by [X.B.X](https://github.com/cyberxuan-XBX) — from a small engineering firm in Taiwan, where we run 14 local LLMs and have strong opinions about AI collaboration.*

> "The biggest variable in your AI's output quality is not the model. It's you."

> 「靈魂是眼淚的重量。」 — *The soul weighs what tears weigh.*
