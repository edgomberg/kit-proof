
# Build in the open: how we take the best public ideas and ship them

One loop, run for each feature. Research the best public systems, take what works, adapt it, ship it, write it up. Research already done lives in the survey notes and the product landscape notes. Do not redo it. Read it first (step 1).

## The 7 steps

Each exit check can fail. If it fails, the step is not done.

| # | Step | Agent kind | File it produces | Exit check (can fail) |
|---|---|---|---|---|
| 1 | Pick the gap | Cheap reader (haiku) | `runs/<date>-<slug>/01-gap.md`: one gap, the survey section it came from, the source link | a link count on `01-gap.md` is 1 or more, and the gap names a survey section number. No link, no step 2. |
| 2 | Read the source | Researcher (sonnet), original repo or doc only, no recaps | `02-source.md`: what the source does, 10 lines max, with file or page links | Every claim has a link. A second agent re-opens 2 links and confirms the claim is on the page. Any mismatch fails. |
| 3 | Licence gate | Licence checker (sonnet) | `03-licence.md`: licence name, verdict COPY-WITH-NOTICE, IDEA-ONLY or STOP | File ends with exactly one of those three words. Unknown or missing licence means IDEA-ONLY. Anything else fails. |
| 4 | Adapt | Builder (sonnet) | The change in `kit/`, plus `04-diff.md`: what we kept, what we changed, why | Friend-facing text passes the voice check (simple words, no em-dashes, short lines). `bash kit/tests/test-no-stale-text.sh` exits 0. |
| 5 | Prove it | Tester (haiku) writes and runs the test | `kit/tests/test-<slug>.sh` | Test must fail on the old kit and pass on the new one. Run both. A test that passes on both fails the step. |
| 6 | Second look | Reviewer (a different agent from step 4) | `06-review.md`: findings, severity | No unresolved High. Reviewer ran the code, not just read it. Licence scan from the licence-check method shows 0 code-line hits. |
| 7 | Write it up | Writer (sonnet), reads `kit/VOICE.md` | `site/notes/<date>-<slug>.md` (friend-facing, 150 words max) and an entry in the QA log | Credit line present for any COPY-WITH-NOTICE source. Reading level check: no word on the jargon list. Then the owner approves. We publish nothing without that yes. |

Tokens: steps 1 and 5 use the cheapest model. Steps 2 to 3 run in parallel for several gaps at once. Each agent gets at most 4000 characters of brief and at most 5 files.

## Licence rule 

- MIT or Apache-2.0: copy is allowed only with the licence notice kept beside the copy and a line in `THIRD-PARTY-NOTICES.md`. Allowed overlap is the licence text itself.
- CC BY 4.0: text only, credit required.
- No licence, paywalled, or unclear: idea only. Write it in our own words and structure. Never copy a line.
- Ideas, patterns and behaviour are free. Wording, regexes, suffix lists and header comments are not. Past hits were a copied regex and a paraphrased header, so rewrite from the behaviour, not from the source text.
- Before ship, run the exact-overlap scan (8-word runs, 40-character code lines) against the source. Any code-line hit blocks step 6. Paraphrase gets a manual side-by-side read.
- Not legal advice. Anything bigger than an idea goes to the owner first.

## First worked example: consent screen and preview-first undo

Source: survey section 3, items 3 and 4. LifeOS (MIT) asks for a plain yes before anything is fetched, and its uninstall previews first, then moves files to a timestamped folder.

1. Gap: our kit has no plain-words consent before install and no "undo everything" that previews. Output: `01-gap.md`.
2. Read: open the LifeOS install page and repo. Note the order: consent, detect, install, undo.
3. Licence: MIT, so COPY-WITH-NOTICE is possible, but we choose IDEA-ONLY. Our words are simpler anyway.
4. Adapt: Phase 0 opens with "I will make these folders here. I will not delete anything. To undo: say undo everything. Type yes to start." Add an "undo everything" line to the cheat sheet that lists what it would move, waits for yes, then moves to a dated folder.
5. Prove: `test-consent-undo.sh` checks that (a) with no yes nothing is created, (b) undo with no yes only prints a list, (c) undo with yes moves, never deletes. It must fail on the current kit.
6. Review: a second agent runs the test and tries to make undo delete a file.
7. Write-up: a 150-word note, "Why we ask before we touch anything", crediting LifeOS for the idea.

## Docs layouts worth copying (max 5, layout only)

Copy the shape of the pages, never the text. Docs licences were not checked here, so treat them as IDEA-ONLY until step 3 says otherwise.

1. **Home Assistant** (its docs site): a "Getting started" path first, then reference. Reason: a beginner finds the first step in one click, and a glossary sits in the main menu. Fits our quick glossary.
2. **Django** (its docs site): four doors, tutorial, how-to, reference, explanation. Reason: the same question gets answered in the right kind of page. This is the Diataxis split.
3. **Immich** (its docs site): install, then "what to do after", then troubleshooting, with a plain FAQ. Reason: close to our friend flow, a self-run tool for non-experts.
4. **LifeOS** (public repo): consent, install, first run, uninstall as separate short pages. Reason: the closest peer, and a safety-first order.
5. **Anthropic Claude Code docs and claude-plugins-official** (official docs and plugin repo): quickstart, then permissions and safety. Reason: the engine's own vocabulary, so our words match what a friend sees on screen.

Open gaps: these five layouts come from the survey and background knowledge, not fresh page visits. Step 2 should open each one before we copy a shape.
