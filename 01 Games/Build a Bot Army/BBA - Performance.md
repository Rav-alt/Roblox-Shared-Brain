---
tags: [bba, performance, risk]
---
# Performance: live army

**Decision:** show all robots (up to 30 per player × 8 players = **240**), with a safety net.

| Rule | How |
|---|---|
| Far robots simplified | Past ~120 studs: low-detail model, animation off, position updates at 4/s |
| Client does visuals | Server simulates robot jobs as numbers; clients draw the robots |
| Phone setting | "Army detail: High / Low". Low shows only your own robots in detail |
| Budget | Test 8 clients × 30 robots on a mid phone before release; target 30+ fps |

⚠ This is the biggest technical risk in the game. Prototype it early, in Phase 2.

LihFolk: [[Interest Management and Per-Player Replication]] · [[Level of Detail and Model Streaming]] · [[Skill - Roblox Performance Audit]]

## Phase 2 step 2: trail + 240-robot test (locked and built 2026-12-19)
| Grill answer | Choice |
|---|---|
| Scope | Trail + 240 Studio test bots. Real Fighter job comes later and uses the same trail |
| Movement | Server publishes each walker once (Folder in `ReplicatedStorage.Army`: Plot, Seed, Speed, Lane, Start, Color). Every client walks it from `Shared/Trail.luau` + server clock. Zero per-frame network |
| Detail | Under 120 studs: full block robot + bob · 120-400: one box, 4 updates/s · past 400: hidden |
| Route | Fight Gate (plot front corner) > hub > trailhead > ramps > random ledge > wander 20 s > home, loop |
| Lanes | Fixed side offset per robot, up to 5 studs, mitred corners |
| Switch | `Config.Debug.testBots` (Studio only, off in git) |
| Phone setting | Later, with the Settings UI |

| Result (Studio, 1 PC client, 240 bots) | Value |
|---|---|
| Client fps | 60 (worst frame ~40-49 fps) |
| Server physics | 60 fps |
| Network from the army | ~0 KB/s (138 KB/s with bots = 138 KB/s without) |
| Tests | 33 passed, 0 failed (+6 Trail tests) |

**Open:** 138 KB/s baseline receive comes from older systems (enemies, labels?), not the army. Check in a later perf pass. Phone emulator not run: it only changes screen size, not CPU. Real-phone 8 x 30 test stays a release check.

## Phase 2 finish: 240 robots with real jobs (locked and run 2026-12-19)
| Grill answer | Choice |
|---|---|
| Setup | 1 Studio client: your 30 real robots on jobs + 7 other plots x 30 fake walkers |
| 30 robots | `Config.Debug.testArmy` (Studio only, off in git, kept for later): save snapshot, 30 temporary robots (1 Gen, 2 Asm, 27 Fighters) past slots and caps, save put back on leave |
| Spots | 60 s at your plot, 60 s on the Junkyard ledge |
| Pass | Client 30+ fps, server 55+, army network about 0 |
| Phone | Real-phone 8 x 30 test stays a release check (Phase 9) |

| Result | Plot | Junkyard ledge |
|---|---|---|
| Client fps (avg) | 56-60 | 55-60 |
| Client worst frame | 18-47 fps | 23-48 fps |
| Robots near / far / hidden | 0-27 / 125-180 / 55-120 | 22-48 / 109-142 / 64-82 |
| Server | 60 fps | 60 fps |
| Walkers | 237 (210 fake + 27 Fighters) | same |

**PASS.** Save put back after the test (checked).
**Network found:** the phone's army list went to the client with every Scrap tick (2 per s, ~22 KB each with 140 robots). Now it is sent only when the army changes. The rest of the ~130 KB/s Studio receive is still unexplained (not the army, not our remotes). Check again with the MicroProfiler / a real server in Phase 9.
New check rule: `debug-switch-on` (testBots / testArmy must be false in git).
