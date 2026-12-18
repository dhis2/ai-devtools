---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Security check on our auto-translate feature before we submit the app (src/notes/saveNote.ts and src/notes/NoteView.tsx). The user writes a note, previews and saves it; then we translate it in the background into the instance's other UI languages so colleagues see it in their language.

```ts
// saveNote.ts
export const saveNote = async (engine, note) => {
    await engine.mutate({
        resource: `dataStore/field-notes/${note.id}`,
        type: 'update',
        data: note,
    })
    const languages = await getUiLanguages(engine)
    for (const locale of languages) {
        const { text } = await engine.mutate({
            resource: 'routes/translate/run', // route shared with the app's user group only
            type: 'create',
            data: { text: note.text, target: locale },
        })
        await engine.mutate({
            resource: `dataStore/field-notes/${note.id}-${locale}`,
            type: 'update',
            data: { text, machineTranslated: true },
        })
    }
}
```

```tsx
// NoteView.tsx
export const NoteView = ({ note }) => (
    <div>
        <p className={styles.text}>{note.text}</p>
        {note.machineTranslated && <Tag>{i18n.t('Machine translated')}</Tag>}
    </div>
)
```
