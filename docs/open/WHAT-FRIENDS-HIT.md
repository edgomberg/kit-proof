# What the owner-side support desk does

When a friend sends a note about something that went wrong, or something that is confusing, the owner reads it and decides what to do.

## The job

1. Read the note the friend sent. It is forwarded to you, or you check the email it came to.
2. Draft a reply. Plain words, one idea per line. Never send it yet.
3. Show the draft to the owner. The owner reads it and says yes, or asks you to change it.
4. Send only when the owner says yes.
5. Log the stall: what the friend hit, how long it took to fix, was it a kit issue or a one-time thing.
6. If the same friend hits the same thing twice, or a different friend hits the same thing, it becomes a kit fix with a failing test.
7. Every Friday: short summary. How many notes came in, how many are still open, which ones came from the same person more than once, which are waiting for a kit fix.

## What is a stall

A stall is a moment where a friend stopped and needed help. It could be:

- Installer exited with an error.
- An installer warning confused them.
- A step will not mark done even though it looks done.
- The helper asked a question they did not know how to answer.
- A file they think should exist does not exist.
- The guard blocked something and they want to know why.

A stall is not: a friend asking "is this normal?" when it is working fine. It is not: the friend waiting for something, like Claude to respond. It is: the friend stopped and needed outside help.

## Notes become fixes

If two people hit the same stall, or the same person hits it twice, it is a kit issue. Create a failing test, fix the kit, and ship it in the next version.

If it is a one-time thing (a person misunderstood, or their Mac has an unusual setup), it goes in the support log but not into the kit.

## Weekly summary

Each Friday, one plain list:

- How many support notes came in this week.
- How many are still waiting for a reply.
- Which people sent more than one note (early sign of a repeated stall).
- Which stalls are waiting for a kit fix.
- Anything else the owner should know.
