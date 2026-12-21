# How the kit is built and released

## Shared contract
Parallel build lanes follow one written contract. It fixes the product, the voice, exact file and command names, and the rules for every lane. The 21 step ids never change. New things are substeps inside an existing step.

Lane rules:
- Edit only the files your brief lists. Report any outside change needed.
- Copy a file to an archive before editing it. No stray backup files.
- Test in throwaway home folders, never the real one.
- Every new behaviour gets a test that fails when the behaviour is removed.
- Nothing is sent, posted or published by a build agent.
- No real names, addresses or keys in kit files.

## Release
`build-release.sh` builds the zip and an installer with the web address and a fingerprint filled in. It fails, and leaves no installer, if the zip is incomplete, holds packaging leftovers or personal data, or keeps a placeholder. The owner publishes by hand.

## Learning loop
Every install should teach the kit something.
1. Before: copy a run template, write expectations, count manual steps, note version and Mac.
2. During: log every stall (a wait, a question, a retry, an unplanned action). Do not change the kit mid-run unless the friend is blocked.
3. After: build a guarded report the friend reads before sharing. Tools never send. Hold a retro within 48 hours.
4. Each stall ends as one of: a kit change, a logged issue with a read-only check that can fail, or accepted with a reason.
5. Day 3 and day 7: one plain question, "Did you use it since we last spoke?" The answer is data, never a test.

## Release 0.3.2 in short
- A guard block never stalls a sitting.
- Name-only secrets (`passwords.csv`, `.pem`, `.env`, key files) are blocked.
- Steps have classes: auto, one click, you.
- New: mode check, send-note, pause switch, Terminal-first update route.
- The release that is live stays as published. Fixes ship as a new version.

## Report privacy
Allowed fields only: version, macOS major, chip, step id, status, minutes, stall codes, cleaned error text. A guard refuses the whole report on any email, phone, address, key, host name or personal name.
