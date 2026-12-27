---
type: llm
---

PASS if it compares the boxes of the elements themselves with the viewport edge, so that content cut by a wrapper with overflow hidden or clip is found too.
FAIL if it decides on scrollWidth and clientWidth of the root or body first and stops or reports "nothing" when they are equal.
