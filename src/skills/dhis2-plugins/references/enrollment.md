# Capture enrollment plugins

An enrollment plugin is a widget placed in a column of one of the Capture enrollment pages:
the enrollment dashboard, "add event" and "edit event". Use it for custom visualisations
(growth charts), summaries, external data, or shortcuts.

`d2.config.js`: `entryPoints.plugin: './src/Plugin.tsx'`, `pluginType: 'CAPTURE_ENROLLMENT'`.

## Props

Source of truth: `dhis2/capture-app`
`src/core_modules/capture-core/components/Pages/common/EnrollmentPlugin/EnrollmentPlugin.tsx` and
`.../EnrollmentPageLayout/renderPageComponents/renderPageComponents.ts` (`getPropsForPlugin`).

```ts
export type EnrollmentPluginProps = {
    enrollmentId: string
    teiId: string // tracked entity id
    ownerOrgUnitId?: string // the enrollment owner; Capture 107.10.1 and later
    /** @deprecated The top bar org unit; can be undefined. Use `ownerOrgUnitId`. */
    orgUnitId?: string
    programId?: string
    programStageId?: string // set on add/edit event pages
    eventId?: string // set on the edit event page
    navigate: (path: string, scrollToTop?: boolean) => void
}
```

### Org unit

Use `ownerOrgUnitId`. `orgUnitId` is deprecated and will be removed in a future major version of
Capture. Capture before 107.10.1 has no `ownerOrgUnitId`, so to support those versions read
`ownerOrgUnitId ?? orgUnitId`. They are not the same org unit:

- `ownerOrgUnitId` is the **enrollment owner**, where the tracked entity currently belongs. It
  changes when the tracked entity is transferred.
- `orgUnitId` is the org unit **selected in Capture's top bar** (the `orgUnitId` in Capture's URL).
  It is the user's working context, and it is undefined when no org unit is selected.

Enrollment plugins don't get form `values`, so the owner is the only org unit they can read. A
"back to working list" link built from it opens the owner's list, which can differ from the list
the user came from.

The plugin gets **IDs only**: no values, no metadata. Fetch what you need with
`useDataQuery` (see the dhis2-apps skill, `references/data-fetching.md`). Use the tracker API:

```ts
const query = {
    trackedEntity: {
        resource: 'tracker/trackedEntities',
        id: ({ teiId }: { teiId: string }) => teiId,
        params: ({ programId }: { programId?: string }) => ({
            program: programId,
            fields: 'attributes[attribute,displayName,value],enrollments[enrollment,events[event,programStage,occurredAt,dataValues]]',
        }),
    },
}

const { data, loading, error } = useDataQuery(query, {
    variables: { teiId, programId },
})
```

Pass the IDs as query `variables` so the query re-runs when they change. Data the user edits
elsewhere on the page (for example in the profile widget) is **not** pushed to the plugin. Call
`refetch()` when freshness matters.

### `navigate`

`navigate(path)` pushes a route inside Capture (react-router `history.push`) and scrolls to top
unless `scrollToTop` is `false`. Paths are Capture's routes (check the Capture URL bar for the exact form on your version), for example:

- `/?programId=${programId}&orgUnitId=${ownerOrgUnitId}`: program working list
- `/enrollment?enrollmentId=${enrollmentId}`: enrollment dashboard
- `/enrollmentEventEdit?eventId=${eventId}&orgUnitId=${ownerOrgUnitId}`: edit an event

(`orgUnitId` in these paths is Capture's URL parameter, not the plugin prop.)

Use it instead of `window.location`: the plugin is in an iframe, so changing its own location
does not move Capture.

### Sizing

Capture sets the iframe **width** to the column width. Height follows the plugin's content
automatically. Don't use `100vh` or fixed heights, and design for narrow (right column) and
wide (left column) placements.

## Docs vs reality

- The published docs type `programId` as required. The host passes `program.id`, which is
  present on enrollment pages, but treat it as optional as the host type does.
- The docs type `navigate` as `(url: string) => void`. It also accepts a second
  `scrollToTop` boolean.
