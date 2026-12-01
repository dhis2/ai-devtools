# Hosting plugins in your own app

Any App Platform app can render a plugin with the `Plugin` component from
`@dhis2/app-runtime/experimental`. It creates an iframe, loads the plugin and keeps props in sync.
The plugin must be built with the App Platform (`entryPoints.plugin`).

```tsx
import { Plugin } from '@dhis2/app-runtime/experimental'

const MyHost = ({ orgUnitId }: { orgUnitId: string }) => {
    const onSave = useCallback((value: string) => {
        /* ... */
    }, [])
    return (
        <Plugin
            pluginShortName="my-plugin" // or pluginSource="https://…/api/apps/my-plugin/plugin.html"
            onError={(error) => console.error(error)}
            // everything below is passed to the plugin as props
            orgUnitId={orgUnitId}
            onSave={onSave}
        />
    )
}
```

## Reserved props (never reach the plugin component)

`pluginSource`, `pluginShortName`, `height`, `width`, `className`, `clientWidth` and `onLoad` are
used by `<Plugin>` itself. `onError` and `showAlertsInPlugin` are sent across the iframe and used
by the App Platform's plugin wrapper on the plugin side. They work, but they are not in the
published TypeScript type (see below).

| Prop                 | Notes                                                                            |
| -------------------- | -------------------------------------------------------------------------------- |
| `pluginShortName`    | App short name from `/api/apps`. Used to find the plugin entry.                  |
| `pluginSource`       | URL of `plugin.html`. Takes precedence over `pluginShortName`.                   |
| `onError`            | Called when the plugin hits its error boundary.                                  |
| `showAlertsInPlugin` | Default `false`: plugin alerts (`useAlert`) are shown by the host app. Leave it. |
| `height`             | Fixed iframe height. Default: auto-resize to the plugin's content height.        |
| `width`              | iframe width, default `100%`.                                                    |
| `clientWidth`        | Let content drive the width, typically `'max-content'`.                          |
| `className`          | Applied to the iframe. For margins, wrap `<Plugin>` in a div instead.            |
| `onLoad`             | iframe `load` event.                                                             |

`height`/`width` are not forwarded. Pass e.g. `pluginHeight` if the plugin needs to know.

## Custom props

Every other prop is forwarded. On the plugin side, the platform strips its internal channel props
(`alertsAdd`, `setPluginHeight`, `setPluginWidth`, `setInErrorState`, `clientWidth`,
`showAlertsInPlugin`, `onError`, …) so the plugin component receives exactly the props you passed.

- Props are posted across the iframe whenever they change. Memoise objects and callbacks
  (`useMemo`/`useCallback`) or every host render re-sends them and re-renders the plugin.
- Values must survive structured cloning. Functions are proxied, but class instances, DOM nodes
  and React elements are not.
- Callbacks are asynchronous from the plugin's point of view. Return promises if the plugin needs
  a result.

## TypeScript setup

Two things trip up TypeScript hosts:

1. **Resolving the subpath.** `@dhis2/app-runtime/experimental` is declared in the package's
   `exports` map, which `"moduleResolution": "node"` (the create-app default) ignores. Set
   `"moduleResolution": "bundler"` in `tsconfig.json`. If Jest can't resolve it either, add a
   `moduleNameMapper` entry pointing `^@dhis2/app-runtime/experimental$` at
   `@dhis2/app-runtime/build/cjs/experimental.js`.
2. **Custom props don't type-check.** The published `Plugin` type only declares the reserved
   props (`pluginSource`, `pluginShortName`, `height`, `width`, `className`, `clientWidth`,
   `onLoad`). `onError`, `showAlertsInPlugin` and every custom prop are forwarded at runtime but
   rejected by the compiler. Widen the type once with your plugin's contract:

```tsx
import { Plugin } from '@dhis2/app-runtime/experimental'
import type { ComponentProps, FC } from 'react'

export type FacilityMapProps = {
    orgUnitId: string
    onSelect: (id: string) => void
}

type HostOnlyProps = {
    onError?: (error: unknown) => void
    showAlertsInPlugin?: boolean
}

export const FacilityMapPlugin = Plugin as FC<
    ComponentProps<typeof Plugin> & HostOnlyProps & FacilityMapProps
>
```

## Sharing the contract

No package exports prop types for plugins. Define the contract once (e.g. `FacilityMapProps`
above) and share it between host and plugin, or publish it from the plugin repo. On the plugin side, `d2.config.js` can declare
`requiredProps: ['orgUnitId']` so the plugin errors clearly if the host forgets one. The check is
truthiness-based, so don't list props that can legitimately be `false`, `0` or `''`.
