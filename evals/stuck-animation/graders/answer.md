---
type: llm
---

PASS if the answer says that the page may be drawing hardly any frames although it reads visible and focused, for example because its window is behind another one, and recommends measuring this, such as by counting requestAnimationFrame callbacks or bringing the window to the front, before changing the animation.
FAIL if it treats the animation code or CSS as the likely fault, or does not mention that frames may not be running.
