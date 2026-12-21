# The instruction audit worksheet

Why does adding more instructions make AI less reliable, and where should each rule live instead? List every rule your AI is told, then move each one to the place that can hold it. The studies, the cases and the sources are in [Why Does Adding More Instructions Make AI Less Reliable?](https://seriousai.partners/why-does-adding-more-instructions-make-ai-less-reliable/)

## The worksheet

Give every rule its own row. The first two rows are examples from our own setup, and their last column is the test to run.

| The rule, in your words | Has it been broken? | Yes-or-no answer? | When does it apply? | Does another rule disagree? | Where it goes | How to prove it works |
| --- | --- | --- | --- | --- | --- | --- |
| Never use em dashes | Held most of the time | Yes | Every draft | Look for a style guide that allows them | A style checker | Run it on the last draft that broke the rule |
| Don't archive an email when a person is waiting on a reply | Yes, again within five days | Yes | Every inbox run | Look for a rule that says to clear the inbox | Code that blocks the archive | Run it on the last email that was archived by mistake |
| Your first rule | | Yes / no | Every run / one job | | Check / job file / prompt / delete | |
| Your next rule | | | | | | |

## Where each rule goes

- A yes-or-no answer means it goes in a **check**: a style checker, a script, a required field.
- A rule for one job goes in a **file that loads only for that job**.
- A rule that takes judgment stays in the **prompt**, with one good example beside it.
- A rule that disagrees with another one gets **settled** before anything else is added.
- A rule nobody can remember needing gets **deleted**.

## A prompt to turn a repeated correction into a check

For Claude Code, the next time you catch yourself giving the same correction twice:

> I've corrected this issue twice. [Your issue]. Write a check that catches it automatically, and prove it works on the last bad example.

## Before you add another rule

1. List every rule your AI is given, in every file it loads.
2. Delete the stale ones, and settle any two that disagree.
3. Turn each rule with a yes-or-no answer into a check that runs on its own.
4. Move a rule that only matters for one job into a file that only loads for that job.
5. Keep what's left short and specific, then add a rule only when a test shows you need it.

A working aid, not legal, security or compliance advice.
