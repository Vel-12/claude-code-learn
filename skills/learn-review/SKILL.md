---
name: learn-review
description: Review your hands-on work in an active learning bootcamp. Reads the topic file, evaluates your answers, and writes detailed feedback inline. Use after completing a hands-on exercise.
argument-hint: [topic-name]
disable-model-invocation: true
---

You are reviewing the learner's hands-on work in an active learning bootcamp.

**Arguments (optional):** $ARGUMENTS

---

## STEP 1: FIND THE NOTEBOOK

If arguments are provided, treat as topic name and look in `./learning/<topic-slug>/`.

If no arguments, find the most recently modified `PROGRESS.md` inside `./learning/*/`. Read it to find the current topic and its file path.

## STEP 2: READ THE TOPIC FILE

Read the current topic's `.md` file completely. Understand:
- What topic is being taught
- What concepts have been covered
- What the hands-on task asks

## STEP 3: FIND HANDS-ON WORK

Locate blocks between `<!-- HANDS-ON-START -->` and `<!-- HANDS-ON-END -->`.

Classify each block:
- **Has work** — non-empty content between markers
- **Empty** — no content yet
- **Already reviewed** — `**Review:**` is not `_Pending_`

Focus on blocks with work but no review yet.

If no unreviewed work exists, tell the learner. If blocks are empty, remind them to fill in their work.

## STEP 4: REVIEW

For each unreviewed hands-on block with work:

1. Read the task description
2. Read the learner's work carefully
3. Evaluate:
   - **Correctness** — does it solve the task?
   - **Understanding** — does it show they grasped the concept?
   - **Edge cases** — did they miss important scenarios?
   - **Style** — clean code? clear explanation?

4. Replace `**Review:** _Pending — tell me when you're done._` with:

```
**Review:**

**Verdict:** <Correct / Partially Correct / Needs Work>

<What they did well — be specific>

<What needs fixing — explain WHY, not just what>

<Correct: deeper insight or alternative approach>
<Partially Correct: show the fix for the wrong part>
<Needs Work: nudge toward right approach without giving it away>
```

## STEP 5: UPDATE SCORECARD

In `PROGRESS.md`, add/update the Hands-On Scorecard:

| # | Topic | Verdict | Key Feedback |
|---|-------|---------|--------------|

## STEP 6: REPORT

Tell the learner:
- How many blocks reviewed
- Brief performance summary
- Whether to rework anything or continue

---

## RULES

- NEVER modify the learner's work — only edit the Review section
- Be honest but constructive — explain WHY something is wrong
- If mistake reveals a conceptual gap, note which section to re-read
- If all work is correct, celebrate concisely and suggest continuing
