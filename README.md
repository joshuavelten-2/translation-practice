# Translation practice with Claude

A drop-in repo that turns Claude into a translation coach for people whose
comprehension is ahead of their output. You translate 3 short English sentences at a
time into your target language; Claude corrects them, shows how to reach the right
answer, decides whether to drill the same grammar again or move on, and keeps
long-term notes so every session builds on the last.

Built and tested with Japanese (see `examples/japanese/`), but nothing in the protocol
is Japanese-specific.

## How a session goes
1. Claude reads your files and says where you left off and what is due for review.
2. You pick a theme (e.g. *Concession*). Claude gives 3 natural sentences that force
   the grammar for it. Say **hint** for the function and frame of each.
3. You translate. Claude corrects each sentence in four steps:
   **function → frame (ending first) → meaning over words → collocations/particles**,
   and marks it ✓ / ～ / ✗.
4. Any ✗ on the target grammar → 3 more sentences aimed at that exact mistake.
   Clean round → new grammar.
5. Ask "what's the difference between X and Y?" any time for a short explanation and a mini drill.
6. After every round, tips, grammar status and mistake cards are saved.
7. Say **review** for a spaced-repetition quiz from your past mistakes, or
   **what have I learned?** for a one-screen summary.

## Structure
```
CLAUDE.md                     Entry point: session-start routine, file map, rules
.claude/skills/
  translation-round/SKILL.md  The 3-sentence loop: generate, correct, repeat/advance, save
  review/SKILL.md             Spaced review quiz + "what have I learned" summary
  explain/SKILL.md            Side explanations with a mini drill
curriculum/themes.md          Themes to practice (communicative functions)
learner/
  profile.md                  Language, level, preferences
  progress.md                 Theme status
  grammar.md                  Grammar points: new → shaky → solid → mastered, error patterns
  session-log.md              One entry per session
notes/
  tips.md                     Your study notes, vocab and grammar, added each round
  explainers/                 One file per side explanation
review/mistakes.md            Mistake cards with Leitner boxes (1d → 3d → 7d → 21d → 60d)
examples/japanese/            Filled-in example after one real session
```
`CLAUDE.md` is like a codebase's onboarding doc: short, and it points to everything else.
Skills hold the procedures. `learner/`, `notes/` and `review/` are the state Claude reads at
the start and updates after every round, so nothing depends on chat memory.

## Setup
**Claude Code (recommended; Claude can read and write the files):**
copy or fork this repo, open it with Claude Code, and say "let's start".
`CLAUDE.md` and the skills load automatically. Commit after sessions to keep a history.

**Claude Projects with file access (e.g. a project with a shared folder):**
put the repo in the project's files and paste the contents of `CLAUDE.md` into the project
instructions, adding: "Skills are in `.claude/skills/`; read the relevant one before acting."

**Claude Projects without file write access:** upload the files as project knowledge and add to
the instructions: "At the end of each round, output the lines to append to each file."
Paste those back into the files yourself.

## Customizing
- **Another language**: fill in `learner/profile.md` (Claude asks on the first session) and swap
  the bracketed labels in `curriculum/themes.md`.
- **Your own syllabus**: replace `curriculum/themes.md` with any list of themes.
- **Different pacing**: write it in the Preferences section of `learner/profile.md`
  (e.g. 5 sentences, longer sentences, written register). Preferences override skill defaults.
