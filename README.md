<div align="center">

# ELI5

Explains hard topics in plain language with analogies while keeping full factual accuracy.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

## Overview

- **Fact-first verification:** Verifies numbers, dates, durations, and attributions via web search or calculation before drafting; never fills gaps from memory.
- **Layered explanations:** Combines core intuition with only the layers that add understanding: mechanism, worked example, analogy, where the analogy breaks, inline vocabulary, and boundaries/misconceptions.
- **Age & language adaptive:** Adjusts vocabulary and abstraction level (ages 5–8, 9–17, or adult) without sacrificing accuracy, and always replies in the user's language.

- **Honest about gaps:** Without a search tool, or with conflicting sources, unverified numbers are left out or flagged.
- **Useful follow-ups:** "Explain better" changes the thing that did not land instead of rewording the same answer.

## Size Budgets

| Situation | Default ceiling |
| --- | --- |
| Simple concept | 150 words |
| Typical topic | 250 words |
| Mechanism-heavy / multi-part | 350 words |
| Ages 5 to 8 | 130 words |
| Follow-up ("explain better") | ≤ previous answer |

## Triggers

Activates on requests to simplify or clarify: `ELI5`, `"explain simpler"`, `"I don't get it"`, `"me explique melhor"`, `"não entendi"`.

## Try it

| You say | You get |
| --- | --- |
| `ELI5: how does a vaccine work?` | Core idea, mechanism and the common misconception, with facts checked |
| `me explique melhor juros compostos` | A worked example in Portuguese |

**Not for:** cases where you want a long technical reference instead of an explanation.

## Install

```bash
# Claude Code
git clone https://github.com/ludotexe/eli5.git ~/.claude/skills/eli5
# Other agents that read ~/.agents/skills
git clone https://github.com/ludotexe/eli5.git ~/.agents/skills/eli5
```

## License

MIT — [ludotexe](https://github.com/ludotexe)

---

<div align="center">

[All my skills](https://github.com/ludotexe/skills)

</div>
