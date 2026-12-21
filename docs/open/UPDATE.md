# Update route (0.3.2)

For a person who already installed the kit and got stuck, or who wants the newest version. Their files and finished steps stay where they are.

## Terminal first

1. Open Terminal: press Cmd+Space, type Terminal, press Enter.
2. Paste the one update line from the update page and press Enter.
3. Wait. The last lines should say INSTALLED. If the last line says NOT DONE, send the message on screen to the person who gave you the kit.

The update replaces only the kit's own files in `~/MyOS/90-system`. It keeps a backup of the old ones. It never changes your notes, inbox, projects, journal or archive.

### If you are on 0.3.1 and the installer stops

The 0.3.1 install had a lock line that sometimes got stuck. Remove it once with one line, with a backup:

Go to [the unlock page](https://edgomberg.github.io/kit-proof/unlock) and follow the instructions. This removes only the old lock line from your Claude Code settings and backs up the old file.

Then try the update line again from Terminal.

### How the installer self-test works now

Before it installs anything, the installer runs a check on the guard. The check runs in an empty temporary folder, not your Mac. This means files on your Mac cannot change the result. If the check fails, the installer prints the failing lines (copy these lines if you send them to the helper) and also your Mac version and Perl version. This same check also runs when you say `safety check` and `ready check`.

## Then in the Claude app

1. Quit the Claude app and open it again.
2. Click the Code tab, pick the MyOS folder, start a new chat.
3. Open the mode menu under the message box and pick Bypass permissions. This is "no asking" mode.
4. Paste the rescue prompt. Claude carries on by itself and says what it is doing in plain words.

## After the update

- Say `ready check` to run the mode check and the ready check.
- Say `where am I` to see your steps.
- Say `undo` to put something back.

## Check the version

The kit version is in `~/MyOS/90-system/kit/VERSION`. This release says 0.3.2.
