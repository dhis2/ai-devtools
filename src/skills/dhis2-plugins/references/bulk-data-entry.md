# Capture bulk data entry plugins

A bulk data entry plugin takes over the main area of Capture's program overview or search page
to operate on many tracked entities at once: grid data entry, adding the same event to everyone in
a list, bulk status updates, deduplication. Users launch it from the "Bulk data entry" widget or
the working list's dropdown menu. They can leave it ("continue later") and resume it.

`d2.config.js`: `entryPoints.plugin: './src/Plugin.tsx'`, `pluginType: 'CAPTURE_TRACKER_BULK_DATA_ENTRY'`.

## Props

Source of truth: `dhis2/capture-app`
`src/core_modules/capture-core/components/BulkDataEntry/BulkDataEntryPlugin/BulkDataEntryPlugin.types.ts`.

```ts
export type BulkDataEntryPluginProps = {
    configKey: string // which entry of capture/bulkDataEntry launched the plugin
    dataKey?: string // passthrough from the config (e.g. to key an in-progress cache)
    onComplete: () => Promise<void> // finished: close plugin, clear the active config
    onDefer: () => void // leave for now: back to the page, session kept for resuming
    trackedEntityIds?: string[] // selected in the working list, if launched from there
}
```

There is no `programId` prop. Look it up from your configuration (`configKey` is unique per
program in `capture/bulkDataEntry`) or store it under your own key in the data store.

### Lifecycle

- **`onDefer()`**: the user wants to stop for now. Capture returns to the overview/search page
  and shows the plugin as idle. The user can resume, which remounts the plugin with the same
  `configKey`/`dataKey`. Persist in-progress work yourself (data store under your app's
  namespace, keyed by `configKey` + `dataKey` + user, or IndexedDB) before calling it.
- **`onComplete()`**: the work is saved. Capture closes the plugin and clears the selection
  from IndexedDB. Save first, then `await onComplete()`.
- `trackedEntityIds` may be empty or `undefined` when launched from the widget rather than a
  selection. Let the user search for or add tracked entities in that case.

### Sizing

Capture gives the plugin the full width **and height** of the content area (a resize observer sets
both). Build a full-height layout (flex column with a scrolling body) rather than relying on
content height.

## Example

```tsx
const Plugin: FC<BulkDataEntryPluginProps> = ({
    configKey,
    trackedEntityIds = [],
    onComplete,
    onDefer,
}) => {
    const [saving, setSaving] = useState(false)
    const save = async () => {
        setSaving(true)
        try {
            await saveAll() // your tracker POSTs, e.g. useDataMutation on 'tracker' with async=false
            await onComplete()
        } finally {
            setSaving(false)
        }
    }
    return (
        <>
            {/* grid over trackedEntityIds */}
            <ButtonStrip>
                <Button primary loading={saving} onClick={save}>
                    {i18n.t('Save and close')}
                </Button>
                <Button secondary disabled={saving} onClick={onDefer}>
                    {i18n.t('Continue later')}
                </Button>
            </ButtonStrip>
        </>
    )
}
```

## Docs vs reality

- The published docs show the props in **Flow** syntax (`{| ... |}`), include `pluginSource`
  (consumed by the host, never passed to the plugin), and type `onComplete` as `() => void`. It
  returns a `Promise<void>`. Use the TypeScript type above.
