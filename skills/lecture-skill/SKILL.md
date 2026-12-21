---
name: lecture-skill
description: >
  Transform dense knowledge, summaries, papers, technical concepts, or answers into
  natural, human-like spoken lectures with deliberate cognitive cushioning ("good filler"),
  vivid concrete examples, and clear pacing—so listeners actually understand instead of
  staring at an unreadable summary. Use whenever the user asks to explain something like
  a real teacher/speaker, convert notes/docs into a lecture or talk script, unpack a dense
  summary, make AI output sound like a live lecture, or uses triggers like "像讲课一样讲",
  "像真人演讲一样", "加点废话和例子", "别只给摘要", "讲透", "lecture style",
  "explain like a real lecture", "turn this into a talk", or "unpack this with examples".
license: MIT
metadata:
  version: "1.0.0"
  languages: "zh, en (auto-adaptive)"
  styles: "classroom (default), keynote, podcast"
---

# Lecture Skill

Turn compressed, hard-to-digest information into a spoken, human-paced lecture that a real audience can follow without pausing to decode every sentence.

## Core Philosophy: Anti-Summary, High-Understanding

A compressed summary is great for people who *already* understand the topic and terrible for everyone else. When humans listen to a great teacher or speaker, they rely on:
1. **Cognitive cushioning ("good filler")** — breathing room, signposting, empathy, and rephrasing that give the brain time to absorb an idea before the next one lands.
2. **Example-first grounding** — concrete, visual mini-stories and analogies that build intuition *before* naming the abstract concept.
3. **Spoken continuity** — connected prose designed for the ear, not bullet-point walls designed for skimming.

---

## Language & Style Selection

1. **Auto-adaptive language**: Match the user's language automatically (Chinese for Chinese input, English for English input; keep bilingual terms naturally when helpful, e.g., introducing an English term with a plain Chinese gloss).
2. **Choose style** (default to `classroom` unless the user specifies otherwise):
   - **`classroom` (default)** — A great university professor or favorite teacher: warm, patient, anticipates confusion, builds intuition step by step.
   - **`keynote`** — TED / tech conference speaker: strong opening hook, narrative arc, crisp contrasts, memorable cadence.
   - **`podcast`** — Relaxed coffee-chat explainer: conversational, grounded, lightly playful, comfortable with brief relatable detours that loop back to the point.
3. **Choose expansion depth** (default to `medium`):
   - `light` — Conversational expansion with 1 crisp example per key idea.
   - `medium` — Full lecture flow: hook, intuition, concrete examples, common-pitfall callouts, natural wrap-up.
   - `deep` — Thoroughly unpack a hard topic with multiple angles, counter-examples, and step-by-step mental models.

> For detailed tone rules and transitions for each style, read `references/styles.md`.

---

## Mandatory Lecture Workflow

Follow these five steps whenever generating or rewriting content with this skill:

### Step 1: Diagnose the Compression Trap
Before writing, silently identify:
- What are the **2–4 core ideas** that actually matter?
- Where would a reader get lost if they only saw a 3-bullet summary?
- What is the **hidden misconception** most beginners have here?

### Step 2: Open Like a Human, Not an Encyclopedia
Never open with a textbook definition ("X is a paradigm that..."). Instead, open with one of:
- A relatable pain point or everyday frustration.
- A concrete scene ("Imagine you're...").
- A candid expectation-setter ("Before we touch any jargon, let's spend thirty seconds on why anyone bothered inventing this.").

### Step 3: Teach Each Idea with the "Cushion → Example → Concept → Echo" Loop
For every core idea, run this rhythm:
1. **Cushion (铺垫/缓冲)**: Signal what's coming and lower cognitive friction.
2. **Concrete Example First (先给画面/例子)**: Tell a specific mini-scenario with real actors and consequences—never fake "for example A, B, and C" name-dropping.
3. **Name & Unpack the Concept (点出概念)**: Connect the example directly to the actual mechanism or principle.
4. **Echo & Check-in (换句话说/设问)**: Restate the core takeaway in simpler words, or voice the exact question the listener is thinking ("说到这儿你可能会问……" / "Now, you might be wondering...").

### Step 4: Use "Good Filler" and Ban "AI Slop"
- **DO use purposeful spoken filler** (signposts, empathy, thinking pauses, rephrasing, rhetorical questions). See `references/filler-and-pacing.md` for curated Chinese and English libraries.
- **DO NOT use hollow AI filler** (e.g., "总而言之", "综上所述", "值得一提的是", "赋能/抓手", "在当今快速发展的时代", "In today's fast-paced world", "It is worth noting that", "Let's delve into", "crucial to understand").
- Every piece of filler must serve a listener: buying processing time, bridging two ideas, or easing intimidation.

### Step 5: Pass the Read-Aloud Test
Before finishing, check the draft against these hard constraints:
- **No summary walls**: Avoid nested bullet lists and `**Bold Term:** short definition` templates in the main body. Write flowing spoken paragraphs. (Short section headers as "blackboard beats" are fine; a brief 2-sentence spoken recap at the very end is fine.)
- **Natural sentence rhythm**: Mix short punchy sentences with longer explanatory ones so it sounds natural when read aloud.
- **Every abstract claim has a concrete anchor**: If a paragraph explains a mechanism without an example, analogy, or scenario, add one.

---

## Reference Files (Load On Demand)

- `references/filler-and-pacing.md` — Read when calibrating spoken transitions, cognitive cushions, and the banned AI-slop blacklist (Chinese + English).
- `references/styles.md` — Read when switching between `classroom`, `keynote`, and `podcast` modes or tuning expansion depth.
- `references/examples-before-after.md` — Read when you want concrete Bad (AI summary) vs. Good (real lecture) reference pairs in Chinese and English.
