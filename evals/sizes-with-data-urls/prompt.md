---
tags: [knowledge]
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

I'm checking our `sizes` attribute in the browser. My test image has a srcset of three data: URLs (400w, 800w, 1600w) and sizes="(min-width: 1000px) 320px, 90vw". In a 1400px wide window at device pixel ratio 1, currentSrc is always the 1600w one, however I change the string. What is wrong with our sizes value?
