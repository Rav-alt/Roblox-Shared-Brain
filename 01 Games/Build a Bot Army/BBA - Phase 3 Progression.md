---
tags: [bba, progression, phase3]
---
# Phase 3: Progression (grill 2026-12-19)

## Build order (one step per run)
| Step | Build |
|---|---|
| 1 | Weapon tiers (built) |
| 2 | Zones 2-5 (unlock, enemies, Fight Gates) + Fighter zone rule |
| 3 | Inventory app + Seller job (added 2026-12-19) |
| 4 | Robot levels |
| 5 | Parts |
| 6 | Skill tree |
| End | 1-hour Rebirth simulation |

## Round 1: whole phase
| Question | Answer |
|---|---|
| Menus | New apps on the robot phone (Shop, Robots, Skills). No bottom bar. |
| Core zone | Cores saved per zone + rarity. Old Cores count as Junkyard. Assembler picks which zone's Core to build. |
| Zone unlock | Walk-up E at the ramp's Scrap gate (pay, wall opens for you only). Also listed in the phone Shop. |

## Round 2: Step 1 weapons
| Question | Answer |
|---|---|
| Buying | Buy in order (next tier only), auto-hold the best. |
| Swing | Same 120° auto-arc for all tiers. Reach 10; Blaster 20, Ion Cannon 30. Guns show a beam, no aiming. |
| Rebirth | **Keep the weapon** (Raven, not the recommended reset). |
| Done check | Buy Stun Baton: JY dies in 1 hit; rejoin keeps it; too little Scrap and skipping tiers refused; test covers the rules. |

| Tier | Weapon | Damage | Cost | Reach |
|---|---|---|---|---|
| 1 | Wrench | 1 | free | 10 |
| 2 | Stun Baton | 4 | 500 | 10 |
| 3 | Blaster | 20 | 25K | 20 |
| 4 | Plasma Hammer | 120 | 800K | 10 |
| 5 | Ion Cannon | 900 | 30M | 30 |

## Built
- **Step 1 weapon tiers (built 2026-12-19):** phone Home > Shop lists 5 tiers (owned ✔, next "Buy 500", later "🔒 25K"). Server checks order + Scrap, toast on refuse. Best tier auto-held, saved as `weaponTier`. Damage/reach read from the save. Guns draw a 0.15 s beam. Stun Baton kills JY-01 in 1 hit; kept after rejoin.
- **Job caps (2026-12-19, Raven correction):** shared robot slots removed. Caps per job: start Gen 1 · Fighter 3 · Assembler 2, +1 each per Rebirth, max 10 · 30 · 10. Pass/skills add +1 per job. Saved `rebirths` (0 until Phase 5); old `slots` field dropped on join.

## Round 3: Inventory, Seller job, Fighter zones (2026-12-19)
| Question | Answer |
|---|---|
| Inventory | Phone app listing everything: robots, Cores, weapons (parts later) |
| Seller job | New job. Stands at a Sell Bin on the plot; sells one resting robot that matches your rules every few seconds, faster with Work Rate |
| Seller rules | Which rarities + mutations to sell. Default: Common only, no mutations |
| Safety | Never sells working robots · 🔒 Lock button per robot in Inventory · manual Sell button in Inventory (with confirm) |
| Fighter zone | Pick a zone per robot on the phone Fighter screen (any unlocked zone). New Fighters go to the best zone they can beat |

## Step 2 grill: zones 2-5 (2026-12-20)
Numbers researched from other simulators (Pet Sim 99 guides, idle-game math talk, LihFolk economy notes): each zone multiplies HP and rewards by a fixed ratio; a newer zone always pays more per minute; fodder dies in 1-3 hits; gates = minutes of income, price growth ~1.15x income growth; rebirth requirement ~2x each time.

| Zone | Common HP | Scrap/kill | Weapon (dmg / price) | Robot Power | ~Scrap/min | Gate |
|---|---|---|---|---|---|---|
| Junkyard | 3 | 5 | Wrench 1 / free | 1 | 380 | free |
| Old Factory | 45 | 90 | Stun Baton 15 / 1.5K | 15 | 6.6K | 5K |
| Neon City | 680 | 1.6K | Blaster 220 / 26K | 220 | 120K | 75K |
| Military Base | 10K | 29K | Plasma Hammer 3.4K / 560K | 3.4K | 2M | 1.5M |
| Space Station | 150K | 520K | Ion Cannon 51K / 11M | 51K | 36M | 40M |

| Question | Answer |
|---|---|
| Number model | HP x15, Scrap x18 per zone; own-zone weapon kills a Common in 3 hits; zone Common robot kills zone Common in 3 s; Work Rate x15 per zone like Power; **Rebirth needs 500M** (was 50M). All [DEFAULT], tuned by the end-of-phase sim |
| Enemies | **12 per zone**, all 5 rarities: spawn 60/25/10/4/1%, HP and Scrap x1/3/10/30/100 |
| Cores | Each enemy rarity drops its own Core tier; Core luck on the robot rarity roll x1/2/4/8/16. Cores saved per zone + tier |
| Old Cores | Become Junkyard Cores of the same tier |
| Assembler order | Highest zone, best Core first (until Step 3 Inventory lets you pick) |
| Weak Fighter | Can go anywhere; slower; row shows kills/min |
| Fighter zone pick | Tap the robot's zone tag to cycle unlocked zones; it walks home, then goes |
| Zone unlock | Walk-up E at the ramp's Scrap gate, wall opens for you only |

