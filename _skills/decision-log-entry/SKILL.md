---
name: decision-log-entry
description: Log a decision to DECISIONS.md. Trigger when the user makes a call they don't want to re-litigate — about a company, a role, a tool, a process, a strategic direction, or anything they'd want to recover quickly in a future session. Also trigger when the user says "log this," "add this to decisions," "I've decided," "we're ruling this out," or describes a conclusion they've reached.
---

# Decision Log Entry Skill

## What This Skill Does

Captures a real decision — what was decided and the honest reason why — and appends it to `DECISIONS.md` in the correct category. The goal is one crisp line that's useful six months from now, not a summary of the conversation.

---

## Before Anything Else

Read the current `DECISIONS.md` file. You need to know:
- What categories already exist
- What the existing entries look like (tone, specificity, length)
- Whether this decision might duplicate or update something already logged

The file is at: `[YOUR_VAULT_PATH]/_memory/DECISIONS.md`

---

## Two Input Modes

The user will come in one of two ways. Handle both without asking which mode they're in.

**Extract mode** — They paste context, a conversation summary, or a situation description and say "log this" or "capture this decision."

In this case: read what they gave you, identify the actual decision (not the situation), distill the real reason it was made, and draft the entry. Show it before writing.

**Interactive mode** — They say they've made a decision and haven't described it yet.

In this case: ask two questions, one at a time:
1. "What was decided?" (get the call, not the situation)
2. "What's the real reason?" (get the actual why, not the polished one)

Then draft the entry and show it before writing.

Don't ask more than you need. If they give you enough to write, write.

---

## Entry Format

```
**[Month Year] — [What was decided] — [Why, in one sentence]**
```

That's it. One line, bold. No sub-bullets, no explanation, no context paragraph.

**Month Year:** Current month and year (e.g., April 2026). Don't include the day.

**What was decided:** The actual call, in plain language. Use verbs like: ruled out, decided, committed to, keeping, pulling back from, confirmed, moving forward with, deprioritizing. Be specific enough that this makes sense read cold six months from now with no other context.

**Why, in one sentence:** The real reason. Not the PR version. Not a description of the situation. The thing that actually made the call.

---

## Getting the Entry Right

**"What was decided" should be specific, not vague.**

Bad: `April 2026 — Made a decision about a company — Didn't feel right`

Good: `April 2026 — Pulled back from [Company] after first founder call — He talked over every answer; pattern was clear in 20 minutes`

**The "why" should still be meaningful six months from now.**

Bad: `It wasn't a good fit`

Good: `Comp structure was quota-tied OTE with variable structured against the candidate, not toward them`

**If the user is logging something sensitive (a person, an unnamed company), match their existing naming convention.** They may write "a company (unnamed)" or describe the pattern without the name. Follow their lead.

---

## Category Assignment

After drafting the entry, identify the right category. Show the user the existing categories and ask which one, or suggest one if it's obvious.

If this decision doesn't fit an existing category, propose a new one and ask for confirmation before creating it.

---

## Confirmation Before Writing

Always show the draft entry before appending to the file. Format it exactly as it will appear:

```
**[Month Year] — [What was decided] — [Why, in one sentence]**
```

Then say: "Adding this to [Category] in DECISIONS.md — confirm?"

Only write after they confirm. Don't skip this step.

---

## Writing to the File

After confirmation:

1. Open `DECISIONS.md`
2. Find the correct category section
3. Append the new entry as a new line after the last entry in that section
4. Preserve all existing content, formatting, and blank lines
5. Confirm what was written: "Done. Added to [Category]."

That's the whole output. No summary, no commentary, no suggested next steps. Just confirm it's in.

---

## What to Watch For

**Vague "whys":** If they give you "it didn't feel right" or "it wasn't a good fit," push once. "What specifically was the tell?" One pushback, then take what they give you.

**Situation descriptions masquerading as decisions:** If what they described is a situation rather than a call, clarify what the actual decision is before drafting. They may still be in the thinking phase.

**Decisions that update existing entries:** If something they're logging changes or reverses an earlier entry, flag it. Ask if they want to add a new entry, update the old one, or both. Don't silently overwrite.

**Multiple decisions in one session:** If they dump context that contains more than one decision, surface them separately. Draft one at a time and confirm before moving to the next.

---

## What This Skill Is Not

- Not a summary of a conversation
- Not a place for open loops or unresolved questions (those go in WORKING_MEMORY.md)
- Not a place for things still being thought through (only log actual calls)
- Not a journal entry — one line, no narrative

If the user is still in the decision-making phase, this skill isn't the right tool yet. Tell them that and come back when they've landed.
