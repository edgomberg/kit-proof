# Modules

## Skills
Small jobs the helper does when you ask. All are safe by default: they read, draft or list. None send, book or pay.
Daily: `briefing`, `today-calendar`, `inbox-triage`, `evening-close`, `weekly-review`.
Writing: `draft-reply`, `writing-help`, `summarize-document`.
Planning: `find-a-time`, `meeting-prep`, `trip-planner`, `trip-paperwork`, `family-logistics`.
Notes: `people-notes`, `promises-tracker`, `health-notes`, `bills-list`.
Files: `find-file`, `folder-tidy` (plan first, moves only after a yes, with an undo list), `pdf-form-filler`.
Research: `research-a-question`. Front door: `myos`. Quality: `verification-before-completion`.

## Agents
`setup-guide` explains a step when you are stuck. `doctor` runs a read-only health check. `researcher` answers a question with sources. `critic` names the three biggest problems in a draft. `chief-of-staff` proposes your top three for the day.

## Guard
Two hooks. `guard.pl` runs before every command, file write and connector call. `prompt-guard.pl` stops a message that holds a secret key. Both fail closed: any error blocks. Blocks log a reason only, never the text. Secret files are caught by name too (`passwords.csv`, `.pem`, `.env`, key files). A block never stalls a sitting: the helper names it in one line, goes on, and the block goes in the check-in note. See GUARD.md.

## Gate
`gate.pl` is the only way a step becomes done. It runs each step's checks from `gate-steps.json`. Questions only you can answer appear in a Mac pop-up you click. The assistant cannot mark a step done. A step can be parked if marked so, but a done step cannot. Each step has a class: auto, one click or you. See STEP-CLASSES.md.

## Tools
`doctor.sh` is a ten-point read-only check. `heal.sh` fixes a few known breaks, with a backup first. `mode-check.sh` says if no-asking mode is on and why not (MODE-CHECK.md). `pause.sh` pauses the kit guard so another installer can run, from your own Terminal (OTHER-INSTALLERS.md). `safety-check.sh` and `restore-test.sh` prove the guard and the undo path work. `discover.sh` lists apps by name and count only. `preflight.sh` and `mac-check.sh` check the Mac. `key-intake.sh` takes secrets in a hidden pop-up. `fun/cheer.sh` prints a short cheer in your voice. `learn/make-note.sh` and `make-report.sh` build guarded notes and reports. `learn/send-note.sh` prepares an unsent email from a note, and you press Send (CHECK-IN-NOTES.md). Nothing in the kit sends.

## Installer
`install.sh`, `install-pinned.sh`, `uninstall.sh`. Packaging: `build-release.sh`. To update, see UPDATE.md.
