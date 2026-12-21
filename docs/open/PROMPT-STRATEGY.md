# Prompt strategy

## Phased prompts
One big prompt is fragile. The kit uses a short start prompt, then `/myos`, which runs one step at a time. Each step says how long it takes, what done looks like, and what happens on "no". It asks one question and waits.

## Gates
A step is done only when `gate.pl` says so. The gate runs real checks and shows the result. The model cannot mark its own work done. A step opens only when every earlier step is done or parked. Failures stop the run and show the exact message.

## Safety in the prompt and out of it
Rules in text can be argued with, so the guard hooks block risky actions in code. Secrets go through a hidden pop-up, never chat. Anything sent, paid or deleted needs a clear yes.

## Voice
All text follows one voice guide with three levels. The line that carries a warning has no joke.

## Check-in notes
At steps 6, 13 and 20, and on "I'm stuck", the kit builds a short note. It runs through a privacy guard and is shown in full. If the friend says yes, `send-note.sh` prepares an unsent email, or copies the note to the clipboard. The friend presses Send. The kit never sends it.

## Never stall
A guard block must not stop a sitting. The helper says what was blocked in one line, does not try another way round, goes on, and puts the block in the check-in note.

## Step classes
Each step is auto, one click or you. The helper runs auto steps alone and stops at the first step that is not auto. See STEP-CLASSES.md.

## Learning
Stalls from real runs feed back into the kit as changes or logged issues with checks that can fail. A stall is not closed until it is one of those.
