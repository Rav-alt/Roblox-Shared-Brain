---
tags: [mistake]
game: all
---
# New files written through the bridge showed up twice in Studio
- What happened: every brand-new .luau file Claude wrote from the cloud appeared twice under Rojo. Two copies = two separate module states, so a service could talk to the wrong copy. Reconnecting the plugin did not help; the running `rojo serve` held the doubles.
- What Raven wanted: one copy of each script, no manual clean-up.
- Rule now: check: `tests/DuplicateScriptsTest.luau` fails on Play when it happens. Fix = Ctrl+C `rojo serve`, run it again, Connect. Edited (not new) files are fine.
- Also: a ProximityPrompt only shows when it is on screen. In Studio MCP tests, face the camera at the machine before pressing E.
