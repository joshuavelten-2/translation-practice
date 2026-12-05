---
name: translation-round
description: Run one round of English-to-target-language translation practice (3 sentences on a theme), correct it showing the reasoning, decide whether to repeat or advance, and update the learner's files.
---

# Translation round

## 1. Choose targets
- Theme: from the learner, or the next `in progress` / `not started` theme in `learner/progress.md`.
- Grammar: 1 to 3 points that express the theme's function, pitched at the learner's level
  (`learner/profile.md`). Prefer points that are `new` or `shaky` in `learner/grammar.md`.
- If this is a **remediation round**, target the exact error pattern logged last round
  (e.g. "kept ending counterfactuals with plain ～た instead of ～ていただろう").

## 2. Give 3 sentences
- Natural English a real person would say, 10 to 25 words, one clause join each.
  Model: "Since I hadn't slept much the night before, I had trouble concentrating during the meeting."
- Each sentence must force the target grammar; avoid ones that can be dodged with simple forms.
- Weave in 1 to 2 useful, level-appropriate vocab items per sentence.
- Vary subjects, tense and register across the three.
- Number them. Do **not** reveal the grammar unless asked. End with: "Reply with your
  translations, or say *hint*."

**Hint** (only when asked): for each sentence, give the function and the frame, no vocab.
e.g. "2: past counterfactual. Frame: もし～ていたら、～ていただろう."

## 3. Correct
For each sentence, in this order:
1. Learner's version, then the corrected version (keep their wording where it is fine).
   Offer one alternative only if it is clearly more natural.
2. 2 to 4 bullets that show **how to get there**, not only what changed:
   - **Function**: what the sentence is doing (concession, counterfactual, cause…).
   - **Frame**: the grammar skeleton. Lock the sentence ending first.
   - **Meaning over words**: where English wording led them astray.
   - **Collocations / particles**: verb-noun pairs, particles, register.
3. A mark: ✓ natural, ～ understandable but off (vocab, particle, nuance), ✗ target grammar
   wrong or meaning changed.

Then one line: overall verdict and what is next.

## 4. Decide: repeat or advance
- **Advance** if no ✗ and at most one ～. Move to new grammar in the same theme, or a new theme
  once the theme's core points are `solid`.
- **Remediate** if any ✗ on a target point: 3 new sentences on the same grammar, aimed at the
  specific mistake. Name the pattern in one line before the sentences.
- After 2 remediation rounds in a row, advance anyway and leave the point `shaky` so review
  brings it back. Say so.
- The learner can always override ("move on", "one more").

## 5. Update files (every round, before sending the next sentences)
- `notes/tips.md`: append under `## Round N (theme)`, split into **Vocabulary** and **Grammar**.
  One line each, contrastive where useful ("X = …; Y is …"). Skip what is already there.
- `learner/grammar.md`: add or update rows. Status: `new` → `shaky` → `solid` → `mastered`.
  ✓ on a point moves it up one step at most once per session; ✗ moves `solid`/`mastered` back
  to `shaky`. Record the error pattern in the learner's own failure mode, not generically.
- `review/mistakes.md`: add one card per ✗ and per notable ～ (see the `review` skill for the format).
- `learner/progress.md`: update the theme's row (rounds, status, points covered).
- At session end, append to `learner/session-log.md`: date, themes, rounds, result, next step.

Tell the learner in one line that notes were updated. Do not paste the files back.
