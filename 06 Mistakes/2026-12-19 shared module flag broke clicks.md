---
tags: [mistake]
game: all
---
# Changed a shared look module for one use, broke enemy clicks
- What happened: set `CanQuery = false` in `BlockRobot` so army robots ignore clicks. Enemies use `BlockRobot` too, so the Wrench could not hit them.
- What Raven wanted: fighting still works after every change.
- Rule now: set special flags where the model is used, not in the shared builder. Test: `TrailTest` › BlockRobot stays clickable.
