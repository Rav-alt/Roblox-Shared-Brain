---
tags: [bba, phase1]
locked: 2026-12-19
---
# Phase 1: core loop (locked 2026-12-19, 5 grill rounds)

```
Hit JY-01 (Wrench) -> Scrap + Core fly to you -> Assembler (10 s) -> Collect + reveal -> Storage -> Generator Pad -> Scrap/s
```

| Topic | Decision |
|---|---|
| Mountain map | Sketch the layout before Phase 2 (heights, paths, gate spots). Phase 1 stays grey-box. See [[BBA - Mountain Map (future)]] |
| Currency | Template "Cash" renamed to **Scrap**; Cores saved per rarity. Store name stays PlayerData_v1 |
| Weapon | Wrench Tool in hotbar. Click/tap a robot; server checks reach + cooldown |
| Numbers [DEFAULT] | Wrench 1 dmg, 0.4 s cooldown, 10 stud reach · JY-01 HP 3 (3 hits) · kill = 5 Scrap, 35% Core · 8 robots in Junkyard, respawn 5 s |
| Enemies | JY-01 only. Slow wander inside the Junkyard, no attack |
| Kill credit | Everyone who hit it gets their own Scrap + Core roll |
| Drops | Pop out and magnet to the player within ~12 studs |
| First Core | Always Common (10 s build). Later Cores roll 70/22/6/1.6/0.4 + mutations |
| Assembler | One Core at a time; extra Cores wait. Build keeps going offline (finish time saved) |
| Build done | Machine shows "Ready!"; player presses Collect, reveal plays, robot goes to Storage |
| Looks | Block robots tinted by rarity. Reveal: shake + beam in rarity color + "1 in X" for Rare+ |
| Hit feel | Sparks + damage number. Sound + hit-stop in Phase 8 |
| Generator Pad | Prompt "Place robot" (swap from Storage). 1 robot. Work Rate x 1 Scrap/s while online |
| Offline earnings | Phase 2 (with JobService) |
| Storage | Saved, no limit yet. HUD shows robot count |
| Plot layout | Assembler left, Generator Pad right, middle of plot near spawn |
| Visitors | Owner only: prompts show for the owner, server checks too |
| Guide | Beam arrow + 1-line hint for the 5 steps. Scrap / Cores / Robots counter top-left |

## Built (2026-12-19)
| Goal | Result |
|---|---|
| 3 Wrench hits kill a JY-01, Scrap + Core fly to you | pass |
| Core in Assembler, 10 s build, Collect + reveal | pass |
| Robot on Generator Pad, +1 Scrap/s | pass |
| Guide hint + arrow through all steps | pass |
| Leave and rejoin: Scrap, robots, pad robot kept | pass |

Services: EnemyService, DropService, CombatService, AssemblerService, JobService (Generator only). Machines are made by code at `Config.Plots` offsets (no Studio world edit). Tests: 19 passed.
Known limits: reach check trusts the client's character position (movement anti-cheat later); offline Generator earnings in Phase 2.

## Combat change: swing, no aiming (locked 2026-12-19)
| Topic | Choice |
|---|---|
| Hit | One swing hits **every** enemy within 10 studs in a 120 deg arc in front |
| Input | Wrench out, click/tap anywhere. Hold = keep swinging (every 0.45 s) |
| Look | Placeholder: Wrench tips forward and back (0.2 s). Real animation in Phase 8 |
| Server | Remote `Swing` (no arguments) replaces `HitEnemy(id)`. Server checks cooldown, Wrench, alive, arc |
| Numbers | `Config.Weapon.arcDegrees`, `reach`, `cooldown`, `holdRepeat`, `swingDegrees`; `Config.Looks.swingSeconds` |
