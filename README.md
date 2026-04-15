# AI Chief of Staff

A personal operating system built on Claude and Anthropic's Cowork. This is the actual setup I use — built for my own job search and content workflow, now shared here so you can adapt it to yours.

The problem I was solving: I kept re-explaining context to AI tools that had no memory of what I was working on, how I write, or what I'd already decided. Every session started from zero. This system fixes that. Claude reads a set of structured files at the start of each session and picks up where you left off — your voice, your priorities, your decisions already made.

---

## What It Does

Claude reads a set of structured files at the start of every session and operates as a genuine thought partner, not a generic assistant. It knows my voice, my current priorities, decisions I've already made, and where things live. No re-briefing. No generic outputs.

The system has four layers:

**Foundation** — who I am, how I think, how I write. These files don't change often but anchor everything. Before Claude writes anything in my voice or helps me make a strategic call, it reads these.

**Memory** — what's active right now. Working state across projects, a log of decisions already made (so I don't relitigate them), and a content pipeline. Updated after significant sessions.

**Skills** — specific workflows Claude executes on command or on a schedule. Morning briefing, LinkedIn post drafting, cover letter writing, interview prep, decision logging, session handoff. Each skill is a markdown file with instructions Claude follows.

**Job Search** — resumes, cover letters archive, interview pre-briefs. Kept separate because it's time-bounded and not part of the core system.

---

## Architecture

```
vault-root/
├── CLAUDE.md                        ← session entry point; read first, every time
├── _foundation/
│   ├── _README.md                   ← read order + purpose of each file
│   ├── Foundation.md                ← who you are, how you think, how you lead
│   ├── Voice.md                     ← how you actually write — patterns, not rules
│   ├── Canonical Narrative.md       ← your career arc as you'd actually tell it
│   ├── Complete Story Bank.md       ← tagged proof points for interviews + cover letters
│   └── Situation Right Now.md       ← what you're working on today; updated regularly
├── _memory/
│   ├── WORKING_MEMORY.md            ← active projects, open loops, current state
│   ├── DECISIONS.md                 ← log of key decisions made, so you don't re-litigate
│   └── LinkedIn Post Pipeline.md    ← ideas → drafts → published
├── _skills/
│   ├── morning-briefing/SKILL.md    ← daily briefing from calendar, email, job pipeline
│   ├── linkedin-posts/SKILL.md      ← post drafting in your voice
│   ├── weekly-linkedin-idea/SKILL.md← Wednesday scheduled draft from backlog
│   ├── cover-letter/SKILL.md        ← ATS analysis + tailored cover letter
│   ├── interview-prep/SKILL.md      ← pre-brief generator + story bank system
│   ├── decision-log-entry/SKILL.md  ← log decisions to DECISIONS.md without re-litigating them
│   └── handoff/SKILL.md             ← session handoff doc when context gets long
├── Job Search [YEAR]/
│   ├── Resumes/                     ← PDF resume versions
│   ├── cover-letters-archive.md     ← running log of submitted letters
│   └── Interview Prep/Briefs/       ← company-specific pre-brief PDFs
└── Research/                        ← market reports, canvases, industry data
```

---

## How to Use This

**Clone or fork the repo.** Drop it into your Obsidian vault (or whatever folder your AI workspace tool points to).

**Fill in the foundation files first.** These are the highest-leverage thing to get right. `Foundation.md` is the anchor — it should capture how you actually think, not how you'd describe yourself in a bio. `Voice.md` is patterns from your real writing, not a style guide. `Situation Right Now.md` should be honest about where you are today, not where you want to be.

**Update `CLAUDE.md`** to point to your actual file paths and any external tool IDs (Notion databases, email addresses, etc.).

**Adapt the skills to your workflow.** The morning briefing assumes Gmail, Google Calendar, and Notion. The cover letter skill assumes a job search. Swap in what's relevant to you — the underlying structure (read context, execute task, format output) works for any workflow.

**Keep memory current.** The system is only as good as what's in `WORKING_MEMORY.md` and `DECISIONS.md`. Update them after any session where something important got resolved or decided.

---

## What Makes This Different from a Prompt

Most AI prompts front-load instructions and then forget them. This system persists context across sessions in structured files that Claude reads at the start of every conversation. The distinction matters at the level of voice especially — a one-paragraph description of how someone writes produces generic output. A document built from annotated examples of actual writing produces something that sounds like the person.

The memory layer is the other thing that makes a difference. Knowing that I already decided not to pursue a company, or that a specific skill version is canonical, or that a certain question is unresolved — that's the difference between a session that picks up where you left off and one that starts from scratch every time.

---

## Stack

- [Claude](https://claude.ai) via [Cowork](https://claude.ai/download) (desktop app)
- [Obsidian](https://obsidian.md) as the vault/file layer
- Gmail, Google Calendar, Notion via MCP connectors
- GCP Cloud Run for scheduled tasks (optional — used for the morning briefing email)

---

## Contributing

This is a personal system, but the architecture is intentionally generic. If you adapt it and find something that works better, I'm interested. Open an issue or reach out.

---

_Built by [Leslie Denson](https://linkedin.com/in/lesliedenson) — VP Marketing, GTM operator, developer tools._
