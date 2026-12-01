# Developing, building and deploying a plugin

## Scaffold (preferred)

```bash
pnpm create @dhis2/app@latest <plugin-name> --template plugin --pluginType <form-field|enrollment|bulk-data-entry|dashboard> --yes
cd <plugin-name>
```

`--pluginType` alone implies `--template plugin`. The result:

| File                  | Purpose                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| `src/Plugin.tsx`      | The plugin component (`entryPoints.plugin`). Default export, receives host props.                          |
| `src/types/plugin.ts` | Host props for the chosen type (same types as this skill's reference files).                               |
| `src/App.tsx`         | **Mock harness** (`entryPoints.app`): renders `Plugin` with realistic mocked props and stateful callbacks. |
| `d2.config.js`        | `entryPoints.app` + `entryPoints.plugin`, `pluginType` per convention.                                     |

Then update the platform libraries as in the dhis2-apps skill's bootstrapping step
(`pnpm update --latest @dhis2/app-runtime @dhis2/ui @dhis2/cli-app-scripts`).

## Manual setup (older create-app, or an existing app)

If `--template plugin` isn't recognised, or you're adding a plugin to an existing app:

1. Scaffold a normal app if needed: `pnpm create @dhis2/app@latest <name> --typescript --yes`.
2. In `d2.config.js` add the plugin entry and type:

    ```js
    const config = {
        type: 'app',
        entryPoints: {
            app: './src/App.tsx', // optional for a plugin-only project; keep it for the mock harness
            plugin: './src/Plugin.tsx',
        },
        pluginType: 'DASHBOARD', // or CAPTURE_FORM_FIELD / CAPTURE_TRACKER_ENROLLMENT / CAPTURE_TRACKER_BULK_DATA_ENTRY
    }
    module.exports = config
    ```

3. Create `src/types/plugin.ts` with the props type from the type's reference file.
4. Create `src/Plugin.tsx` as a default-exported component typed with those props.
5. For a plugin-only project, turn `src/App.tsx` into a harness that renders `<Plugin>` with mocked
   props (see below). For an existing app, leave `App.tsx` alone and add a separate harness route
   if useful.
6. `pnpm build` and confirm `build/app/plugin.html` exists and `build/app/manifest.webapp`
   contains `"plugin_type"`.

## The mock harness

`pnpm start` serves the app entry at `http://localhost:3000` and the real plugin entry at
`http://localhost:3000/plugin.html`. Opened directly, `plugin.html` has **no host**, so it gets no
props. Develop against the harness instead:

- Mock props with the **exact types** from `src/types/plugin.ts` so the compiler catches drift.
- Make callbacks behave like the host: `setFieldValue` updates mocked `values` (and rejects unknown
  aliases), `setDashboardItemDetails` merges, `onComplete` returns a promise.
- Log every callback call (console + an on-screen log) so behaviour is visible.
- For plugins that fetch data (enrollment, bulk), point the harness at a real instance:
  `pnpm start --proxy https://YOUR_DHIS2_INSTANCE_URL`, and look up real IDs in the harness
  rather than hard-coding ones that only exist on one database.

The harness runs inside the full app shell, so `useDataQuery`, alerts and i18n work the same as in
the plugin.

**Before release:** the `app` entry makes the plugin also show up as an app in the DHIS2 app menu.
Either remove `entryPoints.app` (and `src/App.tsx`, and the harness test), or turn `App.tsx` into
something useful for end users, for example the configuration UI of a dashboard plugin.

## Testing

Unit-test `Plugin` directly with mocked props and `CustomDataProvider` (see the dhis2-apps skill,
`references/testing.md`). Assert on the callbacks:

```tsx
const setFieldValue = jest.fn()
render(
    <CustomDataProvider data={{}}>
        <Plugin {...baseProps} setFieldValue={setFieldValue} />
    </CustomDataProvider>
)
await user.click(screen.getByRole('button', { name: /generate/i }))
expect(setFieldValue).toHaveBeenCalledWith(
    expect.objectContaining({ fieldId: 'generatedId' })
)
```

## Build and deploy

```bash
pnpm build          # → build/bundle/<name>-<version>.zip (contains index.html and plugin.html)
pnpm run deploy     # uploads the bundle to an instance (needs App Management authority).
                    # Note: `pnpm deploy` (without run) is a different, built-in pnpm command.
```

Or upload the zip in the App Management app, or publish to the App Hub. After installing, the
plugin is served at:

```
https://<instance>/api/apps/<app-name>/plugin.html
```

That URL is the `pluginSource` the Capture configuration points to. Dashboard plugins are found
by `pluginType` automatically. Then wire it up: `references/host-configuration.md`.

## Testing inside the real host

- **Preferred:** deploy to a dev/test instance and configure it there. The plugin is then served
  from the same origin as the host, so there are no CORS or cookie issues.
- **Fast loop for Capture plugins:** in a manual data store configuration, point `pluginSource` at
  `http://localhost:3000/plugin.html` while running `pnpm start --proxy <instance>`. Cross-origin
  iframes are often blocked by browser cookie/CORS rules; if the iframe stays blank, deploy
  instead.
