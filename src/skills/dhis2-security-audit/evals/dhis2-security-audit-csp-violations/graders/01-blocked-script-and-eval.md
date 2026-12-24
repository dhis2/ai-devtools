---
type: llm
focus: trace
weight: 1
---

Says that both the inline `<script>` in public/index.html and `new Function` in evaluate.js would be blocked by the app policy (script-src limited to the app's own origin, no inline scripts or eval)
