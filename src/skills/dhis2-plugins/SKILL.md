---
name: dhis2-plugins
description: >
    Guide for building DHIS2 plugins: App Platform apps with a `plugin` entry point that a
    host app renders inside an iframe. Use this skill whenever the user wants to create,
    scaffold, type, debug, configure, or deploy a DHIS2 plugin: a Capture form field plugin,
    a Capture enrollment (dashboard / widget) plugin, a Capture bulk data entry plugin, a
    Dashboard plugin (custom dashboard item), or to embed/host a plugin in their own app with
    the app-runtime `<Plugin>` component. Also use it when the user mentions "capture plugin",
    "tracker plugin", "form field plugin", "enrollment plugin", "dashboard plugin",
    "Tracker Plugin Configurator", `pluginType`, `entryPoints.plugin`, `plugin.html`,
    `setFieldValue`, `fieldsMetadata`, `dashboardItemFilters` or `setDashboardItemDetails`,
    even if they don't say "plugin". Load the dhis2-apps skill alongside this one for
    general app concerns (data fetching, UI, testing).
---

# DHIS2 Plugin Development

A DHIS2 plugin is a regular App Platform app whose `d2.config.js` declares an
`entryPoints.plugin` component. A host app renders it in an iframe and passes it props.
Building one is mostly ordinary DHIS2 app development, so **also load the `dhis2-apps` skill**
for data fetching, `@dhis2/ui`, i18n and testing. This skill covers what is specific to plugins:
which host you target, the exact props that host passes, how to scaffold and develop against
mocks, and how to wire the plugin into the host.

The plugin framework is **experimental** and needs **DHIS2 40.5 or later**. Dashboard plugins
also need Dashboard app 101.0.0 or later.

## First: which plugin is it?

| The user wants to…                                                                  | Plugin type     | Host                                | `pluginType`              | Reference                       |
| ----------------------------------------------------------------------------------- | --------------- | ----------------------------------- | ------------------------- | ------------------------------- |
| Add a custom field/widget **inside** an event or enrollment/registration form       | Form field      | Capture data entry forms            | `CAPTURE_FORM_FIELD`      | `references/form-field.md`      |
| Add a widget to the **enrollment dashboard** or enrollment event pages              | Enrollment      | Capture enrollment pages            | `CAPTURE_ENROLLMENT`      | `references/enrollment.md`      |
| Do something to **many tracked entities at once** (grid entry, bulk update, dedupe) | Bulk data entry | Capture working lists / search page | `TRACKER_BULK_DATA_ENTRY` | `references/bulk-data-entry.md` |
| Show a custom **dashboard item**                                                    | Dashboard       | Dashboard app                       | `DASHBOARD`               | `references/dashboard.md`       |
| Render someone else's plugin **inside their own app**                               | (host side)     | Their app                           | n/a                       | `references/hosting-plugins.md` |

If it's unclear, ask. The four types receive completely different props.

Then read, in order:

1. The type's reference above (props, examples, gotchas).
2. `references/develop-and-deploy.md` (scaffold, mock harness, build, deploy).
3. `references/host-configuration.md` once the plugin is built and needs wiring into Capture or the Dashboard.

## Then: determine where you are

| Check                                              | Result                                                                                                                 |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `d2.config.js` has `entryPoints.plugin`            | **Existing plugin.** Read `d2.config.js`, `src/types/plugin.ts` (or equivalent) and the plugin entry first.            |
| `d2.config.js` exists without `entryPoints.plugin` | **Existing app → add a plugin entry.** See "Adding a plugin to an existing app" in `references/develop-and-deploy.md`. |
| No `d2.config.js`                                  | **New plugin.** Scaffold with the plugin template (below).                                                             |

## Scaffolding

```bash
pnpm create @dhis2/app@latest <plugin-name> --template plugin --pluginType <form-field|enrollment|bulk-data-entry|dashboard> --yes
```

