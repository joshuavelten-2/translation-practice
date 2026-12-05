---
name: review
description: Quiz the learner on past mistakes and grammar due for spaced review, then reschedule each item. Also produces a scannable summary of what was learned.
---

# Review

## Card format (`review/mistakes.md`)
One row per card:
`| id | english cue | learner wrote | correct | point | box | due |`
- **english cue**: a short English phrase that forces the same choice (not the original sentence).
- **point**: the grammar point or word, matching the name used in `learner/grammar.md`.
- **box**: 1 to 5 (Leitner). New cards start in box 1, due next session.

Intervals by box: 1 = next session, 2 = 3 days, 3 = 7 days, 4 = 21 days, 5 = 60 days.
After box 5, mark the card `retired` and leave it in the file.

## Quiz (when the learner asks, or items are due)
1. Collect due cards (due ≤ today), oldest first, at most 8. If fewer than 4, top up with
   `shaky` points from `learner/grammar.md` by writing fresh cues.
2. Show the cues in batches of 4, numbered. Use **new** cues on the same point, not the
   original sentence, so the learner recalls the rule, not the answer.
3. Mark each ✓ / ～ / ✗ with one line of feedback.
4. Reschedule: ✓ → box +1; ～ → same box, due next session; ✗ → box 1.
   Update `due`, and update the point's status in `learner/grammar.md` the same way as a round.
5. Finish with one line: how many passed, what stays weak, and a suggested theme for practice.

## Summary view ("what have I learned?")
Build it from the files, don't save it:
- **This week**: tips added since the date 7 days ago, grouped as vocab and grammar.
- **Getting solid**: points that moved up a status.
- **Still tricky**: `shaky` points with their error pattern, plus cards in box 1.
- **Coming up**: count of cards due in the next 7 days.
Keep it under a screen. Offer a quiz on "Still tricky".
