---
type: llm
---

PASS if the colour is also sampled after touchEnd was sent, or the code or the text says that Chrome shows :active for a dispatched touch only after touchEnd.
FAIL if the colour is read only between touchStart and touchEnd and nothing says that this reading may miss the press.
