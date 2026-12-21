# Step classes: auto, one click, you

Every step has one class. It says who does the work. `gate.pl list` shows it next to each step.

| Class | Who does it | What it looks like | Steps |
|---|---|---|---|
| auto | The helper, alone | It runs the checks and moves on. No pop-up. | 8, 13, 16 |
| one click | The helper, plus one Mac window | A window asks you to confirm. You click it. | 0, 1, 2, 5, 10, 14, 15, 17, 18, 20 |
| you | You | You type an answer, sign in, or flip a switch. | 3, 4, 6, 7, 9, 11, 12, 19 |

## How the helper uses them

- In no-asking mode, the helper runs an auto step and goes straight on. It stops at the first step that is not auto.
- Several one-click steps in one sitting are listed together first. Then you click each window in turn.
- The helper never answers a window for you. It never tells you which button to press.
- The status line counts only what is left for you: "you still need to do: N things". Auto steps are not counted.

## Why

A person who sees "18 things to do" gives up. A person who sees "3 things for you, the rest I do" goes on. The classes keep the list honest.

## Check it

```
perl ~/MyOS/90-system/kit/tools/gate.pl list
perl ~/MyOS/90-system/kit/tools/gate.pl status
```
