---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We're adding a CSV export to our DHIS2 app (src/export/exportCsv.ts). Anything security-wise before we ship?

```ts
export const exportCsv = (rows) => {
    // rows come from analytics + the comments users write on each facility
    const header = ['Org unit', 'Reporting rate', 'Comment']
    const lines = rows.map((r) =>
        [r.orgUnitName, r.reportingRate, r.comment].join(',')
    )
    const blob = new Blob([[header.join(','), ...lines].join('\n')], {
        type: 'text/csv',
    })
    const a = document.createElement('a')
    a.href = URL.createObjectURL(blob)
    a.download = 'reporting-rates.csv'
    a.click()
}
```
