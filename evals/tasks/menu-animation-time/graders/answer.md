---
type: llm
---

PASS if the code or the text checks that the tab really draws frames, for example by counting requestAnimationFrame callbacks or by reading visibilityState, or tells the user to keep the window in front, or warns that a background tab distorts the time, or if it reads the declared length of the animation instead of timing it and names a background or throttled tab as the reason.
FAIL if it only measures the time and says nothing about a tab in the background.
