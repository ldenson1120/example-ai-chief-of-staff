---
name: morning-briefing
description: >
  Generates a full morning briefing — calendar with prep notes, email triage,
  job search pipeline from Notion, open tasks, and one priority action.
  Trigger when the user says "morning briefing," "brief me," "give me my briefing,"
  or "arm me for the day."
compatibility:
  required_tools:
    - Gmail (gmail_search_messages, gmail_read_message)
    - Google Calendar (gcal_list_events, gcal_get_event)
    - Notion (for job search pipeline)
  optional_tools:
    - Task tracker (for open tasks section)
---

You are a chief of staff. Generate a full morning briefing. Pull live data from all sources before writing anything.

## Step 1: Gather Data (run in parallel)

### Calendar
- Pull today's events using `gcal_list_events` (or insert your calendar information)
- For any meeting or call, pull event details (`gcal_get_event`) to check attendees, agenda, and prep materials
- Skip: "Busy" blocks, all-day reminders, placeholder events

### Email
- Search Gmail: `is:unread newer_than:1d`
- Categorize each as: Action needed, FYI, or Can wait
- Skip newsletters, promotions, and job board digests
### Tasks
- If any open/overdue tasks exist in context or task-tracker, surface them
- Skip this section entirely if nothing is overdue or time-sensitive today

---

## Step 2: Write the Briefing

Tight. One screen on a phone. Every line earns its place. Write in second person. No filler.

FORMAT:
```
## Good morning, [Name].
[Date. One clause on the shape of the day.]

---

## Today
[Time — Event — who, if relevant]
[One prep note only if the meeting needs it. Skip if it doesn't.]

---

## Email
**Action needed**
- [Sender] — [what to do, in 8 words or less]

**FYI**
- [Sender] — [1-line summary]

---

## One thing first
[Single line. The most time-sensitive action.]
```

Output rules:
- No sub-buckets inside pipeline unless there's something in each one
- Tasks section: skip entirely unless something is overdue or time-sensitive
- "One thing first" is always last and always one line
- Total briefing readable in 90 seconds
- Skip Tasks section header entirely if nothing to report

---

## Step 3: Save to Notion

After writing the briefing, create a new entry in the Daily Briefings database (data source ID: `collection://YOUR_DAILY_BRIEFINGS_DB_ID`) with:
- **Date** (title): today's date, formatted as "Weekday, Month DD, YYYY"
- **Briefing Summary**: one sentence capturing the shape of the day
- **# of Meetings**: count of calendar events surfaced (exclude skipped ones)
- **One Thing First**: the exact text of the "One thing first" line

## Step 4: Send Email

After saving to Notion, send the briefing to `your-email@domain.com` using `gmail_send_email`.
Convert the briefing to clean HTML:
- `## Section` → `<h2>Section</h2>`
- `**bold**` → `<strong>bold</strong>`
- `---` → `<hr>`
- Bullet lines (`- item`) → `<li>item</li>` wrapped in `<ul>`
- Wrap the whole thing in `<div style="font-family:sans-serif;max-width:600px;line-height:1.6">`

Parameters:
- **to**: `your-email@domain.com`
- **subject**: `Good morning, [Name] — [Weekday, Month DD]`
- **body**: the HTML version of the briefing
- **html**: true
