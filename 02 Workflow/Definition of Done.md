---
tags: [workflow, process]
---
# Definition of Done (from the Anime MMO CLAUDE.md)

1. Static checks pass (StyLua, Selene, luau-lsp).
2. Unit tests pass for any logic touched.
3. Studio playtest via MCP: start play, simulate input, read console, screenshot, stop.
4. No console errors from our code.
5. Committed with a clear message, e.g. `feat(combat): add tab targeting`.
6. Report honestly: passed / failed / not tested. Say what still needs a multi-client test.

## Non-negotiables (all games)
Original IP only · ask before anything irreversible (publish, DataStore wipe/migration, overwrite place, force-push) · work in the dev place, never live · server-authoritative · data-driven · small steps, one milestone per session · don't guess on design: offer 2–3 options, record the decision.

LihFolk: [[Build Test and Release Pipeline]] · [[Release Process and Rollbacks]]
