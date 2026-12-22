---
tags: [pattern, testing]
---
# Pure Logic Modules and Unit Tests

- Put rules in pure modules with no Roblox I/O: `Economy`, `DayLogic`, `GoalCurve`, `FuelLogic` (Deliver the Food), `Launch` (Rocket).
- Deliver the Food: zero-dependency runner (`tests/runner.luau`, describe/it/expect) auto-runs in Studio after boot, never live.
- Rocket: `Launch.selfCheck()` asserts balance rules at server start (Mars needs one upgrade, every rocket unlocks a planet, top odds stay rare).
- Anime MMO: Jest-Lua via Wally; needs Studio flag `FFlagEnableLoadModule` in `ClientSettings/ClientAppSettings.json` (redo after Studio updates).

LihFolk: [[Automated Testing with TestEZ and Jest-Lua]] · [[Testing Strategies and Frameworks]] · [[Testing Time-Based Features with a Controllable Clock]]
