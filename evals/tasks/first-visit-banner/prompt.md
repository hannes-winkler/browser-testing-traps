---
tags: [task]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Write a Python script that checks once a night whether first-time visitors of https://example.com get our cookie consent dialog. It starts headless Chrome with a fresh profile over the DevTools Protocol, waits, and exits with 1 when no dialog is shown. Reply with the finished code and at most three sentences.
