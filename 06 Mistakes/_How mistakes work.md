---
tags: [mistakes, howto]
---
# How mistakes work

```
Raven corrects Claude
   -> fix it now
   -> can a pattern catch it?  yes -> rule in scripts\check-rules.ps1 (game + _template)
                               no  -> a note in this folder
   -> tell Raven in one line
```

## Note template (file name: `YYYY-MM-DD short-name.md`)
```
---
tags: [mistake]
game: <game or all>
---
# <what went wrong, one line>
- What happened:
- What Raven wanted:
- Rule now: <the rule, or "check: <rule name>">
- Came back? <date, if it happened again>
```
Before a task, search this folder for the task's keywords and follow every matching rule.
