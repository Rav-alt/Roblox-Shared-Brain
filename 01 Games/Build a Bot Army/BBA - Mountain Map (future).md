---
tags: [bba, map]
status: grey-box built 2026-12-19 (Phase 2 step 1)
added: 2026-12-19
---
# Mountain map: layout (locked 2026-12-19)

Replaces the flat zone ring. Bee Swarm-style climb: copy the **layout idea** only. Own terrain, art and names.

![[BBA - Mountain Map top view.svg]]

```
SIDE VIEW (front face)
          .-[SS]-.   summit y 260, spiral wraps behind the peak
         ( peak  )
       z  [ MB ]     y 190   gate 1.5M
       z
     [  NC  ]        y 130   gate 75K
       z  zig-zag ramp
    [   OF   ]       y 70    gate 5K
       z
   [    JY    ]      y 10    foot, free
 ===trailhead + launch pads===
   [ Hub plaza ] + half-ring of 8 plots
```

## Decisions
| Topic | Decision |
|---|---|
| Shape | Hybrid: wide zone ledges on the front face, zig-zag ramps between them, last climb (MB to SS) spirals round the peak |
| Size | Medium: ~250 studs up, ~90 s walk base to summit |
| Ledges | Flat floor, bumps from props. 150 x 180 each (was 200 wide, changed 2026-12-19 for walk time) |
| Boss arena | Flat circle on the back half of each ledge. Robots wander the front half |
| Cliffs | Cliff face under each ledge matches the zone above (rust, pipes, neon, bunkers, metal panels) |
| Plots | Half-ring of 8 facing the mountain, radius 240 (190 is too small for 8 x 100 on a half circle) |
| Hub | Round plaza in the middle of the half-ring. Shop, Trade, 3 boards, VIP lounge. Big trailhead arch on the mountain side |
| Gates | Wall across the ramp into each locked ledge, price sign: 5K / 75K / 1.5M / 40M |
| Launch pads | 4 pads at the trailhead (OF, NC, MB, SS). Unlocked zones only; server checks. Locked pads glow red with the price |
| Glide | Free from the start. No walls on open edges: stepping off starts the glide, lands lower down |
| Fight Gate | Front corner of the plot, toward the hub (changed from "back", Phase 0) |
| Robot path | Same trail as players, ghost (no collision). Fixed waypoints: plot spur, hub, trailhead, ramps, ledge |

## Numbers [DEFAULT]
| Ledge | Height (y) | Gate | Ramp in |
|---|---|---|---|
| Junkyard | 10 | free | trail from hub |
| Old Factory | 70 | 5K | zig-zag, ~20 deg, ~175 studs |
| Neon City | 130 | 75K | zig-zag, ~20 deg, ~175 studs |
| Military Base | 190 | 1.5M | zig-zag, ~20 deg, ~175 studs |
| Space Station | 260 | 40M | spiral behind the peak |

## Tech impact (Phase 2)
- Waypoints: one shared trunk (hub to each ledge) + 8 plot spurs. No PathfindingService (240 robots).
- Far robots stay simplified (see [[BBA - Performance]]).
- Gate, pad and waypoint positions go in `Config.luau`; world folders backed up to `places/world.rbxm`.
- Old flat zone ring and plot ring radius 190 are replaced in the blockout.

## Grey-box build (Phase 2 step 1, 2026-12-19)
| Grill answer | Choice |
|---|---|
| Scope | Shape + walls only. Pads glow red, no teleport yet. Gates are walls with price signs, no buying yet. Glide later |
| Material | Parts (blocks + wedges) |
| Old flat ring | Deleted. JY-01 now wander the Junkyard ledge front half |
| Done check | Walk test + Phase 1 still works + unit test |

| Built | Value |
|---|---|
| Ledge fronts | z -200 / -380 / -560 / -740 / -920 (mountain toward -Z, hub at 0,0,0) |
| Ramps | 16 wide, 18.4 deg, sides alternate R / L / R. Gate wall at each ramp top |
| Spiral | MB back-left, round the back, up the right side. SS gate at its foot |
| Plots | Radius 240, arc -15 to 195 deg (210 deg: 180 made the 100x100 plots overlap at the inner corners) |
| Code | Numbers: `Config.Mountain`, `Config.Plots.ring*`. Builder: `scripts/BuildMountain.luau` (run in Edit after changing numbers) |

**Walk test:** every ledge reachable, summit reached. Route ~1900 studs JY foot to summit = **~119 s** at WalkSpeed 16 (target ~90 s). Crossing each ledge between zig-zag ramps adds the time. Tune later: shorter ledges, ramps on the cliff face, or a speed skill node.

**Walk fix (2026-12-19, Raven's pick):** ledges 200 to 150 wide, WalkSpeed 16 to 18 (`Config.Player.walkSpeed`), spiral starts on the right where the NC ramp arrives (spiral now goes right, back, left). Junkyard foot to summit ~**90 s**. Unit test checks 75-95 s.
