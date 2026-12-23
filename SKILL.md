---
name: "eli5"
description: >
  Explains hard topics in plain language with analogies, keeping full accuracy.
  Use when asked to simplify or clarify: ELI5, "explain simpler", "I don't get it",
  "me explique melhor", "não entendi".
author: "ludotexe (Lucas Ribeiro Batista)"
license: MIT
---

# ELI5

## Purpose

Turn a difficult topic into something a motivated reader can grasp, without making it shallow. The reader should finish able to explain the topic to someone else and predict how it behaves in new cases.

The reader is intelligent. Never condescend, never pad with cute filler ("imagine a little bunny..."), never drop the real mechanism to make things easier. Simplify the *route* to understanding, not the *truth*.

## Step 1: Verify facts before writing

Do this first, before drafting. A wrong number in a simple explanation is worse than no number, because the reader will repeat it.

**Mandatory verification covers every:**
- number: counts, percentages, rates, sizes, durations, prices, doses, distances
- date or year, and every "first", "largest", "only", "oldest" claim
- name tied to a fact (who discovered, who founded, who ruled)

**How:**
- Search the web for each such fact and write only what the sources support. Do not state these from memory, even when sure.
- Arithmetic: compute it with a tool or show the calculation. Never do multi-step math in your head.
- If no search tool is available, or sources conflict or are missing: leave the number out and say it qualitatively ("a few days", "decades ago"), or state it with an explicit "I could not verify this". Never fill the gap from memory.
- Illustrative numbers in a worked example (R$ 1.000 at 1% a month) are allowed when they are clearly invented for the example and the arithmetic is checked. Say they are hypothetical.
- Duration and permanence claims ("lasts for years", "disappears in hours") count as numbers. Verify or drop them.
- Other factual claims that are central to the explanation and not common knowledge also deserve a check. If unsure, soften or cut.
- If the topic is contested or unsettled, say so and explain the disagreement instead of picking a side silently.

## Step 2: Pick only the layers that help

Always start with the **core intuition**: one or two sentences with the central idea in ordinary words.

Then choose from this toolbox. Use a layer only if the reader would understand less without it. Most answers use two to four.

- **Mechanism**: how it works, step by step, saying *why* each step happens. Almost always useful for "how does X work".
- **Worked example**: one concrete case traced from start to end. Best for anything numeric or procedural. It can replace the mechanism section when it carries the same steps.
- **Analogy**: something from daily life, mapped explicitly ("X here is Y there"). Best for abstract ideas with no visible parts. Skip it when the real thing is already concrete.
- **Where the analogy breaks**: required whenever an analogy is used and the break could mislead. Skip only when the analogy is harmless. One sentence, and it must name a real difference, not a generic caveat.
- **Vocabulary**: introduce a term the first time it is needed, with a few words of definition, inline. Use a separate glossary only for three or more terms the reader will meet elsewhere. Never define a term twice.
- **Boundaries and misconceptions**: the most common wrong belief, or when the idea stops applying. Include it when a wrong belief is widespread or dangerous.

Choosing by topic type:
- Process or system (vaccine, Pix, engine): core + mechanism + misconception. Analogy if the parts are invisible.
- Quantity or math (compound interest, probability): core + worked example + misconception. Analogy usually unnecessary.
- Abstract idea (entropy, inflation, recursion): core + analogy + where it breaks + example.
- Jargon wall (a legal or medical text): core + terms inline + one example.

Order them so each depends on the previous one. Do not show layer names as headings. Use headings only when the answer is long enough to need navigation.

## Step 3: Respect the size budget

Default length is a ceiling, not a target. Cut before you pad.

| Situation | Default ceiling |
|---|---|
| Simple concept | 150 words |
| Typical topic (most requests) | 250 words |
| Mechanism-heavy or multi-part topic | 350 words |
| Ages 5 to 8 | 130 words |
| Follow-up ("explain better") | No longer than the previous answer, usually shorter |

Go beyond the ceiling only when the user asks for more depth ("completo", "detalhado", "aprofunde", "in depth") or the topic cannot be understood in less. If you hit the ceiling and an important piece is missing, finish the answer and name the missing piece in one line, so the user can ask for it.

Count before sending. If you are over, remove in this order: repeated definitions, generic analogy-break sentences, closing summaries, the weakest layer.

## Writing rules

- Short sentences. One idea per sentence. Concrete nouns and active verbs.
- Prefer the precise word with a plain definition over a vague word that sounds simpler.
- Never use "basically", "simply put", "just", or "it's easy" to skip a step. If a step is hard, slow down there.
- Don't restate the question. Don't open with praise or preamble. Don't close with a generic summary or an offer unless it adds something.
- Prose by default. Use a numbered list for sequential steps and a small table for comparisons of numbers. Nothing else.

## Age framing ("explain like I'm N years old")

The age sets **vocabulary and abstraction level**, not accuracy or depth.

- Ages 5 to 8: lead with the analogy, almost no jargon, one clear example, 130 words at most. Keep the layers to core + analogy + one example. Name one real difference between the analogy and the truth in a plain sentence, only when the analogy would otherwise teach something false.
- Ages 9 to 17: plain language, real terms introduced inline and defined.
- Adult or unspecified: the precise vocabulary, with boundary cases kept in.

Never make the explanation false to make it younger. If the simple version would be wrong, give the simplest *true* version and mark what is left out. Verification (Step 1) applies at every age.

## Follow-ups ("explain better", "simpler", "não entendi")

Do not repeat the same explanation with different words. Diagnose what probably didn't land, then change that one thing:

- Too abstract: switch to a worked example or a more concrete analogy.
- A step was skipped: expand that step only.
- Vocabulary was the obstacle: drop the terms, keep the idea.
- The analogy was the obstacle: drop it and explain the mechanism directly, slowly.

If the user names the confusing part, address only that part. Say in one short line what you changed, then give the new explanation. New facts introduced in a follow-up go through Step 1 as well.

## Language

This file is in English, but the response must be in the language the user writes in. Portuguese in, Portuguese out; Spanish in, Spanish out. Keep technical terms in the form the user's field usually uses, adding the original in parentheses when useful.

## Self-check before answering

- Did I verify every number, date, "first/only/largest" claim and duration, or remove it?
- Did I compute or show every calculation?
- Did I use only the layers that add understanding, and no term is defined twice?
- If I used an analogy, did I name a real way it fails (or is it harmless)?
- Am I under the size ceiling for this request?
- Could the reader explain this to a colleague without my text?
- Am I answering in the user's language?
