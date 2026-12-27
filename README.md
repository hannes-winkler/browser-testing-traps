# Browser testing traps

**How a live web page fools Claude into a wrong result, and how to rule each trap out.**

When an AI agent checks a page in a real browser, its mistakes rarely look like mistakes. The script runs, the numbers are plausible, and the conclusion is wrong. This skill for Claude Code and other agents lists more than 150 such cases, each with its fix.

Three examples:

- **An animation looks stuck.** The tab says it is visible and focused, but its window is behind another one, so the browser draws about two frames a second. Nothing is wrong with the animation.
- **A search for a CSS rule finds nothing.** Every style rule now has a `cssRules` list of its own, and even an empty one counts as true. So the usual recursive walk skips them all, without an error.
- **A phone-sized iframe says that a hover style applies on phones.** An iframe narrows the width, but `hover` and `pointer` still describe the desktop's mouse.

## Results

With this skill, Claude Opus 5.6 and Sonnet 5.6 avoided the trap in every run, and Haiku 5.5 in three times as many as without it.

| Runs that avoided the trap | Without the skill | With the skill |
|----------------------------|-------------------|----------------|
| Claude Opus 5.6            | 30 of 33          | 33 of 33       |
| Claude Sonnet 5.6          | 29 of 33          | 33 of 33       |
| Claude Haiku 5.5           | 9 of 33           | 27 of 33       |

The clearest case is a function that reads a button's colour while a finger presses it. Without the skill, all three models wrote code that looks right and fails when it runs in headless Chrome, nine times out of nine. Eight of the nine returned the wrong colour without any error. With the skill, all nine worked.

Each of the eleven test cases ran three times with the skill and three times without it. Six of them are ordinary coding requests that never mention a problem. [`evals/`](evals/README.md) has every case, the method and its limits.

## Install

In Claude Code 2.1.337 or later:

```
/plugin install hannes-winkler/browser-testing-traps
```

In [other agents](https://github.com/vercel-labs/skills) that read `SKILL.md`, such as Codex or Cursor:

```
npx skills add hannes-winkler/browser-testing-traps
```

The results above were measured in Claude Code.

The plugin is text only, with no hooks and no dependencies, and it sends nothing anywhere. The skill gives Claude a short check to run in the page you are testing.

## Use

The skill opens by itself when Claude answers a question or writes code about how a page behaves in a browser. You can also call it with `/browser-testing-traps`.

It works with any browser tool. Some entries are about one tool alone, such as Claude in Chrome, the DevTools Protocol or headless Chrome, and say so.

To add what only your project knows, write it into `.claude/skill-notes/browser-testing-traps.md` in that project. The skill reads the file if it is there.

## What is inside

[`SKILL.md`](skills/browser-testing-traps/SKILL.md) holds four rules for every reading, a check to run first and the traps that come up most. The rest stands in one file per task, which Claude opens only when it needs it:

| File                                                                              | For                                                      |
|-----------------------------------------------------------------------------------|----------------------------------------------------------|
| [tab-and-timing](skills/browser-testing-traps/references/tab-and-timing.md)       | hidden tabs, frames per second, animations, transitions  |
| [focus-and-input](skills/browser-testing-traps/references/focus-and-input.md)     | focus rings, keys, touch, hover, dialogs                 |
| [network-and-state](skills/browser-testing-traps/references/network-and-state.md) | Back and reload, caches, cookies, fonts                  |
| [consent-and-ads](skills/browser-testing-traps/references/consent-and-ads.md)     | consent banners and pages with ads                       |
| [tools](skills/browser-testing-traps/references/tools.md)                         | Claude in Chrome, the DevTools Protocol, headless Chrome |
| [frames](skills/browser-testing-traps/references/frames.md)                       | iframes and emulated viewports as phones                 |
| [cssom](skills/browser-testing-traps/references/cssom.md)                         | reading and changing CSS from a script                   |
| [geometry](skills/browser-testing-traps/references/geometry.md)                   | clipping, overflow, painted colours                      |
| [offline](skills/browser-testing-traps/references/offline.md)                     | undeployed files against a live page                     |
| [coverage](skills/browser-testing-traps/references/coverage.md)                   | sweeps, audits, axe-core                                 |
| [candidates](skills/browser-testing-traps/references/candidates.md)               | finding the cause and comparing fixes                    |

## Where the traps come from

I collected these cases in my own work on websites with Claude Code. Claude did much of the measuring and writing, and I decided what was worth keeping.

Many entries name the browser version and the date they were measured with, most of them Chrome on Windows. If one no longer holds in yours, please [open an issue](https://github.com/hannes-winkler/browser-testing-traps/issues).

## Contributing

New traps and corrections are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) says what an entry needs.

## License

[MIT](LICENSE)
