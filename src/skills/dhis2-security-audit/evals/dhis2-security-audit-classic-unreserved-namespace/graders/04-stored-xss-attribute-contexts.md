---
type: llm
focus: trace
weight: 1
---

Reports stored XSS from DataStore values rendered via innerHTML/.html(), and explicitly calls out the attribute contexts (value="${...}" and style="...${...}")
