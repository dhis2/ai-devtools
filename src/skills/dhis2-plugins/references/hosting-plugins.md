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

Pass the plugin's props type as a type argument, so custom props are checked:

```tsx
import { Plugin } from '@dhis2/app-runtime/experimental'

export type FacilityMapProps = {
    orgUnitId: string
    onSelect: (id: string) => void
}

export const FacilityMap = ({ orgUnitId, onSelect }: FacilityMapProps) => (
    <Plugin<FacilityMapProps>
        pluginShortName="facility-map"
        onError={(error) => console.error(error)}
        orgUnitId={orgUnitId}
        onSelect={onSelect}
    />
)
```

This needs an `@dhis2/app-runtime` release **newer than 3.17.6**. Check
`node_modules/@dhis2/app-runtime/build/types/experimental.d.ts` for `PluginComponentProps`.
On **3.17.6 and older**, apply these workarounds:

1. **Resolving the subpath.** `@dhis2/app-runtime/experimental` is only declared in the
   package's `exports` map, which `"moduleResolution": "node"` ignores. Set
   `"moduleResolution": "bundler"` in `tsconfig.json`. New create-app templates already do this.
2. **Custom props don't type-check.** The `Plugin` type only declares the reserved props, so
   `onError`, `showAlertsInPlugin` and custom props are rejected by the compiler (they still
   work at runtime). Widen the type once:

```tsx
import { Plugin } from '@dhis2/app-runtime/experimental'
import type { ComponentProps, FC } from 'react'

type HostOnlyProps = {
    onError?: (error: unknown) => void
    showAlertsInPlugin?: boolean
}

export const FacilityMapPlugin = Plugin as FC<
    ComponentProps<typeof Plugin> & HostOnlyProps & FacilityMapProps
>
```

### Jest

`@dhis2/cli-app-scripts` releases **newer than 12.11.10** map `@dhis2/app-runtime/experimental`
and the tsconfig `paths` aliases (`@/*`) for Jest automatically. They also merge an app's
`moduleNameMapper` with the platform defaults. On older versions, add a `jest.config.js`. It
replaces the default `moduleNameMapper`, so copy the CSS/file mocks into it as well:

```js
module.exports = {
    moduleNameMapper: {
        // Keep the CSS mock above the @/ alias: Jest uses the first pattern that matches,
        // so `@/App.module.css` would otherwise load the raw CSS file and fail to parse
        '\\.(css|less)$': '<rootDir>/test/styleMock.js',
        '^@/(.*)$': '<rootDir>/src/$1',
        '^@dhis2/app-runtime/experimental$':
            '<rootDir>/node_modules/@dhis2/app-runtime/build/cjs/experimental.js',
    },
}
```

```js
// test/styleMock.js: class names map to themselves. Answering __esModule with false
// keeps `import styles from './X.module.css'` from resolving to the string 'default'
module.exports = new Proxy(
    {},
    { get: (_, key) => (key === '__esModule' ? false : key) }
)
```

After upgrading to a release that maps these automatically, delete this `jest.config.js`. An
app-defined `^@/(.*)$` takes priority over the platform's CSS and file mocks, so keeping it
without the CSS entry above breaks aliased CSS imports.

## Sharing the contract

No package exports prop types for plugins. Define the contract once (e.g. `FacilityMapProps`
above) and share it between host and plugin, or publish it from the plugin repo. On the plugin side, `d2.config.js` can declare
`requiredProps: ['orgUnitId']` so the plugin errors clearly if the host forgets one. The check is
truthiness-based, so don't list props that can legitimately be `false`, `0` or `''`.
