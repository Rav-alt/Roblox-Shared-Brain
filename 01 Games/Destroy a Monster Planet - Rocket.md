---
tags: [game, trend, rng, collection]
project: C:\Projects\Roblox\Rocket
started: 2026-12-06
last_change: 2026-12-10
status: phases-0-3-done + redesign
---
# Destroy a Monster Planet (folder `Rocket`)

**History of the name:** "Launch a Rocket to Steal an Alien" → redesigned 6 Dec 2026 to **"Destroy a Monster Planet"**. Code still says "alien" internally (save format); players see "monster". Full plan: `Rocket/PLAN.md` (source of truth with the claude.ai doc *Launch a Rocket — Game Context*).

## Loop (current)
Pump **range** → look through the **telescope** on your plot → aim at monster planets in your own sky → fire rockets (camera rides along, two dice roll luck) → break the planet within 30 s of first hit → its monster goes straight to your hand → place it in the **hangar** to earn cash/s → buy better pump / rocket / telescope / slots.

## Locked decisions (6 Dec 2026)
- Mobile and PC equally; touch + mouse; fits phone screens. Audience: everyone.
- 10 planets × 5 monsters = 50 at launch. One style per planet (cute chibi, brainrot meme, sci-fi, creepy).
- Own plot per player (6 per server, 3×2 layout, 7th is kicked → set Max Players 6).
- "Steal" = from planets only, never from other players. Visiting and trading planned.
- Release only when every phase is done. No date.

## Numbers (`src/shared/Config.luau`)
- Rarities (weight / income): Common 70/1 · Rare 22/3 · Epic 6/10 · Legendary 1.6/40 · Mythic 0.4/200. Secret "Starbeast" 1/2000 on planet 8+, income 2000.
- Mutations: Gold 1/50 ×2 · Rainbow 1/500 ×5. Luck scales chance by luck^0.7.
- Shot luck = rocket luck × (d6 + d6).
- Planets (distance / HP / income mult): Moon 10/20/1 → Mars 50/120/3 → Asteroid Belt 150/500/6 → Jupiter 400/1.5K/15 → Saturn 1K/5K/40 → Neptune 2.5K/15K/100 → Ice Comet 6K/60K/250 → Nebula 15K/150K/600 → Dark Star 40K/400K/1.5K → Black Hole 100K/750K/4K.
- Pumps (range/press, cost): Hand 1 free · Foot 4 $1K · Turbo 25 $500K · Fusion 150 $75M.
- Rockets (dmg, luck, cost): Starter 6 ×1 · Scout 35 ×1.5 $2K · Cruiser 300 ×2 $75K · Voyager 2.5K ×3 $2.5M · Titan 20K ×5 $80M · Nova 80K ×8 $2.5B · Singularity 200K ×12 $80B.
- Telescopes (max planet, zoom): Spyglass 2/1.5 · Backyard 4/2 $3K · Observatory 6/3.5 $400K · Deep-space array 8/6 $60M · Cosmic eye 10/10 $5B.
- Sky: 4 planets per player, untouched leave after 60 s, 30 s destroy window. Hangar slots 4–6 cost $100 / $1K / $10K. Bag 10. Sell = 30 s of income. Autosave 60 s.

## Code map
- `src/server/init.server.luau` (~600 lines): plots, items (Tool in backpack or placed on slot), cash tick, pump, shop `Buy`, `Sell`, hangar slots, per-player sky, `Fire` hit logic, saving glue.
- `src/server/Data.luau`: DataStore `PlayerData_v1`, key `u<UserId>`, own session lock (stale after 300 s), load retries 6×5 s then kick, save 3 tries. See [[Session-Locked Saving]].
- `src/shared/Launch.luau`: pure math (odds, income, sky paths, aim, rolls) + `Launch.selfCheck()` balance asserts.
- `src/client/init.client.luau` (~980 lines): HUD, shop, sell list, telescope aim view, ride-along, dice, reveal.
- `src/world/*.model.json` (LaunchPad, Pump, Hangar, SellStand, Telescope, Spawn) and `src/assets/*.model.json` (Rocket, Capsule, MonsterDummy, PlanetSurface): placeholder Part models built in JSON.
- Remotes: `Fire` (RF: aim → target, dice, luck, damage), `Sky`, `Strike`, `Buy`, `Sell`.

## Zones revamp (22 Dec 2026)
- 8 zones x 5 planets = 40 monsters. Full decisions: claude.ai Project "Rocket", `claude/zones-revamp.md`.
- Step 1: 8 full rings around the base (the one-side staircase was rejected).
- Step 2 (built, solo tested): shared planets, most damage wins, 60 s escape, 10 s respawn, old private sky removed. Not tested with 2 players.
- Open: Dark Star and Black Hole have no ring.
- Step 3 Warhead (built, solo tested 22 Dec): endless levels, +10% flat per level, $50K x1.5 per level, own stand on the plot, E opens a panel.
- Step 4 (agreed, not built): all placed monsters add up. Common/Rare/Epic/Legendary/Mythic/Secret +2/5/10/20/50/100%, Gold x2, Rainbow x5.
- Step 5 (open): Raven approves the 40 monsters before any art. Styles mixed by zone, Claude invents names.

## Eggs and sizes (locked 23 Dec 2026)
- Won monsters are eggs that hatch once. 9 sizes, Tiny x0.25 to Planetary x12, multiply cash and hangar damage. Bigger eggs take up to 8 h, also while offline.
- One shot removes at most 25% of a planet. 10 rockets, up to $100T. This replaces the rocket, telescope, pump and HP numbers above.
- Full tables: claude.ai Project "Rocket", `claude/eggs-and-sizes.md`. Sizes, shop, HP, saving and the egg flow (planet, parachute, carry, pod, hatch reveal, announcement) are built and solo tested (23 Dec). Incubator pods are replaced by free placing on your own plot (eggs cap 30, pets capped by slots; built and solo tested 23 Dec, rules in `claude/free-placing.md`). Egg art for zones 1 and 2 is next.

## Git history
Scaffold → phase 2 complete → Phases 1–3 (plots, saving, uncapped power, carry/place) `a17db14` → monster planet redesign `bf47b5a` → copy reference shot loop → aim view matches reference → fix aim view mouse (pointer reticle).

## Gotchas found
- Studio needs **Game Settings › Security › Enable Studio Access to API Services**, else Play Solo runs on fresh data and saves nothing.
- Sky drawn 400 studs away: farther parts get culled on low graphics.
- Aim HUD must ignore the top-bar inset so the crosshair equals the true camera centre.
- Ground/capsule monsters save as backpack items; names and income rebuilt from Config on load so rebalancing applies to old saves.

## Remaining phases
4 Social (visit, trading w/o dupes) · 5 Retention (eggs/fusion, rebirth, 60 s tutorial) · 6 Content and art (50 monsters, planets) · 7 Monetization (2× power, auto pump, telescope view; odds disclosure) · 8 Release prep · then new launch/impact animation.
Open: HP, damage, range, prices are first guesses. Not tested: two clients, session lock across two real servers.

## LihFolk reading
[[Case Study - Steal a Brainrot]] · [[Teardown - Sol's RNG]] · [[Rarity Ladders and Drop Pacing Math]] · [[Drop Tables Rarity and Pity Systems]] · [[Trading Systems Without Duplication]] · [[Rebirth and Prestige System End to End]] · [[Paid Random Items and Odds Disclosure in Practice]] · [[Tycoon Plots and Droppers End to End]] · [[Projectile VFX - Muzzle, Travel and Impact]]
