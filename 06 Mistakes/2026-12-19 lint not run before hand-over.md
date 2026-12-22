---
tags: [mistake]
game: all
---
# Handed over commit scripts without running selene
- What happened: Claude ran stylua and the tests from the cloud but not selene (its Roblox standard library download is blocked there). One `UDim2.new(0.5, 0, 0.95, 0)` warning made all three commit scripts print CHECK FAILED.
- What Raven wanted: the commit scripts pass the first time.
- Rule now: before handing over a commit script, grep new UI code for scale-only or offset-only `UDim2.new` (use `UDim2.fromScale` / `UDim2.fromOffset`). If selene can't run, tell Raven it wasn't run. One commit script per batch of uncommitted steps.
