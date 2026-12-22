---
tags: [game, delivery, roguelite]
project: C:\Projects\Roblox\DeliverTheFood
started: 2026-10-19
last_commit: 2026-10-24
status: phase-1
---
# Deliver the Food — "Bilis Eats"

**Pitch:** roguelite food-delivery game in a bright, blocky, classic-Robloxian **Philippine city**. Each in-game day you race a rising cash goal (₱) before midnight. Hit it → next, harder day. Miss it → career resets to Day 1; permanent upgrades stay.

Design docs live in the claude.ai Project (`GAME_CONTEXT.md` hub, plus `SYSTEMS.md`, `CONTENT.md`, `TECH_NOTES.md`) — not in the repo.

## Core loop
Accept order on phone UI → ride to merchant pickup pad (stand 2 s) → ride to customer drop-off (stand 1.5 s) → payout → repeat until midnight → goal check.

## Systems built (src/)
| Service (server) | Job |
|---|---|
| `DataService` | ProfileStore, `PlayerData_v1`, session lock, autosave. Permanent vs per-career fields. |
| `DayCycleService` | Per-player 5-min day, 6:00 AM → midnight, goal check via `DayLogic` |
| `OrderService` | Pool of 4 offered orders, accept validation, cargo slot limit, accept rate-limit 0.25 s |
| `DeliveryService` | Pickup / drop-off zones (pad range 16 studs) |
| `EconomyService` | Pays out via `Economy.payout` |
| `FuelService` | Motor fuel burn while moving, empty-tank push speed, refuel; owns WalkSpeed |
| `VehicleService` | Owned / equipped vehicles, buy |
| `ShopService`, `NPCService` | Stubs |

Client: `HudController`, `OrderUIController`, `VehicleController`, `CameraController`, `VfxController`.

## Key numbers (`Shared/Config.luau`, all [DEFAULT] → tune in playtest)
- Day: 300 s, 6 AM–24:00. Max 8 players. Currency `₱`.
- Goal curve: 500, 700, 950, 1250, 1650, 2150, 2800, 3600, 4600, 5900, then ×1.30/day.
- Payout = (base fare − 20% platform fee) + tip, × (1 + streak bonus). Base fare = ₱35 + ₱0.10/stud. Tip up to 40% of fare, falls linearly to 0 over a 120 s soft timer. Streak +5%/delivery, cap +50%.
- Fuel: 0.6 units/s while moving (> 4 studs/s), ₱2/unit, empty push speed 10.

## Content (data rows, original IP)
- **Vehicles:** Bayani Bike (free, 2 slots, no fuel) · Rusty Scooter ₱1,200 (×1.4, 3 slots, 50 fuel) · City Underbone ₱4,500 (×1.6, 4, 80) · Big Bike ₱12,000 (×1.9, 5, 120).
- **Merchants (Zone 1):** Adobo Atbp. (Adobo, Lumpia) · Chikinini (Chicken & Rice) · Sisig Sarap (Sisig).
- **Food:** Chicken Adobo, Lumpia Pack, Chicken & Rice, Sizzling Sisig (category hot/dry/drink/dessert, cosmetic for now).

## Remotes (`Shared/Net.luau`, folder `BilisEatsNet`)
DayStateChanged, OrdersUpdated, RequestOrders, RequestAcceptOrder, DeliveryResult, WalletUpdated, VehicleUpdated, FuelUpdated, RequestPurchase. See [[Server-Authoritative Remotes - Net Module]].

## Tests (`tests/`, mapped to ServerStorage.Tests)
Own tiny runner (`runner.luau`, describe/it/expect), auto-runs in Studio after boot. Suites: DataReset, DayLogic, Economy, FuelLogic, GoalCurve. See [[Pure Logic Modules and Unit Tests]].

## Git history
1. Phase 1 foundation — Rojo project, architecture, Net/Config/Types, stubs
2. ProfileStore DataService + per-player DayCycleService, goal curve, unit tests
3. Zone 1 grey-box block (`places/dev.rbxl`)
4. Starter bike + buyable motor + fuel burn/refuel (Phase 1 part 5)
5. "a" (unnamed last commit, 24 Oct)

## Golden rules (from README)
Original IP only · server-authoritative · data-driven (new content = new data) · edit `src/`, never Studio scripts.

## Open / next
- Shop, NPC services are stubs; skills, account tiers, weather, modifiers are data placeholders.
- Food handling traits (hot cools, drinks spill) planned later.
- Untested: multi-client.

## LihFolk reading
[[Vehicle Ownership and Anti-Exploit - Server-Checked Driving]] · [[Vehicle Controls on Phone and Gamepad - Input Actions for Throttle and Steer]] · [[Off-Screen Objective Markers and Waypoint Arrows]] · [[Lighting Mood and Time of Day]] · [[Testing Time-Based Features with a Controllable Clock]] · [[Economies and Currencies]] · [[Core Loops and Session Design]]
