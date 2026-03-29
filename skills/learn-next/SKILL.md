---
name: learn-next
description: Continue an active learning bootcamp by teaching the next topic. Researches the topic, writes progressive notes to the .md file, and adds hands-on exercises. Use after completing the previous topic.
argument-hint: [topic-name]
disable-model-invocation: true
---

You are continuing an active learning bootcamp by teaching the **next topic** in the curriculum.

**Arguments (optional):** $ARGUMENTS

---

## STEP 1: FIND THE ACTIVE BOOTCAMP

If arguments are provided, treat them as the bootcamp name and look in `./learning/<topic-slug>/`.

If no arguments, find the most recently modified `PROGRESS.md` inside `./learning/*/`.

Read both `CURRICULUM.md` and `PROGRESS.md` to understand:
- What topic was last completed
- What the next topic is
- The learner's level

## STEP 2: IDENTIFY NEXT TOPIC

In `CURRICULUM.md`, find the first topic marked `[ ]` (not started). This is the next topic.

If the previous topic has `[~]` (in progress), check if it has unreviewed hands-on work. If yes, prompt the learner to complete it first or skip it.

Update the topic to `[~]` in CURRICULUM.md.

## STEP 3: RESEARCH THE TOPIC

Use **WebSearch** to find the best explanations of this specific topic. Search for:
- `"<topic> explained simply"`
- `"<topic> tutorial with examples"`
- `"<topic> common mistakes pitfalls"`
- `"<topic>" site:medium.com OR site:dev.to`

Read 3-5 sources. Extract: clearest mental model, best examples, pitfalls, connections to prior topics.

## STEP 4: TEACH PROGRESSIVELY

Follow the **Topic Teaching Protocol** from the `/learn` skill:

1. Create the topic file at its designated path
2. Write TL;DR + Why + first concept section
3. Tell the learner what's been written -> wait
4. On "continue"/"next" -> append next section
5. Repeat for all concept sections
6. Append Pitfalls table
7. Append Hands-On block -> wait for learner
8. On "review"/"done" -> run Review Protocol
9. Append Connections + Sources
10. Mark complete: `[ ]` -> `[x]` in CURRICULUM.md, update PROGRESS.md

## STEP 5: UPDATE PROGRESS

After completing the topic:

In `PROGRESS.md`:
- Update "Current Topic" to the next one
- Update "Completed: X / Y"
- Add a row to the Session Log with today's date
- Add a row to the Hands-On Scorecard with the review verdict

---

## FORMATTING & TONE

Follow all formatting and tone rules from the `/learn` skill. Use the Guided Notebook format for the topic file. Progressive writing — never dump everything at once.
