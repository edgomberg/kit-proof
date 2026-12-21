# Friend Kit + AI Operating System

Version 0.3.2. A kit that sets up a personal AI helper on a Mac. It is made for people who are not technical.

## What it is

- One start page. One prompt to paste into Claude Code.
- Then one command: `/myos`.
- The helper walks you through 21 steps (0 to 20) in 3 sittings.
- Each step has a gate. A step is done only when its checks pass.
- Each step has a class: auto, one click or you. See STEP-CLASSES.md.
- Your files live in `~/MyOS`. The kit lives in `~/MyOS/90-system/kit`.

## The three sittings

1. The safe start (about 45 min).
2. Make it yours (about 55 min).
3. Your daily helper (about 75 min).

## What you get

- Starter jobs (skills): briefing, inbox, calendar, drafts, trips, notes.
- Helper agents: setup guide, doctor, researcher, critic, chief of staff.
- A safety guard that blocks risky actions before they run. See GUARD.md.
- A voice you pick: plain, playful or spicy.
- A mode check that tells you if "no asking" mode is on. See MODE-CHECK.md.
- A check-in note you read first and send yourself. See CHECK-IN-NOTES.md.

## Rules it keeps

- Nothing is sent, posted or paid without your yes.
- Secrets never go into chat.
- Deleting means moving to an archive, so it can be undone.
- A guard block never stalls a sitting. The helper says what was blocked in one line and goes on.

## Read next

START-HERE.md, GLOSSARY.md, STEP-CLASSES.md, GUARD.md, UPDATE.md, WHAT-FRIENDS-HIT.md, OTHER-INSTALLERS.md, MODULES.md, VOICE.md, BUILD-PHASES.md, PROMPT-STRATEGY.md. Agents: see `llms.txt`.
