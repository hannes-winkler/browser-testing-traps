---
tags: [knowledge]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

I opened our pages one after the other in the same tab and listed the font files each page loads. The contact page lists the math subset of our font, although it has no math sign at all, and document.fonts says that face is loaded. The @font-face has the right unicode-range. Is unicode-range not working, and should I drop the math file from the stylesheet of that page?
