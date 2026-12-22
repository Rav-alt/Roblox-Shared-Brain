---
tags: [workflow]
---
# Dev Workflow — Rojo, Rokit and Studio

Used by every game in `C:\Projects\Roblox`.

## Tools
- **Rokit** pins tool versions per project (`rokit.toml`): Rojo 7.7.x, StyLua 2.1.0, Selene 0.30.0 (Deliver the Food); Anime MMO adds Wally and luau-lsp.
- **Rojo** syncs **code only** (`src/`, `tests/`) into Studio. World, lighting, terrain and `Assets` folders live in the place file.
- **Git** per project; commit after each phase (`feat(scope): …`).
- **Claude** as lead developer; Jhon/Raven as designer who makes final calls. Design source of truth = `GAME_CONTEXT.md` in a claude.ai Project, not in the repo.
- **Roblox Studio MCP** for world building, playtests, console reads, screenshots. **Blender MCP** for models.

## Each session
```powershell
rokit install      # first time only
rojo serve         # then Connect in the Studio Rojo plugin
```
Edit files in `src/`. Never edit a synced script inside Studio — Rojo overwrites it.

## Studio settings to remember
- Game Settings › Security › **Enable Studio Access to API Services** (for saving tests).
- Save the world to `places/dev.rbxl` after world changes (it is the only backup of non-Rojo content).
- Keep `"$ignoreUnknownInstances": true` on service nodes so Rojo can't delete Studio-built content.

## LihFolk
[[External Tooling - Rojo Wally Selene StyLua]] · [[Code Pipeline - Rojo Git and CI]] · [[Git and Source Control for Roblox]] · [[Working with AI Assistants in Studio]]
