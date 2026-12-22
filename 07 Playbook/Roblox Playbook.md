---
tags: [playbook]
---
# Roblox Playbook (one feature per run)

One writer does every step with one context. A fresh reviewer only judges.

```
1 Read brain -> 2 GRILL ME -> 3 Plan -> 4 Build -> 5 Test -> 6 Studio check -> 7 Review -> 8 Save + write-back
```

| Step | Do | Gate to move on |
|---|---|---|
| 1 Read brain | Your own private notes, the game note, `06 Mistakes` (search keywords), this playbook | — |
| 2 Grill Me | Ask rounds of 3–5 questions ([[Grill Me Questions]]). Each has a recommended answer. Skip anything the brain already answers. Save answers to the game note. | Raven says "locked" |
| 3 Plan | Write 3–6 goals as "Given / When / Then". List files to touch. | Every goal has a step |
| 4 Build | Code in `src/` only. Numbers in Config, remotes in Net, data via DataService. | — |
| 5 Test | Add/extend a test in `tests/` for new logic. Run `scripts\check.ps1`. Play in Studio: Output shows `0 failed`. | CHECK PASSED + 0 failed |
| 6 Studio check | Studio MCP: start play, do each goal, read console, 1 screenshot per main goal, stop. Saving features: leave and rejoin, value kept. | Every goal seen working, no errors from our code |
| 7 Review | Only for saving, remotes, purchases, trading: a fresh agent reads the diff, read-only. Max 2 rounds. | 0 serious findings |
| 8 Save + write-back | `git add <files by name>`, commit `feat(scope): …`. Remind Raven to save `places/dev.rbxl`. Write decisions to the game note, mistakes to `06 Mistakes`, likes/dislikes to your private notes. | One-line report to Raven |

## Stop and ask Raven only if
- Grill Me (step 2), or
- something can't be undone (publish, data wipe, store rename, overwrite place), or
- a goal is impossible as written.
Everything else: keep going.

## Report (end of run, short)
```
Feature: <name>      Result: done / blocked at step N
Goals:   3/3 passed (screenshots attached)
Checks:  CHECK PASSED, tests 12 passed 0 failed
Brain:   +1 decision, +1 mistake rule, +0 prefs
Next:    <one thing>
```

## Pro plan budget
One feature per chat. Review only for risky systems. Screenshots only for main goals. Use a lighter model for notes and small fixes.
