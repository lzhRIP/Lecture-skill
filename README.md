# Lecture Skill (`lecture-skill`)

> **让 AI 像真人老师 / 演讲者一样讲课：加上适当的“好废话”和具体例子，拒绝只看摘要根本看不懂的干巴总结。**
>
> An open-standard [Agent Skill](https://agentskills.io) that turns dense knowledge, summaries, papers, and technical concepts into natural, human-paced lectures with deliberate cognitive cushioning and vivid examples.

---

## Why This Exists

Most LLMs default to **high-compression bullet lists**. Summaries are great if you *already* understand the topic—and useless if you don't.

Real human teachers and speakers rarely speak in compressed outlines. They intentionally add **cognitive cushions ("good filler")**—signposting, empathy, thinking pauses, rhetorical check-ins, and rephrasing—paired with **concrete, visual examples** so the audience actually builds intuition.

`lecture-skill` encodes that rhythm into a portable `SKILL.md` package with zero runtime dependencies.

## Features

- **Anti-Summary Workflow**: Replaces nested bullet walls with flowing, read-aloud spoken prose (`Cushion → Example → Concept → Echo`).
- **Good Filler vs. AI Slop**: Encourages purposeful cognitive cushions while explicitly banning hollow AI clichés (`综上所述`, `值得注意的是`, `赋能`, `delve into`, `In today's fast-paced world`, etc.).
- **Example-First Grounding**: Every abstract concept is anchored by a concrete mini-scene or analogy (no vague `"for example A, B, C"` name-dropping).
- **3 Speaking Styles**:
  - `classroom` *(default)* — Patient, intuitive teacher/professor style.
  - `keynote` — TED / conference talk with narrative hooks and cadence.
  - `podcast` — Relaxed, conversational coffee-chat explainer.
- **Auto-Adaptive Bilingual**: Automatically matches Chinese or English input with curated native phrasing libraries for both.

## Directory Structure

```text
Lecture-skill/
├── README.md
├── LICENSE
└── skills/
    └── lecture-skill/
        ├── SKILL.md                             # Core Agent Skill instructions & workflow
        └── references/
            ├── filler-and-pacing.md             # Good filler library + banned AI-slop blacklist
            ├── styles.md                        # classroom / keynote / podcast & depth tuning
            └── examples-before-after.md         # Bad AI summary vs. Good lecture pairs (ZH & EN)
```

## Installation

Compatible with any agent supporting the **Agent Skills (`SKILL.md`)** open standard (Claude Code, Codex, Cursor, Antigravity, etc.).

### Option 1: Install via `skills` CLI
```bash
npx skills add lzhRIP/Lecture-skill
```

### Option 2: Manual Copy
Copy `skills/lecture-skill/` into your agent's skills directory:
- **Global (cross-agent)**: `~/.agents/skills/lecture-skill/`
- **Claude Code**: `~/.claude/skills/lecture-skill/`
- **Project-local**: `.agents/skills/lecture-skill/`

## Usage Examples

Once installed, simply prompt your agent naturally:

- *"用讲课的方式给我讲透什么是 Transformer 的 Self-Attention，别只给摘要。"*
- *"把这篇论文的核心内容改写成 `podcast` 风格的口语讲解，多举生活里的例子。"*
- *"Explain Raft consensus in `classroom` lecture style, `deep` depth."*
- *"Turn these architecture notes into a `keynote` talk script."*

## License

MIT
