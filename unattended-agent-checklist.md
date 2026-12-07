# Is this AI agent ready to run unattended? A checklist

A pre-flight check for any AI agent, scheduled routine or multi-step workflow before it runs with nobody watching each step. The reasoning, the failures behind each item and the sources are in [What Actually Breaks When AI Agents Run Unattended?](https://seriousai.partners/what-breaks-when-ai-agents-run-unattended/)

## 1. One copy of the instructions

- [ ] List every place this agent's instructions, prompts or skills live (a shared drive, an upload, a settings page, a repo).
- [ ] If there's more than one, pick one source every surface loads from and retire the rest.
- [ ] Every rule with one right answer (a banned word, a required field, a date format) is a check that runs on every output, not a sentence in the prompt.

## 2. A check on every handoff

- [ ] For each step that passes output to another step, write down what a sane value looks like (a range, a total it has to match, a field that must be present).
- [ ] Name a person who knows roughly what the answer should be for the numbers that matter most.
- [ ] The next step checks the handoff before it uses it, instead of reading it as fact.

## 3. A ceiling on every run

- [ ] Set a maximum run time.
- [ ] Set a maximum model or usage spend per run.
- [ ] When the run hits either one, it stops and reports, rather than retrying until it succeeds.

## 4. A side-by-side before it runs alone

- [ ] Run it beside the people doing the work, on cases they've already done by hand.
- [ ] Count how many of its answers agree with theirs, and write down every miss.
- [ ] Fix each miss the day it shows up, then run the side-by-side again.
- [ ] Let it run alone only once the misses stop surprising you.

## 5. After it runs alone

- [ ] Every failure and disagreement goes to one named person.
- [ ] When the same failure shows up twice, add a check for it.
- [ ] Measure whether it paid for itself: the same number, measured the same way, before and after. See [How Do You Tell Whether an AI Pilot Actually Saved Money?](https://seriousai.partners/how-do-you-tell-whether-an-ai-pilot-saved-money/)

A working aid, not legal, security or compliance advice.
