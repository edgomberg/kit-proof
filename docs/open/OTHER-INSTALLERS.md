# Working with another installer on the same Mac

For the person installing another system, and for the agent helping them.

## What the kit put where

| Place | What it is | Shared? |
|---|---|---|
| `~/MyOS/` | Your own folder: inbox, notes, projects, archive | Keep out. Never move or rename it. |
| `~/MyOS/90-system/` | Kit code, guard, step progress, safety log | Keep out. Do not edit. |
| `~/.claude/settings.json` | Claude Code settings | Shared. The kit only adds or removes its own entries. |
| `~/.claude/rules/friend-kit.md` | Rules the helper follows | Shared. |
| `~/.claude/agents/` | Five helper files, each marked `friend-kit: true` | Shared folder. The kit skips files it did not write. |
| `~/.claude/skills/<name>/` | Kit skills, each with a `.friend-kit` marker | Shared folder. The kit skips folders without its marker. |
| `~/Library/LaunchAgents/com.friendkit.*.plist` | Schedules: morning briefing, evening close, weekly review | Keep out unless you change schedules. |

## Pause switch

The guard blocks Claude from running install scripts. That is on purpose. If another installer must run, you pause the kit's guard. Do it in your own Terminal, never in a Claude chat.

```
bash ~/MyOS/90-system/kit/tools/pause.sh status
bash ~/MyOS/90-system/kit/tools/pause.sh on --plan
bash ~/MyOS/90-system/kit/tools/pause.sh on
bash ~/MyOS/90-system/kit/tools/pause.sh off
```

- `status` says ON, PAUSED or MISSING.
- `--plan` shows what would change and writes nothing.
- `on` moves only the kit's two hook entries out of `settings.json`. The saved copy is `settings-paused.json`.
- A dated backup of `settings.json` is made first. Nothing is deleted.
- Restart Claude Code after `on` and after `off`. An open session keeps its old hooks.
- Deny rules stay active while the guard is paused.
- After the other install, run `pause.sh off`, then `safety-check.sh`.

## For the agent

- Do not edit `guard.pl`, `prompt-guard.pl`, `gate/`, `PROGRESS.md` or `CHECKLIST.md`.
- If a kit guard blocks your command, name the rule and the person's step. Do not work round it.
- Ask the person to run `pause.sh on` in their own Terminal, then check `status` shows PAUSED.
- Some skill names are common to both systems. Whichever installer runs second skips a folder it did not make. Never overwrite it.

## Uninstall

```
bash ~/MyOS/90-system/kit/uninstall.sh
```

It removes the kit's schedules and moves the kit skills, folder and hooks to `~/MyOS/archive`. It does not delete your files.
