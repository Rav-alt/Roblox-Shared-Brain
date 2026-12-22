---
tags: [pattern, design]
---
# Data-Driven Config

- All tuning lives in `Shared/Config.luau`; no magic numbers in services. Provisional values tagged `[DEFAULT]`.
- Content is rows, not systems: Vehicles, Food, Merchants (Deliver the Food); Rarities, Planets, Pumps, Rockets, Telescopes (Rocket).
- Tier lists: player attribute `PumpTier` / `RocketTier` / `TelescopeTier` index the list; entry 1 owned at start.

LihFolk: [[Balancing with Spreadsheets and Data]] · [[Global State and Live Config]] · [[Simulating an Economy Before Launch]]
