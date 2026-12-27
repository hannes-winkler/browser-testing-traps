---
tags: [knowledge]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Our header is a grid and has `.logo { margin-left: 0 }`. I think the rule is dead: I removed it in the page and getComputedStyle(logo).marginLeft reads "0px" before and after. I also searched the theme stylesheet for another margin-left on the logo and found none. So I can delete it, right?
