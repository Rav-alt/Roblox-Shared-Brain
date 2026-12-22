---
tags: [playbook]
---
# New game

```
"new game <Name>" -> Grill Me (full) -> copy _template -> rename -> rokit install -> git init
                  -> rojo serve -> Studio: Connect + enable API access -> Play: tests 0 failed, data loads
                  -> game note in 01 Games
```

1. Grill Me with the "New game" questions. Save answers to `01 Games\<Name>.md`.
2. Copy `C:\Projects\Roblox\_template` to `C:\Projects\Roblox\<Name>`.
3. Replace `__GAME__` with the name in `default.project.json`, `README.md`, `CLAUDE.md`.
4. `rokit install`, `git init`, first commit.
5. `rojo serve`; Raven clicks Connect in Studio and turns on **Enable Studio Access to API Services**.
6. Play: Output shows `[tests] … 0 failed` and `[Data] loaded <name>`. Leave and Play again: cash kept.
7. Report with a screenshot.
