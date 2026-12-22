---
tags: [bba, tech]
---
# Tech plan

Project: `C:\Projects\Roblox\BuildABotArmy` (from `_template`). Server decides everything; the client draws.

## Services (src/server, START_ORDER)
| Service | Job |
|---|---|
| DataService | ProfileStore save (from the template) |
| PlotService | 8 plots in a ring, assign on join, free on leave |
| CombatService | Player hits: range, cooldown, damage; enemy HP; drops |
| EnemyService | Spawns zone robots and timed bosses |
| AssemblerService | Core → robot timers, rarity and mutation roll, reveal |
| RobotService | Owned robots, levels, parts, slots, storage |
| JobService | Station assignment; simulates job output as numbers each tick; offline earnings |
| EvolveService | Job XP, class at 10 |
| SkillService | Skill tree purchases |
| RebirthService | Rebirth rules |
| TradeService | Locked two-sided swap, countdown |
| QuestService | Main, daily, streak, achievements |
| ShopService | Weapons, zones, passes, products, ProcessReceipt |
| LeaderboardService | OrderedDataStores |

## Save schema (PlayerData_v1)
```
scrap, cores = {rarity -> count}, rebirths, rebirthTokens,
weaponTier, zonesUnlocked, skills = {nodeId -> rank},
robots = { [id] = {code, rarity, mutation, level, jobXp, class?, parts={arms?,chip?,battery?}, station?} },
slots, stations, quests, dailyStreak, lastOnline, stats = {bossKills, scrapEarned}
```

## Rules for this game
Numbers in Config only · remotes in Net only · data via DataService only · trades lock both saves · paid odds shown · test 240 robots early.
