---
tags: [bba, map]
locked: 2026-12-19
---
# Plots and hub (Phase 0)

> Phase 2 replaces the flat ring with the mountain map: plots in a half-ring (radius 240) facing the mountain. See [[BBA - Mountain Map (future)]].

```
        [Space]   [Junkyard]
   [Military]  8 plots ring  [Old Factory]
              (hub center)
          [Neon City]
   invisible walls at the map edge
```

| Topic | Decision |
|---|---|
| Plot size | 100 x 100 studs, ring of 8 around the hub (radius 190) |
| Zones | Outer ring (radius 400), 200 x 180 each, color per zone |
| Locked zones | Visible, red wall + price sign (Old Factory 5K, Neon 75K, Military 1.5M, Space 40M) |
| Hub | Shop pad, Trade spot, 3 leaderboard boards, VIP lounge (grey-box blocks) |
| Spawn / respawn | Your own plot (SpawnLocation `Spawn` in each plot) |
| Plot pick | First free plot 1 to 8 |
| On leave | Plot held 60 s; quick rejoin gets it back; full server takes the oldest hold |
| Access | Plots are open (anyone can walk in) |
| Sign | Owner's name over the plot front; "Free plot" when free |
| Facing | Plot front faces the hub; Fight Gate at the front corner, toward the hub (changed 2026-12-19, mountain map) |
| Map edge | Invisible walls |
| World | Built in the Studio place (Workspace.Map, Workspace.Plots); code finds Plot1..8 by name |

Code: `PlotService.luau`, `Config.Plots`. Save test field: `lastOnline` (stamped on leave).
