---
tags: [game, pets, collection]
project: C:\Projects\Roblox\lasso
started: 2026-12-10
status: assets-only
---
# Lasso

Pet-catching game (throw a lasso at creatures across themed zones). **Code is an empty Rojo scaffold** (`src/client|server|shared` init stubs, Rojo 7.7.0). No Studio place was open to check for in-Studio scripts.

## Assets on disk
- `assets/pets/*.glb` — 30 creature models:
  - Farm / meadow: barn_pig, farm_chick, honey_cow, clover_sheep, meadow_bunny, golden_goose
  - Swamp / marsh: bog_frog, marsh_gator, swamp_turtle, swamp_hydra, moss_golem, glow_firefly
  - Desert / canyon: canyon_fox, dune_camel, sand_lizard, sun_scorpion, meerkat_scout
  - Ocean: coral_whale, reef_shark, puffer_king, neon_manta, abyssal_kraken, frost_titan_crab
  - Cosmic: cosmic_dragon, solar_phoenix, void_drake, void_serpent, nebula_owl, starlight_cat, astral_leviathan
- `assets/rigged/` — rigged bosses: cosmic_dragon_rig, solar_phoenix_rig, void_serpent_rig.
- `assets/PetAnimations.rbxmx` — pet animation set (38 KB).

> Zone grouping above is inferred from file names — confirm against the design doc.

## Next
Write `GAME_CONTEXT` decisions (zones, rarity per pet, lasso mechanic), then reuse patterns: [[Plot per Player]], [[Rarity, Luck and Mutations]], [[Session-Locked Saving]].

## LihFolk reading
[[Pet Hatching and Following End to End]] · [[Teardown - Ride A Pet]] · [[Case Study - Pet Simulator 99]] · [[Wildlife and Ambient Creature AI - Passive, Neutral and Hostile]] · [[Grabs, Carries and Throws - Moving Players Safely]]
