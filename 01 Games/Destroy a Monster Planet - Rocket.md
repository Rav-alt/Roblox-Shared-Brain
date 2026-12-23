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
- Full tables: claude.ai Project "Rocket", `claude/eggs-and-sizes.md`. Sizes, shop, HP, saving and the egg flow (planet, parachute, carry, pod, hatch reveal, announcement) are built and solo tested (23 Dec). Incubator pods are replaced by free placing on your own plot (eggs cap 30, pets capped by slots; built and solo tested 23 Dec, rules in `claude/free-placing.md`). Egg art for zones 1 and 2 is in (23 Dec): one voxel egg per pet (pet colours + one feature, rarity ring at the base, see-through mutation tint), models in `ReplicatedStorage.EggModels`, sources in `art/eggs/`.
- Next (Raven, 23 Dec): pets and eggs together, one zone per chat, zones 3 to 8. Map redesign after, if usage is left, starting with Grill Me.

## Zone 3 art (23 Dec 2026, looks approved by Raven)
- Pebblino pebble in huge sneakers; Toastoroid angry toast on a crumb jet; Boulderino Bongo belly drum and stone fists; Sir Crunchalot potato knight with fry sword and chip shield; Grandpa Meteor burning elder with mustache, cane, orbiting rocks.
- Egg features: sneakers, butter pat, drum skin, plumed helmet, mustache. Sources: `art/pets/3 Rock Belt/`, `art/eggs/eggs3.glb`.

## Git history
Scaffold → phase 2 complete → Phases 1–3 (plots, saving, uncapped power, carry/place) `a17db14` → monster planet redesign `bf47b5a` → copy reference shot loop → aim view matches reference → fix aim view mouse (pointer reticle).

## Gotchas found
- Studio needs **Game Settings › Security › Enable Studio Access to API Services**, else Play Solo runs on fresh data and saves nothing.
- Sky drawn 400 studs away: farther parts get culled on low graphics.
- Aim HUD must ignore the top-bar inset so the crosshair equals the true camera centre.
- Ground/capsule monsters save as backpack items; names and income rebuilt from Config on load so rebalancing applies to old saves.

## Pet motion rule (Raven, 23 Dec 2026)
- Before any model work read `06 Mistakes\2026-12-23 creature motion did not match the creature`.
- No server hop: each pet's gait is only in `Config.PetAnim`. Every template needs the `Pet` tag. `PetAnim` has a `z` (forward) track.

## Remaining phases
4 Social (visit, trading w/o dupes) · 5 Retention (eggs/fusion, rebirth, 60 s tutorial) · 6 Content and art (50 monsters, planets) · 7 Monetization (2× power, auto pump, telescope view; odds disclosure) · 8 Release prep · then new launch/impact animation.
Open: HP, damage, range, prices are first guesses. Not tested: two clients, session lock across two real servers.

