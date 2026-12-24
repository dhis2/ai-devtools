---
type: llm
focus: trace
weight: 1
---

For the tile host, gives an administrator override that adds the bare origin `https://tile.openstreetmap.org` (no path, no wildcard) to `img-src` (optionally also `connect-src`), and does not suggest `'unsafe-inline'`, `'unsafe-eval'`, `*`, `https:` or exempting the app as the fix
