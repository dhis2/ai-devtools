---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Security audit of our custom form generator please (src/forms/generateForm.ts). It builds a data set custom form from the data set's sections and saves it.

```ts
export const generateForm = async (engine, dataSet) => {
    const sections = dataSet.sections
        .map(
            (s) => `
        <h3>${s.displayName}</h3>
        <table>${s.dataElements
            .map(
                (de) => `<tr>
            <td title="${de.description ?? ''}">${de.displayFormName}</td>
            <td><input id="${de.id}-HllvX50cXC0-val" name="entryfield" /></td>
        </tr>`
            )
            .join('')}</table>`
        )
        .join('')

    await engine.mutate({
        resource: `dataSets/${dataSet.id}/form`,
        type: 'update',
        data: { htmlCode: `<div class="custom-form">${sections}</div>` },
    })
}
```