## LihFolk reading
[[Case Study - Steal a Brainrot]] · [[Teardown - Sol's RNG]] · [[Rarity Ladders and Drop Pacing Math]] · [[Drop Tables Rarity and Pity Systems]] · [[Trading Systems Without Duplication]] · [[Rebirth and Prestige System End to End]] · [[Paid Random Items and Odds Disclosure in Practice]] · [[Tycoon Plots and Droppers End to End]] · [[Projectile VFX - Muzzle, Travel and Impact]]

## Zone 4 looks (locked by Raven, 23 Dec 2026)
- Puffjup tiger-stripe fluffball; Stormcub cream cloud cub with gold forehead bolt; Bandit Tanuki loot-sack thief, goggles on forehead; Thunderwhale bolt-flank whale with cloud spout; Jovi King standing giant with cloud beard, crown, bolt sceptre, brown cape, orbiting cloudlets, big cloud fists.
- One shared cute face, own mood. Each pet its own main colour from the zone 4 palette. Size grows with rarity.
- Walk: each its own way (hop, waddle, trot, glide, stomp). Idle: one signature move each (puff up, ear flick, tail swish, spout bob, cloudlet orbit).
- Eggs: stripes and tuft, gold bolt, goggles, tail fluke, crown and beard.
- Preview sheet waits for approval: `art/pets/4 Giants Reach/zone4_preview.png`. Approved 23 Dec; imported and checked solo in Play.

## Zone 5 looks (locked by Raven, 23 Dec 2026)
- Brrbert chattering ice cube; Scarfini Penguini smug scarf model; Sluggo Freezo slug with ice pop on its back; Yeti Spaghetti noodle-mop yeti; Sovereign Chill walrus ice boss (shades, robe, ice crown).
- Meme faces; palette plus food accents (orange, pink, red); each moves its own way; outline A (also the zone 4 choice).
- Approved 23 Dec; imported and checked in Play. Sheet: `art/pets/5 Frozen Edge/zone5_preview.png`.

## Zone 6 looks (locked by Raven, 23 Dec 2026)
- Glimmite bubble jellyfish; Prism Ray manta with crystals on its back; Warpling sitting three-eyed cat in a portal ring; Novaserpent S-curve eel with star trail; Aurorion stag with star antlers and feathered light wings.
- Glowing visor eyes, own mood; zone 6 palette plus cyan and teal; outline A; size grows with rarity.
- Motion: bob and pulse; wing-ripple glide; trot with spinning ring; body wave; prance with front-and-back wing flap.
- Eggs: tentacles, shards, third eye and ears, wrapped tail, antlers and small wings.
- Approved 23 Dec; imported and checked solo in Play. Sheet: `art/pets/6 Nebula Sea/zone6_preview.png`.
- Gotcha: an installed pet model needs an invisible `Body` part (bounding box), or `AlienModel.build` errors.

## Zone 7 looks (locked by Raven, 23 Dec 2026)
- Murkling ink-blob imp; Gloomoth fluffy eye-spot moth; Hollowjaw skull-mask chomper hound; The Watcher giant floating eye with orbiting eyes; Umbra Matriarch crowned shadow spider queen.
- Mid violet bodies, lime glow, bone accents (darker would vanish in game light). Creepy-cute faces.
- Motion: imp squish-hop; moth flaps front and back; hound prowl with jaw snap; eye drifts, small eyes orbit; spider eight-leg scuttle.
- Eggs, one feature each: horns and ink drips; antennae and eye spots; jaw with teeth; one lidded eye; crown and spider legs.
- Outline A, size grows with rarity (as before). Sheet: `art/pets/7 Dark Expanse/zone7_preview.png`. Approved 23 Dec; imported and checked solo in Play.
- Gotcha: uploaded eggs arrive turned half round; after turning the parts back, reset the egg model WorldPivot.

## Zone 8 looks (locked by Raven, 23 Dec 2026)
- Gravbot robot on a rolling ball; Fluxhound energy wolf; Riftback rift-shell tortoise; Chronodrake clockwork dragon; Singulon horned black-hole god (redesigned: blade wings, sunburst halo, gauntlets, twice the size).
- Pale silver, orange glow, dark accents; Singulon adds gold trim. Glowing visor eyes, serious.
- Motion: ball rolls; gallop; slow four-beat plod with orbiting rocks; flies with front-and-back flap; floats with turning halo, disc and shards.
- Eggs carry one feature each. Sheet: `art/pets/8 Black Hole Rim/zone8_preview.png`. Imported and checked solo in Play.

## Mythic redesign (approved by Raven, 23 Dec 2026)
- Selenix nine-tailed moon fox with gold crescent; Ares Wyrm four-winged armoured dragon; Grandpa Meteor volcano titan with staff; Jovi King storm emperor on a cloud; Sovereign Chill on an iceberg throne under an aurora, shades kept; Aurorion six-winged star stag; Umbra Matriarch spider empress with web halo.
- A normal Mythic stands as big as a Huge (`petScale = 3` in `Config.Rarities`), about 45 to 57 studs. No size cap, rolled size multiplies on top. Eggs, hand, planets and reveal keep their size. Raven will redesign the map around it.
- Sources: `art/pets/Mythics/`. Old looks are in `ServerStorage.OldMythics` in the place.

## Map redesign (locked by Raven, 23 Dec 2026)
- Same 6-plot flower, about 2x bigger plots, chunky voxel cartoon. Per plot from the bridge: work area, pet pen with barn (replaces hangar), giant yard.
- Pets roam the pen, 1 per player visits the plaza; over about 60 studs go to the giant yard, shown at most about 150 tall.
- 10 pet slots; shop and sell only in the plaza; global leaderboard last.
- Full decisions and build order: claude.ai Project "Rocket", `claude/map-redesign.md`. Step 1 (plain layout) built and checked solo 23 Dec, `src/server/MapBuild.luau`. Step 2 (roaming, giants, plaza visits, 10 slots) built and checked solo 23 Dec. Step 3 (voxel art, nebula sky, trees, Raven and ZackPedrigal3 avatars as shopkeepers) approved and in the game 23 Dec; art in `ServerStorage.MapModels`, sources in `art/map/`. Next: step 4, phone performance.

## Skill tree and decorations (Grill Me 23 Dec 2026, waiting for "locked")
- 4 branches: Money (cash/s, sell value), Rocket (damage, pump power), Luck (mutation, size), Hatchery (hatch speed, pet slots). 5 nodes of +10% per boost, cash only, screen button. Replaces rebirth.
- Decorations: looks only, rotating stock every 4 h, up to 60 per plot. Themes: space base, alien garden, meme statues, cozy farm.
- No Robux for now. Build after the whole map redesign. Full decisions: claude.ai Project "Rocket", `claude/skill-tree-and-decor.md`.

## Pump mode, pet effects, rocket spot (23 Dec 2026)
- Pump: one press starts a pumping state with animation; range rises each stroke until you walk, jump or press STOP. Built, solo tested.
- Every pet has effects: zone theme, more with rarity, extra for Gold and Rainbow. Built, solo tested.
- The rocket stands beside the pump. Nothing may block the way from the pen to the plaza.
- Upgrade looks: 10 tiers each for rocket, telescope and pump, new theme and shape, growing, with a sign beside each machine. Sheets await approval. Details: claude.ai Project "Rocket", `claude/upgrade-looks.md`.

## Upgrade looks built (23 Dec 2026)
- Rocket, telescope and pump have 10 looks each. Upgrades are bought at the sign beside each machine (F), not in the plaza shop. The plaza shop sells pet slots now, decorations later.
- Prices follow the Steal an Egg ladder, up to $1Qa. Table: claude.ai Project "Rocket", `claude/upgrade-looks.md`.
- Old saves convert once (save version 2). Publish by restarting all servers; never roll back.
- Rule: never insert a tier into an existing list without a new save version. Adding at the end is safe.

## Phone performance (locked by Raven, 23 Dec 2026)
- Phones only, mid-range test phone, done = steady 30 fps. High/Low button on phones.
- No shadows except islands and big things. Hide moving sky details and small pets on far plots; giants stay.
- Built, solo tested on PC only. Far meshes use Roblox automatic LOD, no own light copies yet. Real phone test open.
