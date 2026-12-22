---
tags: [pattern, data]
---
# Session-Locked Saving

Two versions in our games:

| | Deliver the Food | Rocket |
|---|---|---|
| Library | ProfileStore (vendored) | Own `Data.luau` |
| Store | `PlayerData_v1` | `PlayerData_v1`, key `u<UserId>` |
| Lock | ProfileStore session lock | stale after 300 s; Studio uses fixed job id "studio" |
| Load fail | — | 6 tries × 5 s, then kick |
| Autosave | yes | every 60 s; save + release on leave; save all on shutdown |

Rules we follow:
- Bump the store suffix only with a migration plan and owner approval.
- Save **IDs and stats**, rebuild names/income from Config on load so rebalancing reaches old saves.
- Split permanent vs per-run fields (Deliver the Food: career reset replaces only `career`).

LihFolk: [[Session Locking and Profile Libraries]] · [[Saving Correctly - Autosave and BindToClose]] · [[Data Schema Design and Migrations]] · [[Skill - Roblox DataStore Safety]] · [[Debugging DataStore Problems]]
