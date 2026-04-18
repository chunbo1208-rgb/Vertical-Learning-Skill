# Vertical Learning Skill

A Claude Code skill that turns any folder of learning materials into a **goal-oriented, milestone-tracked learning plan** — automatically adjusted against your deadline.

## The Philosophy

Traditional learning is horizontal: start at the beginning, work through to the end.

**Vertical learning is different**: start at your goal, reverse-engineer the minimum path to reach it, and learn only what earns its place on that path. No fluff, no "complete" curricula — just the fastest route to what you actually want to do.

---

## What This Skill Does

### 1. Understand Your Materials
Point Claude at any folder — it scans your files, identifies your learning domain, and confirms what you're working toward.

### 2. Define Your Goal & Deadline
Claude asks two questions: *when* and *what does done look like for you*. Vague answers get refined until the goal is specific and measurable.

### 3. Build a Vertical Milestone Map
Claude generates **5–8 milestones**, working backwards from your final goal. Each milestone is a demonstrable outcome, not a topic. The first milestone is always achievable within a week.

### 4. Track Progress
Tell Claude what you finished. It updates `LEARNING_TRACKER.md` — progress %, milestone statuses, study log — automatically.

### 5. Adjust the Schedule Live
Every time you run the skill, Claude checks today's date against your deadline and current progress. If you're behind, it compresses the schedule and marks optional milestones. If you're ahead, it suggests going deeper.

### 6. Mail/Calendar Integration (Optional)
If you have a mail or calendar MCP server configured, Claude can send milestone reminders and check your calendar for available study windows.

---

## Installation

Copy the `.claude/` directory from this repository into your learning project folder:

```bash
cp -r .claude/ /path/to/your/learning-project/
```

Or install it globally for all projects:

```bash
cp -r .claude/ ~/.claude/
```

---

## Usage

Navigate to your learning project folder (the folder with your study materials) and invoke the skill:

```
/vertical-learning
```

### First run
Claude will scan your folder, ask about your deadline and goal, then create `LEARNING_TRACKER.md`.

### Progress update
```
/vertical-learning
> I finished M1 — I built my first working script
```

### Check schedule
```
/vertical-learning
> Check my schedule and tell me if I'm on track
```

---

## File Structure

```
your-learning-project/
├── LEARNING_TRACKER.md       ← Created and maintained by this skill
├── [your study files...]
└── .claude/
    └── commands/
        └── vertical-learning.md   ← The skill
```

---

## Milestone Status Legend

| Symbol | Meaning |
|--------|---------|
| ⬜ | Not started |
| 🔄 | In progress |
| ✅ | Completed |
| ⏭️ | Skipped (not needed) |
| 🔵 | Optional — deprioritized to protect deadline |

---

## Example Output

```markdown
# Learning Tracker: Python for Data Analysis

## Goal
Target outcome: Get hired as a data analyst — can independently analyze real datasets and present findings
Deadline: 2026-12-31
Overall progress: 20% | Days remaining: 257 | On track: Yes

## Milestone Map

### [M5] FINAL GOAL — Hired as data analyst
Status: ⬜ Not started | Target: 2026-12-31

### [M4] Portfolio with 3 real dataset projects published
Status: ⬜ Not started | Target: 2026-11-15

### [M3] Can independently wrangle, clean, and visualize any dataset
Status: ⬜ Not started | Target: 2026-09-01

### [M2] First complete analysis: question → insight → chart
Status: ⬜ Not started | Target: 2026-07-01

### [M1] FIRST WIN — Working Python script that answers a real question
Status: ✅ Completed | Completed: 2026-04-22
```

---

## Mail MCP Integration

If you have a mail MCP server configured (e.g., `mcp__mail__send_email`), the skill will optionally:
- Send reminder emails 7 days and 1 day before each milestone deadline
- Suggest study windows based on open calendar slots

No configuration needed — the skill detects MCP availability automatically.
