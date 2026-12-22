---
tags: [bba, systems]
---
# Jobs and stations

You give each robot a job from the **robot phone** (Phase 2 step 4). The machines show labels only.

| Job | Station | What it does | Main stat |
|---|---|---|---|
| Fighter | Fight Gate (one per unlocked zone) | Walks to that zone, kills robots weaker than itself, carries loot home in a bag | Power |
| Assembler worker | Assembler | Speeds up the Assembler it stands at | Work Rate |
| Generator | Generator Pad | Makes Scrap per second | Work Rate |

- **Job caps (replaced robot slots, 2026-12-19):** no shared limit on working robots. Each job has its own cap: Generator 1 · Fighter 3 · Assembler 2 at start, +1 to every job per Rebirth, max Generator 10 · Fighter 30 · Assembler 10. Skill nodes and the "+slots" pass will add +1 to each job's cap (still under max). The rest wait in Storage.
- **Stations:** start 1 Assembler, 1 Generator Pad, 1 Fight Gate. More from the Factory branch.
- **Fighters only kill weaker robots.** Bosses need the player (keeps the player active).
- **Offline:** Generators and Fighters keep earning, capped at 8 h [DEFAULT]. Shown on rejoin.

**Collector dropped (2026-12-19):** Fighters carry their own bag. More jobs come later with new events and systems (the game is about managing robots your way). Scout class parked.

## Fighter job (Phase 2 step 3, locked and built 2026-12-19)
| Grill answer | Choice |
|---|---|
| Assign | Fight Gate arch at the plot's front corner. E = send best-Power Storage robot, R = Recall all. Max 3 [DEFAULT]. Label "Fighters 2/3" |
| Phone | Replaced by the robot phone (Phase 2 step 4) |
| Kills | Server numbers, not the real JY-01s. Bag = 10 kills x rarity/mutation power, so every Fighter fights ~30 s per trip |
| Loot | Full bag walks home, Scrap + Cores straight to totals, "+50 Scrap" pop over the gate. 5 Scrap per kill, 10% Core (normal odds) [DEFAULT] |
| Pace | Walk = Speed x3 (~15 s each way, ~1 min per trip) [DEFAULT]. Rarity does not change walk speed (yet) |
| Busy robots | Gate only takes Storage robots. One job per robot |
| Look | Hop + sparks per kill near you. Bag not shown |
| Recall | Walk home first; half bag kept. Leaving banks the half bag; the job is saved and resumes on rejoin |
| Guide | After the Pad: "Send a robot to fight at the Fight Gate" |
| Scope | Online only. Offline earnings and robot slots are their own steps |

Result: 42 tests passed, 0 failed. Studio: send, 3/3 cap, ledge fight, +50 Scrap +1 Core delivery, recall, rejoin resume all seen working.

## Robot phone (Phase 2 step 4, locked and built 2026-12-19, job-first version)
```
[📱] > HOME [Robot Jobs] > JOBS (Generator 1/1, Fighter 2/3, Resting: N) > JOB: tick / untick robots
```
| Grill answer | Choice |
|---|---|
| Open | Phone button at bottom-right (72 px), P on PC. Close with X, P, or a tap outside. Always opens on Home |
| Home | Only the Robot Jobs app for now |
| Jobs list | Generator 1/1, Fighter 2/3, and a "Resting: N" line. Storage is not a job you open: untick = rest |
| Robot list | All robots. Ticked ones first, then free, then busy elsewhere; then highest Power |
| Indicator | Colored tag on the row: ✔ This job (green), ⚙ Generator, ⚔ Fighter, ↩ Coming home; no tag = free |
| Tap | Applies right away, with a click and a 2 s toast. Tick = take this job, untick = rest |
| Busy robot | Ticking it moves it here. A Fighter walks home first (keeps half its bag) |
| Generator (1 max) | Ticking a second robot swaps: the old one rests |
| Fighter full | Unticked rows turn grey; a tap shows "Fighters full 3/3" |
| Unselect all | On each job screen. Fighters walk home; the Generator robot rests |
| Other | Big center screen, your character stands still, works anywhere, E prompts removed, plain look until Phase 8, guide makes the phone button glow |
| Dropped | First version (one list with Gen / Fight / Rest buttons per robot). Raven prefers job-first |

Result: 42 tests passed, 0 failed. Studio checks: Home, Jobs list, Fighter ticks up to 3/3, grey rows + "Fighters full" toast, untick to Coming home, Generator swap after the walk home, Unselect all. Review: 0 serious findings (server rules unchanged).
Gotcha: `ControlModule:Disable()` did not freeze the player: it turns itself back on when the input type changes. Set Humanoid WalkSpeed and JumpHeight to 0 instead, and put them back on close.

