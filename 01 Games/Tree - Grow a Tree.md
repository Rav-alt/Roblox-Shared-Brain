---
tags: [game, grow, idle]
project: C:\Projects\Roblox\tree
started: 2026-11-13
status: assets-only
---
# Tree (grow-a-tree game)

Only models exist (`tree/model`), no code or place. Every species has the same growth ladder:

**seed → baby treeling → teen treeling → treeling → elder treeling**, plus a **log** item.

| Species | Files | Note |
|---|---|---|
| Oak | seed, baby, teen, treeling, elder, log | elder 9.8 MB — heavy |
| Maple | seed, baby, teen, treeling, elder | no log yet; elder 9.8 MB |
| Birch | seed, baby, teen, treeling, elder, log | light (≤1 MB) |
| Palm | seed, baby, teen, treeling, elder, log | |
| Willow | seed, baby, teen, treeling, elder, log | elder 9.7 MB |

"Treeling" naming suggests trees are creature-like (pets that grow).

## To fix before import
Elder oak/maple/willow and treeling maple/oak/willow are 4–10 MB GLBs: decimate before Roblox import. See [[Art Budgets - Triangles Draw Calls Memory]] and [[Skill - Roblox Asset Import]].

## LihFolk reading
[[Case Study - Grow a Garden]] · [[Low-Poly Tree Set Worked Example]] · [[Testing Time-Based Features with a Controllable Clock]] · [[Genre Playbook - Simulators]]
