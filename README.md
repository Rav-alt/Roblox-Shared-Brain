# How to use the Roblox Shared Brain

Shared notes for our Roblox games. Plain Markdown, best read in Obsidian.

```
Pull  ->  Read  ->  Build  ->  Write back  ->  Commit  ->  Push
```

## First time

1. Install [Git](https://git-scm.com/downloads) and [Obsidian](https://obsidian.md).
2. Run `git clone https://github.com/Rav-alt/Roblox-Shared-Brain.git`
3. In Obsidian choose **Open folder as vault** and pick the `Roblox-Shared-Brain` folder.
4. Start at [00 Home](00%20Home.md).

To push, you need to be a collaborator on the repo. Ask Raven.

## Every session

| When | Do |
|---|---|
| Before editing | `git pull` |
| Before building | Read the game note, search `06 Mistakes`, open the [Roblox Playbook](07%20Playbook/Roblox%20Playbook.md) |
| After building | Write decisions and mistakes back (table below) |
| When done | `git status`, `git add "<file>"`, `git commit -m "what changed"`, `git push` |

If the push is rejected, run `git pull`, fix any conflicts, then push again.

## Where to write

| You have | Put it in |
|---|---|
| A game decision or status | `01 Games/<game>.md` |
| A setup or tool step | `02 Workflow` |
| A system you can reuse | `03 Shared Patterns` |
| A lesson or decision across games | `04 Decisions and Lessons` |
| A mistake and the rule that stops it | `06 Mistakes`, one file each, named `YYYY-MM-DD short title.md` |
| A change to how we build | `07 Playbook` |

## With an AI assistant

Give it access to the folder and say:

> Read the game note, `06 Mistakes` and `07 Playbook/Roblox Playbook.md` before you start. Write decisions and mistakes back when you finish.

## Rules

- No passwords, API keys or cookies.
- No personal notes. Keep those in your own vault.
- Change scripts in the game's repo, never in Studio.
- Links that don't open point to notes that are not shared.
