---
tags: [pattern, performance]
---
# Phone Performance

Built in Rocket (23 Dec 2026), checked on PC only. Real phone test still open.

| Step | Do |
|---|---|
| 1 | Measure first in Play: fps, triangles, shadow parts |
| 2 | Check MeshPart `RenderFidelity`: `Automatic` already lightens far meshes, so no own light copies yet |
| 3 | Phones only (touch, no keyboard): shadows off on pets and small parts |
| 4 | Hide moving sky details and small pets on other players' far plots |
| 5 | High/Low button, resets on rejoin, nothing saved |

- Rocket, PC, High to Low: shadow parts 1,087 to 55, fps 31-34 to 39, triangles about the same.
- Code: `Rocket/src/client/LowGraphics.client.luau`, numbers in `Config.Phone`.
