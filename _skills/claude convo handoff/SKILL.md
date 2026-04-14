---
name: handoff
description: >
  Generates a clean, copyable handoff document when a conversation becomes too long
  or needs to transition to a new session. Trigger when the user says "handoff,"
  "this conversation is getting long," "help me start fresh," or "generate a handoff doc."
---

# Session Handoff Skill

## Purpose

Conversations accumulate context that's hard to carry forward cleanly. This skill generates a structured handoff document the user can paste at the start of a new session to restore full context without re-explaining everything.

---

## What to Include

### 1. Who I Am (one paragraph)
Pull from `Foundation.md` — the short version. Role, background, what Claude needs to know to work with this person effectively.

### 2. What We Were Working On
What was the primary task or goal in this session? What was the starting point and where did we get to?

### 3. Key Decisions Made This Session
Any conclusions reached, options ruled out, directions chosen. Formatted as one-liners.

### 4. What's Still Open
Unresolved questions, next steps, things left in mid-draft. Be specific enough that the next session can pick them up cold.

### 5. Files Touched This Session
Any files that were created, edited, or referenced. Include the full path.

### 6. Context for Next Session
Anything the next session needs to know that isn't captured in the files — tone decisions, constraints introduced mid-conversation, things the user asked to preserve.

---

## Output Format

Generate a clean markdown block the user can copy and paste at the top of a new conversation. Keep it under 400 words. Every line should earn its place — this is not a session summary, it's a resumption document.

```markdown
## Session Handoff — [Date]

**Who I am:** [1-2 sentences]

**What we were working on:** [1-3 sentences]

**Decisions made:**
- [Decision]
- [Decision]

**Still open:**
- [Open item]
- [Open item]

**Files touched:**
- [Path] — [what was done]

**Context for next session:**
[Anything else the next session needs to know]
```
