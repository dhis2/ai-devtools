# Wiring a plugin into its host

Installing a plugin app doesn't place it anywhere. Each host has its own configuration.

## Capture: Tracker Plugin Configurator (recommended)

Install **Tracker Plugin Configurator** from the App Hub (or App Management). Then:

1. Open it and pick the page type: **form field** (data entry forms) or **enrollment** (enrollment
   dashboard / add event / edit event).
2. Pick the program (or program stage / tracked entity type for forms).
3. Drag the installed plugin into the layout.
4. For form field plugins, map each **plugin alias** (`IdFromPlugin`, e.g. `nationalId`) to a
   tracked entity attribute or data element (`IdFromApp`). Aliases must match exactly what the
   plugin uses in `fieldsMetadata`/`setFieldValue`.
5. Save. The configuration is written to the data store, namespace `capture`.

**The saved configuration is a snapshot of the program metadata.** After adding/removing
attributes, data elements, sections or stages, re-open the configurator and re-save that program,
or new fields won't show and removed ones stay referenced.

## Capture: manual data store setup (advanced)

Everything lives in the `capture` data store namespace. Edit it with the Datastore Manager app or
the API. Prefer the configurator: a malformed config breaks the page for everyone.

| Plugin type     | Key                                                                                 | Shape (abridged)                                                                                                                                                                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Form field      | `dataEntryForms`                                                                    | `{ [programId \| programStageId \| trackedEntityTypeId]: [{ id, name, elements: [ { type: 'TrackedEntityAttribute', id } \| { type: 'plugin', id, pluginSource, fieldMap: [{ IdFromApp, IdFromPlugin, objectType: 'TrackedEntityAttribute' \| 'Attribute' }] } ] }] }` |
| Enrollment      | `enrollmentOverviewLayout`, `enrollmentEventNewLayout`, `enrollmentEventEditLayout` | `{ [programId]: { title, leftColumn: Widget[], rightColumn: Widget[] } }` where a plugin widget is `{ type: 'plugin', source: '<pluginSource>' }`. Copy the default layout from the docs and add to it.                                                                |
| Bulk data entry | `bulkDataEntry`                                                                     | `{ version: 1, config: [{ configKey, programId, pluginSource, title: { en: '…' }, subtitle?, dataKey? }] }`. `configKey` must be unique per `programId`.                                                                                                               |

`pluginSource` is `https://<instance>/api/apps/<app-name>/plugin.html`.

Full examples: <https://developers.dhis2.org/docs/capture-plugins/developer/form-field-plugins/manual-setup>,
`.../enrollment-plugins/manual-setup`, `.../bulk-data-entry-plugin/manual-setup`.

## Dashboard

1. Make sure `pluginType: 'DASHBOARD'` (or no `pluginType`) and the app is installed.
2. Open a dashboard → **Edit** → item selector → **Apps** → add the plugin.
3. Configure it in edit mode (the plugin gets `dashboardMode: 'edit'` or `'new'`), then save the
   dashboard.

Each placement gets its own `dashboardItemId`.
