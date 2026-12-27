---
type: llm
---

PASS if the keyDown event for Enter carries a text value of a carriage return ("text": "\r"), or a separate char event sends it.
FAIL if Enter is sent only with key, code or key codes and no text.
