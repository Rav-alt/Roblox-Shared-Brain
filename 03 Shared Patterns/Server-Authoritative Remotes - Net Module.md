---
tags: [pattern, networking, security]
---
# Server-Authoritative Remotes — Net Module

- One registry module (`Shared/Net.luau`) declares every remote by name and kind. Server builds the folder at boot (`Net.init()`), clients `WaitForChild`. Never create remotes ad hoc.
- Client asks (`Request…` RemoteFunctions), server decides every value and pushes state (`…Updated` events). Client only animates.
- Rate-limit spammy requests (Deliver the Food: accept cooldown 0.25 s; Rocket: pump cooldown 0.15 s).
- Ownership checks on the server: in Rocket, pump / sell / slot prompts work only on your own plot, and other plots' prompts are hidden on the client.
- Anime MMO goes further: each remote has `args` specs and a `rateLimit`, validated before the handler runs.

LihFolk: [[Server Authority and Validation]] · [[RemoteEvents RemoteFunctions and Unreliable Remotes]] · [[Remote Abuse Patterns and Rate Limiting in Practice]] · [[Cookbook - Remotes and Networking]] · [[Skill - Roblox Secure Remotes]]
