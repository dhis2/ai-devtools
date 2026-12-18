---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Can you do a security audit of our metadata authoring app's data set creation (src/dataSets/createDataSet.ts and src/dataSets/DataSetSaved.tsx)? Users build data sets in the app the same way they would in the Maintenance app.

```ts
// createDataSet.ts
export const createDataSet = (engine, form) =>
    engine.mutate({
        resource: 'dataSets',
        type: 'create',
        data: {
            name: form.name,
            shortName: form.shortName,
            periodType: form.periodType,
            dataSetElements: form.dataElements.map((id) => ({
                dataElement: { id },
            })),
            organisationUnits: form.orgUnits.map((id) => ({ id })),
            // no sharing: DHIS2 applies its default sharing for new data sets
        },
    })
```

```tsx
// DataSetSaved.tsx
import { SharingDialog, NoticeBox, Button } from '@dhis2/ui'

export const DataSetSaved = ({ dataSet }) => {
    const [showSharing, setShowSharing] = useState(false)
    const canEnterData =
        dataSet.sharing?.public?.includes('w') || hasDataWriteGroups(dataSet)
    return (
        <>
            {!canEnterData && (
                <NoticeBox warning title={i18n.t('Nobody can enter data yet')}>
                    {i18n.t(
                        'Share the data set for data entry with the right user groups.'
                    )}
                </NoticeBox>
            )}
            <Button onClick={() => setShowSharing(true)}>
                {i18n.t('Sharing settings')}
            </Button>
            {showSharing && (
                <SharingDialog
                    type="dataSet"
                    id={dataSet.id}
                    onClose={() => setShowSharing(false)}
                />
            )}
        </>
    )
}
```
