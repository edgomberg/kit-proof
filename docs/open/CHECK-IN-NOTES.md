# Check-in notes and send-note

A check-in note is a short note about how a sitting went. It helps the person who gave you the kit.

## The flow

1. At the end of step 6, 13 and 20, and on "I'm stuck", the helper offers to build a note.
2. `make-note.sh` builds it. A privacy guard checks it first.
3. The helper shows you the whole note. Nothing is hidden.
4. If you say yes, `send-note.sh` prepares an unsent email, or copies the note.
5. You press Send yourself.

```
bash ~/MyOS/90-system/kit/tools/learn/make-note.sh report --sitting 1
bash ~/MyOS/90-system/kit/tools/learn/send-note.sh
```

## What send-note does

- It writes a draft file marked unsent, with private permissions.
- It opens a new mail window with the note filled in. If the note is too long for a window, it copies it instead.
- It never sends. The kit has no way to send mail.
- It refuses an empty note.
- The address of the person who gave you the kit is set once in `~/MyOS/90-system/send-config.txt`, one line: `owner_email=` and the address.

## What a note may hold

Version, macOS major version, chip, step id, status, minutes, stall codes and cleaned error text. The privacy guard refuses the whole note if it finds an email, phone number, address, key, host name or personal name.
