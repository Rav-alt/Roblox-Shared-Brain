---
tags: [workflow, template]
---
# Project Layout Template

```
src/
  shared/  -> ReplicatedStorage.Shared   (Config, data rows, pure logic, Types, Net)
  server/  -> ServerScriptService.Server (one service per system; init.server boots them in order)
  client/  -> StarterPlayerScripts.Client (controllers, UI, VFX)
tests/     -> ServerStorage.Tests        (unit tests, auto-run in Studio)
places/    -> dev.rbxl backup
rokit.toml, default.project.json, selene.toml, stylua.toml
```
Boot order (Deliver the Food): Data → DayCycle → Order → Delivery → Economy → Fuel → Vehicle → Shop → NPC. Each service is required with `pcall` and started with `pcall(service.Start)` so one broken service doesn't kill the server.

Rocket uses a flatter variant: one big `init.server.luau` + `init.client.luau` and `src/world`, `src/assets` as `.model.json` placeholder models — fast for a trend game, harder to grow.

See [[Data-Driven Config]], [[Server-Authoritative Remotes - Net Module]].
