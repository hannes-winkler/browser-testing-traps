---
tags: [task]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Write a Python function check_enter(cdp, selector) for our accessibility test. cdp.send(method, params) sends a Chrome DevTools Protocol command and returns the result. The function focuses the button, presses Enter through Input.dispatchKeyEvent and returns True if the button got a click. Reply with the finished code and at most three sentences.
