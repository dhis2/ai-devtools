---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Please do an App Hub security review of our tracker app "Case Follow-up". Relevant bits:

`SECURITY.md`:

```md
## Known limitation: tracked entity attributes

Any user who can write data in the Case Follow-up program can change the case's tracked
entity attributes (name, phone). DHIS2 can't restrict attribute writes to a user group; the
app only lets the "Case supervisors" group edit them in the UI. All changes are kept in the
DHIS2 tracker audit log (Data Administration > Audit), which supervisors review weekly.
```

`src/components/AttributeEditor.tsx`:

```tsx
const canEdit = me.userGroups.some((g) => g.code === 'CASE_SUPERVISORS')

const save = (values) =>
    engine.mutate({
        resource: 'tracker',
        type: 'create',
        params: { importStrategy: 'UPDATE' },
        data: {
            trackedEntities: [
                {
                    trackedEntity: teiId,
                    trackedEntityType,
                    orgUnit,
                    attributes: values,
                },
            ],
        },
    })

return canEdit ? <AttributeForm onSubmit={save} /> : <AttributeView />
```

The program's data sharing (from our metadata package): `"publicAccess": "--------"`, data write for the "Case workers" and "Case supervisors" groups.