## Assembler worker (Phase 2 step 5, locked and built 2026-12-19)
```
Phone > Jobs > Assembler 1/2 > tick robot > it pops in beside the Assembler > builds faster > auto-collect > next Core
```
| Grill answer | Choice |
|---|---|
| Speed | Build time / (1 + 0.5 x workers' total Work Rate) [DEFAULT]. 1 Common = x1.5, 2 Commons = x2 |
| Max | 2 workers per Assembler [DEFAULT]. Phone shows "Assembler 1/2"; full = grey rows + "Assembler full 2/2" |
| Automation | Workers auto-collect the robot to Storage and auto-insert the next Core (lowest rarity first). E still works |
| Mid-build | Time left re-speeds at once when a worker joins or leaves |
| Offline | Current build finishes at worker speed. No chaining offline (offline earnings are their own step) |
| No Cores | Workers wait, label "Needs a Core", guide: "Your workers need Cores: hit robots in the Junkyard" |
| New robot | Storage + toast "JY-01 Common built!" anywhere; reveal beam plays at the machine |
| Look | Stand in a row beside the machine, facing it; bob + sparks while building (client only). Label "Building Common... 4s · ×2.0" |
| Arrive | Pop in; a Fighter on a trip walks home first |
| Phone rows | Sorted by Work Rate, row shows "+0.5× speed" |
| Guide | After the Fighter step: "Open your phone and put a robot on the Assembler" (phone glows) |
| Job XP | Not yet: comes with Evolve in Phase 4 |

Result: 45 tests passed, 0 failed. Studio: 2 workers shown, 3rd refused, ×2.0 label, auto-collect + toast + next Core, rejoin keeps workers. Review: 0 serious findings.
Gotcha: weak tables keyed by Instances drop entries while the Instance lives. Workers floated up because the lifted spot became "home". Now a local attribute; check rule `weak-instance-table`.

## Robot slots (Phase 2 step 6, built 2026-12-19, REMOVED 2026-12-19: Raven wants per-job caps that grow with Rebirth, see top)
```
Phone > Jobs:  Working 3/3  |  Generator 1/1  Fighter 1/3  Assembler 1/2  |  Resting: N
```
| Grill answer | Choice |
|---|---|
| Rule | 3 slots shared by all jobs [DEFAULT]. Job caps still apply on top |
| Show | "Working 2/3" line on the Jobs list. Full = resting robots grey + toast "Slots full 3/3: untick a robot first" |
| Move | A working robot can switch jobs when full (same robot, same slot). Generator swap also allowed |
| Coming home | A Fighter walking home still uses its slot until home |
| Old saves | On join, extras rest: keep Generator, then Assembler, then Fighters (lowest id first) |
| More slots | Not yet. Saved per player as `slots` (start 3, max 30 in Config). Factory branch + pass in Phase 3+ |
| Guide | Only asks for a job when a slot is free (it got stuck on "send a robot to Fight" with slots full) |

Result: 47 tests passed, 0 failed. Studio: Working 3/3, grey Fighter rows + toast, untick worker frees a slot, tick Fighter works, guide clears. Review: 0 serious findings.
Open (old, not from slots): a homing Fighter sent to a full job rests silently after "coming home"; a leaving player may get Fighter walkers re-made for one tick.

## Offline earnings (Phase 2 step 7, locked and built 2026-12-19)
```
Leave > come back > [ While you were away 0h 9m | +3013 Scrap | +49 Cores | Collect ]
```
| Grill answer | Choice |
|---|---|
| Who earns | Generators + Fighters. Assembler: only the current build finishes (step 5) |
| Rate + cap | 50% of online, 8 h cap [DEFAULT] |
| Fighters | Scrap + Cores (normal Core odds), one bag per trip |
| Min away | 1 minute; less = nothing, no popup |
| When added | The moment you join; Collect only closes the popup (never lost) |
| Popup | Plain panel, numbers roll up over 1 s with clicks |
| Crash safety | lastOnline saved every tick, so a crash can't pay for played time |
| Also fixed | Homing Fighter sent to a full job: refused with "X is full" toast (rests with a toast if it fills on the way). Leaving player: Fighters never respawn |

Result: 50 tests passed, 0 failed. Studio: 9 min away = +3013 Scrap +49 Cores popup, totals match, Collect closes, quick rejoin shows nothing. Review: 0 serious; 4 risks fixed (trip time 0 guard, Core rolls capped at 1000 then scaled, nil guard, tick wrapped in pcall).

## Future job caps (Raven, 2026-12-19, not built yet)
| Job | Max robots later | How |
|---|---|---|
| Generator | 10 | — |
| Fighter | 30 | — |
| Assembler worker | 10 | Unlocked through Rebirth |

- 10 Assembler workers = **5 Assembler machines, 2 workers each**.
- Grill the details when it is built: does Rebirth unlock all caps or only the Assembler one, how many per Rebirth, and does each Generator robot get its own pad.