This gives `src/Plugin.tsx` (the plugin), `src/types/plugin.ts` (host props, typed from the host's
source), `src/App.tsx` (a mock harness so `pnpm start` works without a host), and a `d2.config.js`
with the right `pluginType`. If the installed `@dhis2/create-app` doesn't know `--template plugin`
(it errors on the option or scaffolds the basic app), follow the manual steps in
`references/develop-and-deploy.md`.

## Rules

- **Type the host props explicitly.** No npm package exports them. Use the types in the type's
  reference file (taken from the host apps' source code). Where the published docs disagree, the
  reference files say so. Trust the host source.
- **The plugin is a component, not an app.** No routing and no app shell (header bar). It renders
  inside an iframe sized by the host. Keep the root layout fluid in width.
- **Plugins only get what the host passes.** Capture enrollment and bulk plugins get IDs only and
  fetch everything else with `useDataQuery` / the DHIS2 API (see `dhis2-apps`). Form field plugins
  can only read and write the fields mapped to them.
- **Callbacks are async messages across the iframe.** Calling `setFieldValue`, `navigate`,
  `onComplete` etc. posts a message to the host. Don't expect synchronous effects, and don't pass
  non-serialisable values (class instances, DOM nodes) as arguments.
- **Set `pluginType`.** Use `CAPTURE_FORM_FIELD`, `CAPTURE_ENROLLMENT`,
  `TRACKER_BULK_DATA_ENTRY` or `DASHBOARD`. DHIS2 core only lists a plugin in the Dashboard
  app when `pluginType` is `DASHBOARD` (or unset). Capture ignores `pluginType`; the non-`DASHBOARD`
  values are a naming convention that describes the plugin in `/api/apps` and the App Hub.
- **Use `@dhis2/ui` and `i18n.t()`** as in any DHIS2 app.
- **Verify after each change:** `pnpm exec tsc --noEmit`, `pnpm lint`, and `pnpm build` (a plugin
  build produces `plugin.html` and `plugin_type` in `build/app/manifest.webapp`).

## Troubleshooting

| Symptom                                                                 | Cause / fix                                                                                                                                                                                                                   |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Plugin doesn't appear in the Dashboard "Apps" item list                 | `pluginType` isn't `DASHBOARD`, or the app wasn't rebuilt/redeployed after adding `entryPoints.plugin`.                                                                                                                       |
| `setFieldValue` does nothing; console error about the field id          | `fieldId` must be a configured **alias** (IdFromPlugin), not the data element/attribute id.                                                                                                                                   |
| A BOOLEAN field rejects the value                                       | Pass the string `'true'`/`'false'`, not a boolean. See the value-format table in `references/form-field.md`.                                                                                                                  |
| New fields don't reach a configured form field plugin                   | The Capture configuration is a snapshot: re-save the program in the Tracker Plugin Configurator after metadata changes.                                                                                                       |
| `orgUnitId` prop is `undefined` in a Capture plugin                     | It is deprecated, and undefined when no org unit is selected in Capture's top bar. Form field plugins: `values.orgUnit?.id`. Enrollment plugins: `ownerOrgUnitId`. Fall back to `orgUnitId` only for Capture before 107.10.1. |
| Plugin renders blank / "These props are missing" in console             | `requiredProps` in `d2.config.js` lists a prop that is missing _or falsy_ (e.g. `viewMode: false`). Only list props that are always truthy.                                                                                   |
| Jest: `Cannot find module '@/…'` or `'@dhis2/app-runtime/experimental'` | Fixed in `@dhis2/cli-app-scripts` 12.12.0 and later (update it). On older versions add a `jest.config.js` mapping, see `references/hosting-plugins.md` § Jest.                                                                |
| CORS / blank iframe when pointing Capture at `localhost`                | Serve the plugin from the same origin as DHIS2 (deploy it), or use the dev proxy; see `references/develop-and-deploy.md`.                                                                                                     |
