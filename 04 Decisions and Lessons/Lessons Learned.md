---
tags: [lessons]
---
# Lessons Learned

- **Enable Studio API access** or saving silently does nothing in Play Solo.
- **Rojo overwrites Studio edits** to synced scripts. Never map Workspace/Lighting/Assets.
- **Save the place file** after world work; Rojo doesn't back it up.
- **Rebuild display data from Config on load** so balance changes reach old saves.
- **Far parts get culled on low graphics** (Rocket sky at 400 studs).
- **Top-bar inset** shifts GUI centre vs camera centre; ignore inset for crosshairs.
- **Huge GLBs** (Tree elders ~10 MB) need decimation before import.
- **Big single-file scripts** (Rocket client ~980 lines) were fast for a trend game but should be split before Phase 4.
- **Unnamed commits** ("a") lose history — use `feat(scope): …`.
- **Test multi-client and cross-server locks** before shipping; both still untested.

LihFolk: [[Lessons Learned Index]] · [[Post-Mortem - Building a Melee Action Game]]
