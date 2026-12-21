# The guard

Two small programs. They run before every command, file write and connector call, and before each message you send.

- `guard.pl` checks actions.
- `prompt-guard.pl` stops a message that holds a secret key.

## What it blocks

- Sending: mail, posts, pushes, anything that leaves the Mac as a message.
- Paying: payment, billing, upgrade and transfer pages and tools.
- Deleting: `rm`, trash, `find -delete`, disk tools. Deleting means moving to `~/MyOS/archive`.
- Reading secrets, by content and by name. A file called `passwords.csv`, a `.pem` or key file, a `.env` file, browser login stores and shell history are all blocked by name or pattern, even if the content is never read.
- Installing software that is not on the kit's checked list.
- Running as the Mac's administrator.
- Writing outside your MyOS folder.
- Changing the gate, the progress files or the guard itself.
- Sweeping your home folder for secrets, including paths outside the usual home location.

## Fail closed

If the guard hits an error, it blocks. A block never depends on an "ask" box, because that box may not show in no-asking mode.

## The log

Each block adds one line to `~/MyOS/90-system/safety-log.txt`: the time and the reason. Never the command and never your text.

## Never stall

A block must not stop a sitting. When a block happens:

1. The helper says what was blocked in one line.
2. It does not try another way round.
3. It goes on with the next thing it can do.
4. The block goes into the check-in note, so the person who gave you the kit can see it.

Rules that never bend: the guard is not loosened to make a step pass, and a message is never sent for you.

## The installer self-test

Before the installer runs, it checks that the guard works. The check runs in a clean temporary home folder, so files on your Mac cannot change the result. If the check fails, it prints the lines that did not pass (copy these lines too) plus your Mac version and Perl version. The same check also runs in the safety check (`safety-check.sh`) and the ready check. Why: a file on the person's Mac could change the result, so we run it in an empty folder each time.

## Check it

```
bash ~/MyOS/90-system/kit/tools/safety-check.sh
bash ~/MyOS/90-system/kit/tools/safety-demo.sh
```

`safety-check.sh` shows OK, FIX and RESULT lines. While the guard is paused (see OTHER-INSTALLERS.md) it says PAUSED, not broken.
