---
tags: [game, robots, automation]
project: C:\Projects\Roblox\BuildABotArmy
status: phase-3-grill
locked: 2026-12-19
---
# Build a Bot Army

**Pitch:** Smash robots, turn their Cores into your own robots, give each robot a job, and grow an army that fights, collects and builds for you, even while you're offline.

```mermaid
flowchart LR
  A[Click-fight robot] --> B[Drops Core + Scrap]
  B --> C[Assembler builds robot]
  C --> D[Give it a job]
  D --> E[Robots fight, collect, build, generate]
  E --> F[Upgrade: parts, levels, skill tree]
  F --> A
  F --> R[Rebirth]
```

| Area | Decision | Doc |
|---|---|---|
| Core loop | Fight → Core → Assembler → robot → job → upgrade | [[BBA - Core Loop]] |
| Robots | 25 types (5 per zone), 5 rarities + 3 mutations, model codes | [[BBA - Robots]] |
| Zones and bosses | 5 zones, unique giant boss per zone, every 15 min | [[BBA - Zones and Bosses]] |
| Jobs | Fighter (bag, walks loot home), Assembler worker, Generator. Collector dropped 2026-12-19; more jobs later. Robot phone built (step 4); Assembler worker built (step 5); robot slots built (step 6, 3 shared); offline earnings built (step 7, 50%, 8 h) | [[BBA - Jobs and Stations]] |
| Twist | Evolve by job · watch your army live · Boss Cores | [[BBA - Evolve by Job]] |
| Economy | Scrap + Cores, capped offline earnings | [[BBA - Economy and Numbers]] |
| Progression | Levels, parts, 4-branch skill tree, Rebirth | [[BBA - Progression]] |
| Phase 3 | Order: weapons, zones, levels, parts, skills. Menus on the phone. Cores per zone. Weapon kept on Rebirth. Step 1 weapon tiers built; per-job caps; Step 2 zones 2-5 + Fighter zones built (2026-12-20) | [[BBA - Phase 3 Progression]] |
| Social | Visit, trade robots, co-op bosses | [[BBA - Social and Trading]] |
| Robux | Passes, dev products, luck boosts, Premium Core | [[BBA - Monetization]] |
| UI | Bottom bar: Robots, Factory, Skills, Shop | [[BBA - UI and HUD]] |
| First 60 s | Kill → Core → first robot in 10 s | [[BBA - Onboarding]] |
| Feel and audio | Hits, Assembler reveal, evolve, Scrap pickup · synth per zone | [[BBA - Game Feel and Audio]] |
| Performance | Show all 30 per player, far robots simplified. 240-bot test: 60 fps, ~0 KB/s; with real jobs 55-60 fps, server 60: Phase 2 PASS (2026-12-19) | [[BBA - Performance]] |
| Quests | Main chain, dailies, streak, achievements, 3 leaderboards | [[BBA - Quests and Leaderboards]] |
| Plots and hub | 8 plots ring, hub, zone ring, spawn on plot | [[BBA - Plots and Hub]] |
| Phase 1 | Core loop decisions (locked 2026-12-19) | [[BBA - Phase 1 Core Loop]] |
| Mountain map | Ledges + zig-zag + spiral top, plots half-ring at the base (grey-box built 2026-12-19) | [[BBA - Mountain Map (future)]] |
| Tech | Services, remotes, save schema | [[BBA - Tech Plan]] |
| Version 1 | Full loop + 5 zones + trading, release when finished | [[BBA - Roadmap]] |
| Every answer | All 10 grill rounds | [[BBA - Grill Log]] |

**Platform:** phone and PC equally, all ages. **Server:** 8 players.
