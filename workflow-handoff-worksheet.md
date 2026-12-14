# The workflow handoff worksheet

How much of one workflow can AI take over? Sort every step into Decide, Build, Check or Run, test the Build and Run steps beside your team, and count what's left with a person. The reasoning, the cases and the sources are in [How Much of a Workflow Can AI Actually Take Over?](https://seriousai.partners/how-much-of-a-workflow-can-ai-take-over/)

## The four columns

- **Decide** (a person): weigh the data and the instincts, then make the call.
- **Build** (AI, for anything digital): make the thing once the decision is spelled out.
- **Check** (a person): confirm that what got built works, and send it back when it doesn't.
- **Run** (software): decide how long it operates, then automate it.

## The worksheet

Give each step of one workflow its own row.

| Step | Column (Decide, Build, Check, Run) | Minutes per run today | Can AI draft or run it? | Who checks it, and how | Pass mark, written before the test | Shadow-mode result (matches / cases) | Handed over? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Your first step | | | Yes / with a check / no | | | | Yes / not yet |
| Your next step | | | | | | | |
| The check itself | Check | | First pass only | | | | Stays with a person |
| Total minutes per run | | | | | | | |

## Rules

- Decide rows stay with a person, whatever the tool can do.
- Check rows stay with a person, though code or a second model can take a first pass that a person then reviews.
- A Build or Run row is handed over only when its shadow-mode result clears the pass mark written before the test.

## The number to report

Share taken over = minutes in rows marked handed over ÷ total minutes per run.

The saving you report is that share of the minutes, less the minutes the check now takes. Keep timing the check after the handoff, since a draft that saves an hour and takes a day to check hasn't saved anything.

## Before you hand a step over

1. List every step and tag its column.
2. Time each step as it runs today, so the before number exists.
3. Write the pass mark down, then run AI on the Build and Run steps in shadow mode (beside your team, on work they've already finished).
4. Hand a step over only when it clears that mark.
5. Keep timing the check after the handoff.

A working aid, not legal, security or compliance advice.
