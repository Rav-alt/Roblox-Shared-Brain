---
tags: [mistake]
game: all
---
# Weak table keyed by Instances made robots float away
- What happened: the client kept each worker robot's home spot in `setmetatable({}, { __mode = "k" })`. Roblox can drop an Instance key while the Instance still lives, so the lifted (bobbing) spot became the new home every time. The robots climbed into the sky.
- What Raven wanted: workers bob in place beside the Assembler.
- Rule now: check: `weak-instance-table` in `scripts\check-rules.ps1` (game + `_template`) fails on `__mode = "k"`. Store per-Instance state in a local attribute, or a strong table cleaned on Destroying.
