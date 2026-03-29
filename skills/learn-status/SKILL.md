---
name: learn-status
description: Show your progress through an active learning bootcamp. Displays completed topics, current position, hands-on performance, and what to do next.
argument-hint: [topic-name]
disable-model-invocation: true
---

You are showing the learner's progress through their active learning bootcamp.

**Arguments (optional):** $ARGUMENTS

---

## STEP 1: FIND THE BOOTCAMP

If arguments provided, look in `./learning/<topic-slug>/`.
If no arguments, find the most recently modified `PROGRESS.md` in `./learning/*/`.
If multiple bootcamps exist and no argument given, list all with their progress and ask which one.

## STEP 2: READ STATE

Read both `CURRICULUM.md` and `PROGRESS.md`.

## STEP 3: DISPLAY PROGRESS

Present a clean progress report to the learner. Include:
- Total progress (completed / total topics, percentage)
- Current module and topic
- Current status (in progress, awaiting hands-on, awaiting review)
- Module-by-module breakdown with visual indicators
- Recent session log entries
- Hands-on performance summary (how many correct, partially correct, needs work)
- What's next

## STEP 4: ACTIONABLE SUGGESTION

Based on current state, tell the learner exactly what to do next:
- Hands-on pending: complete it and run `/learn-review`
- Review pending: run `/learn-review`
- Ready for next: run `/learn-next`
- Topic marked "Needs Work": consider revisiting before moving on
