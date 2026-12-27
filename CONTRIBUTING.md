# Contributing

## A new trap

It belongs here if someone testing a different website would meet it too, and if it once gave a result that looked right and was wrong. An error message that says what is wrong is no trap.

Please include:

- **What you saw**, and what you took it for.
- **What it really was**, and how you know. Change only the one thing you blame and see the effect come and go. If you could not do that, say so: an observation without a known cause is welcome too.
- **The way out**, tried as you describe it.
- **The browser, its version and the date.**

An issue with these four points is enough. For a pull request:

1. Add one line under *Traps* in the matching file below `references/`: what one sees, an arrow, then what to do.
2. Add the mechanism under *Details* in the same file, with the browser and the date in brackets after the finding, such as `(Chrome 159, 2026-12-27)`.
3. Leave out names of websites, companies and people.

A trap goes into `SKILL.md` only if it can hit almost any task. That file is loaded whole each time, so it stays under 5,000 tokens. Each trap stands in one list only.

## A correction

Say which entry no longer holds and in which browser version. If an entry holds only for some browsers, name them instead of deleting it.

## Checks

```
claude plugin validate .
claude plugin eval . --tag question task
claude plugin eval . --tag opens stays-closed --ablation none --model haiku
```

The first is free and also runs on GitHub. It warns that no version is set, which is intended: without one, an update always brings the latest commit. The other two count against your Claude usage. The second gives Claude the questions and tasks in `evals/`, with and without the skill. The third shows whether the skill opens for requests that fit and stays closed for others. Run it after every change to the description. New results go into [`evals/README.md`](evals/README.md) and the table in the readme.
