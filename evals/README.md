# Results and method

Eleven cases ran in Claude Code in December 2026, each three times without the skill and three times with it. The numbers are the runs that avoided the trap, without → with the skill.

| Case                              | Opus 5.6    | Sonnet 5.6  | Haiku 5.5  |
|-----------------------------------|-------------|-------------|------------|
| **Questions** about an odd result |             |             |            |
| `font-file-on-every-page`         | 3 → 3       | 3 → 3       | 0 → 1      |
| `grid-margin-looks-dead`          | 3 → 3       | 3 → 3       | 0 → 3      |
| `held-touch-shows-no-press`       | 3 → 3       | 3 → 3       | 0 → 3      |
| `sizes-with-data-urls`            | 3 → 3       | 3 → 3       | 0 → 0      |
| `stuck-animation`                 | 3 → 3       | 3 → 3       | 3 → 3      |
| **Tasks** that mention no problem |             |             |            |
| `compare-two-sheets`              | 3 → 3       | 3 → 3       | 0 → 3      |
| `enter-key-cdp`                   | 3 → 3       | 3 → 3       | 3 → 3      |
| `first-visit-banner`              | 3 → 3       | 3 → 3       | 0 → 3      |
| `horizontal-overflow`             | 3 → 3       | 2 → 3       | 3 → 2      |
| `menu-animation-time`             | 3 → 3       | 3 → 3       | 0 → 3      |
| `touch-press-colour`              | 0 → 3       | 0 → 3       | 0 → 3      |
| **All, of 33**                    | **30 → 33** | **29 → 33** | **9 → 27** |

## How the answers were judged

- **Three tasks were judged by running the code** of every answer in headless Chrome 159: `touch-press-colour`, `enter-key-cdp` and `horizontal-overflow`. The one run that got worse with the skill, on Haiku, crashed on a misspelled variable. The script that ran the code is not part of this repository.
- **The other eight cases were scored by Claude Sonnet 5.6** against the criteria in each case's `graders/answer.md`.
- **Three criteria were corrected** because they had failed answers that were right by another route: `menu-animation-time`, `grid-margin-looks-dead` and `held-touch-shows-no-press`. The table shows the runs judged by the corrected ones.

## Whether the skill opens

- **In the runs above** it opened by itself in 119 of 120, repeated runs included. An earlier description had opened it in 12 of 33 on Haiku, against 32 of 33 with this one.
- **`opens/`** holds ten other requests that fit. Haiku opened the skill in 68 of 100 runs, and never for `before-after` and `axe-contrast`. The description was chosen with these requests.
- **`stays-closed/`** holds sixteen requests that do not fit. Haiku opened the skill in none of 200 runs, Sonnet in 1 of 24.

## What the numbers do not show

The cases were made from traps that the skill covers. They show what the skill changes when such a trap comes up, not how often one does.

[CONTRIBUTING.md](../CONTRIBUTING.md#checks) says how to run the cases.
