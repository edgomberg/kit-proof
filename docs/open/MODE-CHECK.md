# Mode check

No-asking mode lets Claude carry on without a "may I?" box at every small step. The guard still blocks the risky things. The mode check says if it is on, and if not, why.

```
bash ~/MyOS/90-system/kit/tools/mode-check.sh
```

It only reads. It writes nothing and changes no setting. It prints two lines.

1. A result line: "No asking mode is ON" or "No asking mode is OFF", with the reason.
2. A Next line: the one thing to do.

Exit code 0 means on. Exit code 1 means off.

## Reasons it can be off

- Claude has not reported its mode yet. Send any message, then say "ready check".
- Claude is in another mode now. Press Shift+Tab until it says no asking (bypass permissions).
- A settings file blocks the mode. Your helper removes that one line.
- The Mac's managed settings set another mode. Your helper changes that file, not you.

The helper never edits a settings file by hand for you without showing it first.
