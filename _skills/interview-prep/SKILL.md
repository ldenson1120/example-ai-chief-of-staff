---
name: interview-prep
description: >
  Full interview preparation system. Trigger whenever the user mentions an upcoming
  interview, shares a job description they're interviewing for, wants to prep for a
  specific company or person, wants to practice answering interview questions, or says
  anything like "I have an interview with..." or "help me prep for..."
---

# Interview Prep Skill

## How to Use This Skill

This skill has two operating modes:

**Build mode** — Use when there's no interview imminent but the user wants to strengthen their story bank, work on relevance translation, or develop their question repertoire.

**Prep mode** — Use when a specific interview is coming up. Input: company name, role title, interviewer name/title, JD link or paste. Output: a tailored pre-brief the user can read in 20 minutes.

When the user says "help me prep for [company/person]", go straight to Pre-Brief mode below.

---

## Part 1: The Story Bank

### How to Use Stories

Each story should be tagged by theme. When prepping for a specific interview, select 3-4 stories whose themes match what the role or interviewer is likely to probe. Lead with the one that most directly maps to their biggest stated problem.

Never use more than 3 stories in a single interview. Depth over breadth.

### Story Format

Every story follows this structure — tight, metric-anchored, first-person:

**Setup** (1-2 sentences): What was the situation and what was broken or missing?
**My move** (2-3 sentences): What specifically did I do? What decision did I make?
**Result** (1 sentence): What measurably changed?
**So what** (1 sentence, optional): Why does this matter in a larger context?

Keep total story length to 90 seconds or less when spoken aloud. If it runs longer, cut the setup.

The story bank lives in `[YOUR_VAULT_PATH]/_foundation/Complete Story Bank.md`. Read it before selecting stories for any prep brief.

---

## Part 2: Relevance Translation

Most interview stories fail not because the proof point is weak, but because the relevance isn't made explicit. Before every interview, for each story being used, complete this translation:

> "This company's problem is [X]. My story about [Y] is relevant because [Z]."

Write this out explicitly. Don't assume the interviewer will make the connection.

---

## Part 3: The Question Repertoire

### Questions to Answer Well Every Time
- Tell me about yourself
- Why this company?
- What's your approach to [core function]?
- Tell me about a time you [common theme for your level]
- What's your biggest failure or lesson?
- Why are you leaving / why did you leave?

### Questions to Ask

Strong questions to close an interview (pick 2-3 based on who you're talking to):
- "What does success look like in the first 90 days, and how will you know it when you see it?"
- "What's the one thing you'd want me to fix or build that isn't happening today?"
- "What does the marketing/sales/product relationship look like at its best here? And where does it break down?"
- "What are you most worried about in this hire?"
- "What would make you look back in a year and feel like this was the right call?"

---

## Part 4: Pre-Interview Brief Generator

**When the user provides a company and role, generate a pre-brief with:**

### Section 1: Company Context (5 minutes to read)
- What the company does, for whom, at what stage
- Key differentiators and recent news (search if needed)
- Notable investors, leadership, recent funding
- Any red flags or open questions worth probing

### Section 2: Role Analysis
- What they're actually hiring for (read between the JD)
- The biggest problem this person will be asked to solve in the first 6 months
- What success looks like at 30/60/90 days based on the JD
- Any gaps between the user's background and what's asked for

### Section 3: Story Selection
- Pull 3 stories from the story bank that map to this role's biggest themes
- For each: write the one-sentence relevance translation
- Flag the lead story — the one to use if time is short

### Section 4: Questions to Ask
- 3-4 tailored questions for this specific company and interviewer
- At least one that tests the red flags or open questions from Section 1

### Section 5: Watch-Outs
- Anything the user should be prepared for that might be uncomfortable
- Red flags to probe for in this specific company or role
- How to handle likely gaps or awkward questions

---

## Output Format

Generate the pre-brief as a clean PDF or doc the user can read in 20 minutes. Dense but scannable. No filler. Every section earns its place.