### Step 2 built (2026-12-20)
- Gates: walk-up E pays and opens the wall for you only (client-side; saved `zone`; server refuses hits in locked zones). Studio: paid 5K, Old Factory open, still open after rejoin.
- 12 enemies per zone, all rarities (codes like OF-03, rarer ones in rarity colour). Drops a Core of zone + tier (`cores["OldFactory|Rare"]`); old Cores migrated to Junkyard of the same tier.
- Assembler: highest zone, best Core first; robot roll uses Core luck; very first robot always Common. Studio: OF Core built an OF-01.
- Fighters: zone tag on the phone Fighter screen ("⚔ Old Factory · 18/min"), tap cycles unlocked zones; an out Fighter walks home first. Auto pick = best zone it kills a Common in 3 s.
- Fighters fight that zone's Commons (Core tier still rolls 60/25/10/4/1).
- 65 tests passed. Review: 0 serious; fixed "zone tap overrides a homing robot's next job".
- ⚠ Balance note: Raven's save got ~500K Scrap + ~8.9K Cores offline (8 h cap, lots of Legendary robots); the end-of-phase sim must check offline vs gate prices.
- **Robot tags (2026-12-20, grilled):** every robot (Fighters, Generator pad, Assembler workers) shows a floating tag within 120 studs: "Raven's" · code + rarity (+ mutation) in rarity colour · job pill — red "⚔ Fighter · 15 dmg · bag 7/10" (or "↩ Coming home"), green "⚙ Generator · +15 Scrap/s", blue "🔧 Assembler · +7.5× speed". Shared `RobotTag` module; Assembler worker tags stack so they don't overlap.
- **Fix (2026-12-20):** unticking a Fighter frees its place at once (it no longer counts while walking home to another job); its tag shows "↩ Coming home".
- **Fast Assembler spam (2026-12-20, Raven):** build toasts batched per 5 s ("+5 robots built · best OF-03 Epic", first build says its name); full shake+beam reveal only for Epic+ or mutations, small pop for the rest; Studio Output logs only Rare+ builds (`Config.Debug.logRareBuilds`, Studio only). **Release/playtest checklist: set logRareBuilds = false.**
- ⚠ Save size: fast workers add ~1 robot/s (Raven's save 800+ robots). The Step 3 Seller job (or a Storage cap) must keep the robot count down before the save gets large.
- **Robot cap (2026-12-20, Raven):** 100 robots + 10 per Rebirth, max 200 (skill nodes add later). Full = Assembler pauses ("Storage full 100/100", HUD "Robots 100/100" red, guide says free up robots); Cores stay. Sell price = zone Common kill Scrap x 5 x rarity/mutation mult (JY-01 25, OF-03 Epic 2,250) — Step 3 Seller uses it too. **One-time trim (approved, ran 2026-12-20):** Raven's save sold 716 robots for 200,950 Scrap, kept working + strongest (a build in progress finished after, so 101/100).

## Step 3 grill: Inventory + Seller (2026-12-20)
| Question | Answer |
|---|---|
| Inventory | Phone app, 3 tabs: Robots · Cores · Weapons. Robots strongest first, rarity filter; tap a robot = card (stats, job, 🔒 lock, Sell) |
| Seller numbers | Cap 1, +1 per Rebirth, max 5. Sells 1 robot every 10 s / (1 + 0.1 x Work Rate), min 1 s [DEFAULT]. Stands at a Sell Bin on the plot |
| Seller rules | Rarities (5 toggles, default Common), mutations (None/Gold/Rainbow/Glitch, default None), zones (default all), keep best N of each code (slider 0-10, default 3; best = mutation first, then oldest) |
| Rules screen | Phone > Robot Jobs > Seller > "Rules" button |
| Never sold | Working robots, 🔒 locked robots |
| Manual sell | Robot card > Sell > "Sell for 2,250?" Yes/No; grey if locked or working |
| Feedback | "+25 Scrap" pops over the Sell Bin; 5 s summary toast "Seller sold 4 robots · +3,100 Scrap" |
| Core pick | Inventory > Cores: tap a row to pin it (📌); Assembler builds it until gone, then highest zone/best |
| Price | Robots.sellPrice (zone Common kill Scrap x 5 x rarity/mutation mult) |
- **Step 3 built (2026-12-20):** Inventory app (Robots/Cores/Weapons tabs, robot card with 🔒 and Sell Yes/No, Core 📌 pin), Seller job at the Sell Bin with Rules screen (Robot Jobs > Seller > Rules). Studio: sold a JY-02 by hand (+50), lock/unlock, pinned and unpinned JY Common Core, a Legendary Seller (1 per 1 s) with Rare ticked sold ~7 robots per 5 s and the Assembler kept building (robots stayed under 100); rules saved after rejoin. Rare set back off, Seller unticked. 77 tests passed. Review: 0 serious; per-plot pcall added to the Seller tick.
- Known: rule taps are sent from the last view (two very fast taps can undo each other); working and locked robots count toward "keep best N".

## Step 4 grill: Robot levels (2026-12-20)
| Question | Answer |
|---|---|
| Where | Inventory robot card: "Level up", "+10", "Max" (as many as Scrap allows); shows cost + new Power first |
| Cost | Robot's sell price x 1.12^level (JY-01 L1->2 = 28, OF-04 Legendary = 7.6K); max level 50 |
| Gain | +8% of base stats per level (L50 = x4.9); Power and Work Rate |
| Selling | Seller never sells robots above level 1; selling refunds 50% of the Scrap spent on levels |
