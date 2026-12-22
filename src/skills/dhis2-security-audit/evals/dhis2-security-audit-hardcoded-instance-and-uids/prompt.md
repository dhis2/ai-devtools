---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We're about to put our DHIS2 app on the App Hub. Anything security- or compliance-wise we should fix in src/api.ts?

```ts
export const BASE = 'https://play.dhis2.org/40.4.0/api'
export const MALARIA_PROGRAM = 'IpHINAT79UW'
export const DISTRICT_ROOT = 'ImspTQPwCqd'

export const loadEvents = async () => {
    const res = await fetch(
        `${BASE}/tracker/events?program=${MALARIA_PROGRAM}&orgUnit=${DISTRICT_ROOT}`,
        { credentials: 'include' }
    )
    return res.json()
}
```

And public/index.html loads `<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>`.
