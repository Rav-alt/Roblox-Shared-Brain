---
tags: [bba, economy]
---
# Economy and numbers

All values are **[DEFAULT] first guesses**, tuned in playtest. They live in `Config.luau`.

| Currency | Earned from | Spent on |
|---|---|---|
| Scrap | Kills, Generators, offline | Levels, parts, weapons, zone unlocks, skill nodes |
| Cores | Kill drops (by zone and rarity) | The Assembler |
| Rebirth Tokens | Rebirth | Skill tree (permanent nodes) |

## Player weapon (Shop)
| Tier | Weapon | Damage | Cost |
|---|---|---|---|
| 1 | Wrench | 1 | free |
| 2 | Stun Baton | 4 | 500 |
| 3 | Blaster | 20 | 25K |
| 4 | Plasma Hammer | 120 | 800K |
| 5 | Ion Cannon | 900 | 30M |

## Robot base stats (Common, level 1, × rarity multiplier)
| Zone | Power | Speed | Work Rate | Enemy HP |
|---|---|---|---|---|
| Junkyard | 1 | 10 | 1 | 5 |
| Old Factory | 5 | 12 | 4 | 60 |
| Neon City | 30 | 14 | 20 | 900 |
| Military Base | 200 | 16 | 120 | 15K |
| Space Station | 1.5K | 18 | 800 | 300K |

- **Level up:** cost = 50 × 1.25^level Scrap, +8% stats per level, max level 50.
- **Generator:** Work Rate × 1 Scrap/s.
- **Offline:** 50% of online rate, cap 8 h.
- **Rebirth:** needs 50M Scrap (~1 h), gives ×1.5 Scrap per rebirth (stacking) + 1 Rebirth Token.

Check the pacing with a simple simulation before launch: [[Simulating an Economy Before Launch]] · [[Economy Inflation Sinks and Faucets Math]].
