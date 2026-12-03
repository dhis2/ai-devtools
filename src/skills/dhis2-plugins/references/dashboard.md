# Dashboard plugins

A dashboard plugin is a custom dashboard item. Users add it from the "Apps" section of the item
selector while editing a dashboard. Each placement is a separate item with its own
`dashboardItemId`, so one plugin can appear several times with different configuration.

`d2.config.js`: `entryPoints.plugin: './src/Plugin.tsx'`, **`pluginType: 'DASHBOARD'`**. DHIS2 core only
offers apps whose `pluginType` is `DASHBOARD` (or unset) in the item selector. Needs Dashboard app
101.0.0 or later.

## Props

Source of truth: `dhis2/dashboard-app` `src/components/Item/AppItem/Item.jsx` (props passed to
`<Plugin>`), `src/modules/dashboardModes.js`, `src/components/Item/AppItem/itemDetailsReducer.js`.

```ts
export type DashboardFilterItem = { id: string; name: string; path?: string }

// keyed by dimension: 'ou', 'pe', or a dynamic dimension id
export type DashboardItemFilters = Record<string, DashboardFilterItem[]>

export type DashboardMode = 'view' | 'edit' | 'new' | 'print' | 'print-layout'

export type DashboardItemDetails = {
    itemTitle?: string
    appUrl?: string
    onRemove?: () => void
}

export type DashboardPluginProps = {
    dashboardItemId: string
    dashboardItemFilters: DashboardItemFilters
    dashboardMode: DashboardMode
    setDashboardItemDetails: (details: DashboardItemDetails) => void
    cacheId: string // `${dashboardId}-${itemId}`
    isParentCached: boolean // the dashboard has been made available offline
}
```

### Modes

- `'edit'` and `'new'`: the user is editing the dashboard. Show configuration UI here.
  **`dashboardItemFilters` is always `{}`** in these modes.
- `'view'`: normal display. Apply filters.
- `'print'` and `'print-layout'`: no interaction. Render static output without hover-only
  information or animations.

Use helpers like `const isEditMode = (m) => m === 'edit' || m === 'new'` rather than
comparing to `'edit'` only.

### Filters

`dashboardItemFilters.ou` holds org units (with `path`). `dashboardItemFilters.pe` holds periods
(fixed IDs like `202401` or relative ones like `LAST_12_MONTHS`). Other keys are dynamic
dimension IDs with selected items. An empty object means "no filter": fall back to the item's
own configuration. Pass filters into analytics requests as `dimension`/`filter` params.

### Per-item configuration

Store configuration per placement, keyed by `dashboardItemId`, in the data store under your
app's namespace (declare `dataStoreNamespace` in `d2.config.js`):

```ts
const configQuery = {
    config: {
        resource: 'dataStore/my-plugin',
        id: ({ id }: { id: string }) => id,
    },
}
// 404 = not configured yet → show setup UI in edit mode, a "not configured" notice in view mode
```

Register cleanup (e.g. deleting the item's data store key) via `setDashboardItemDetails({ onRemove })`.
It is called when the user removes the item, but cannot prevent the removal.

### `setDashboardItemDetails`

- `itemTitle` replaces the item header title (defaults to the app name).
- `appUrl` is **appended** to the app's launch URL for the "Open in app" link (e.g.
  `#/items/${dashboardItemId}`). The link is recomputed on **every** call, so omitting `appUrl`
  resets it to the bare launch URL. Always pass it together with other keys. If the app has no
  `app` entry point there is no launch URL and no link.
- `onRemove` is stored and called when the user removes the item.

Call it from a `useEffect` with stable dependencies. It is a reducer dispatch on the host and
re-renders the item.

### Sizing

The item has fixed dimensions set by the dashboard layout. The plugin gets the full item area
minus the header. Use `height: 100%` layouts and handle small items. Avoid content-driven height.

## Docs vs reality

- The published docs list three modes (`view`, `edit`, `print`). The host also passes `new`
  and `print-layout`.
- The docs omit `cacheId` and `isParentCached`.
- The docs don't mention that filters are `{}` in edit mode, or that `appUrl` is appended to the
  launch URL and reset when omitted.
