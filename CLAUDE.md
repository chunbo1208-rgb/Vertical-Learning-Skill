# Vertical Learning Skill — Project Context

This repository contains a Claude Code skill for goal-oriented, milestone-based learning tracking.

## Key Files

- `.claude/commands/vertical-learning.md` — The skill definition. Invoked via `/vertical-learning`.
- `templates/LEARNING_TRACKER_TEMPLATE.md` — Reference template for the generated tracker file.
- `README.md` — Full user documentation and installation instructions.

## Skill Behavior Summary

When `/vertical-learning` is invoked in a user's project:

1. **No tracker exists** → scan folder → ask 2 questions (deadline + goal) → create `LEARNING_TRACKER.md`
2. **Tracker exists + user reports progress** → update milestone statuses, study log, progress %
3. **Every run** → compare today's date vs deadline vs completion % → adjust schedule if off track

## Milestone Design Principles

- Milestones work **backwards** from the final goal (top of list = final goal)
- Every milestone is a **demonstrable outcome**, never just "studied topic X"
- Milestone 1 must be achievable in ≤1 week
- Target 5–8 milestones total
- When behind schedule: mark non-critical milestones `[OPTIONAL]`, compress dates

## Development Notes

- The skill file is pure markdown — no code execution required
- Date awareness comes from the system context (`currentDate` in system-reminder)
- Mail MCP integration is optional and auto-detected via tool availability
- The tracker format uses emoji status indicators for visual scanning: ⬜ 🔄 ✅ ⏭️ 🔵
