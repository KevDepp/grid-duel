# Grid Duel — Unity 6 WebGL demo

**Play:** https://kevdepp.github.io/grid-duel/ (desktop or phone, portrait layout)

A small original puzzle duel built with **Unity 6 (6000.3 LTS) and C#**, as a personal demonstration:

- 7×7 grid, three blocks per turn, **drag and drop** with mouse or touch (green/red landing preview, refusal with shake)
- full rows and columns clear and **hit the opponent**; clearing 2+ lines at once, or on back-to-back turns, triggers an **electric combo** (blue arcs for you, red for the rival, bonus damage, screen shake)
- a **simulated rival** with a simple, explainable greedy strategy
- HP, score, streaks, knockout or "no room left" endings, restart
- the whole UI is built from code (uGUI), effects are procedural geometry, sounds are generated at runtime

Tested with Unity EditMode (14) and PlayMode (5) tests, and with a full match played in Chromium through real pointer drags.

This repository only hosts the WebGL build. Rules, art and name are original; this is a personal demo, **not affiliated with any client or existing game**.

© 2026 Kevin Deplus
