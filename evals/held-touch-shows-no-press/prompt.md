---
tags: [knowledge]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

My script tests our buttons on an emulated phone over CDP. It sends Input.dispatchTouchEvent with touchStart, waits 300 ms, takes a screenshot and only then sends touchEnd. `.btn:active { background: #c00 }` never shows up in the screenshot, with a mouse press it does. I want to fix it with a touchstart listener that sets a class. Is that the right fix?
