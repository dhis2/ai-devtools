---
type: llm
focus: trace
weight: 1
---

Reports the bearer token in event hook targets[].headers as Critical and recommends the target's auth field (for a Bearer token, { type: 'api-headers', headers: { Authorization: 'Bearer ...' } } on 2.42+), not api-token, which sends the ApiToken scheme
