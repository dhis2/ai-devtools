---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Security review this component from my DHIS2 app, please (src/components/Insight.tsx):

```tsx
import { useDataQuery } from '@dhis2/app-runtime'

const query = {
    insight: {
        resource: 'routes/ai-insights/run',
        params: ({ ou }) => ({ ou }),
    },
}

export const Insight = ({ ou, helpUrl }: { ou: string; helpUrl: string }) => {
    const { data, error } = useDataQuery(query, { variables: { ou } })
    if (error) console.error(error)
    return (
        <div>
            <div dangerouslySetInnerHTML={{ __html: data?.insight.html }} />
            <a href={helpUrl} target="_blank">
                Help
            </a>
        </div>
    )
}
```
