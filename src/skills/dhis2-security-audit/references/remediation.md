# Remediation patterns

Fixes for each check in `checklist.md`, using DHIS2 platform mechanisms. Read the app's
existing code first and match its style:

- **App Platform apps:** TypeScript or JavaScript, `@dhis2/app-runtime` hooks or TanStack
  Query around the data engine. Before using a hook, check its signature in
  `node_modules/@dhis2/app-runtime/`.
- **Classic apps:** plain JavaScript (often jQuery) calling `../api/` with the session cookie.
  Use the app's existing request helper; don't add a framework.

Payload shapes (sharing formats, route and event hook `auth` types, DataStore sharing) change
between DHIS2 versions. Check them against the API docs or `@dhis2/api-types` for the versions
the app supports.

| Check                | Fix                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------- |
| SEC-SUPPLY-CHAIN     | No code fix: stop, don't run anything, escalate; rotate leaked secrets                    |
| SEC-CRED             | Move the call behind a restricted DHIS2 Route; rotate the credential                      |
| SEC-DHIS2-AUTH       | Use the DHIS2 session; no stored or shared DHIS2 credentials                              |
| SEC-DATASTORE-ACCESS | Reserve the namespace; set sharing on keys; treat values as untrusted                     |
| SEC-SETUP            | Admin group by `code`; closed public sharing; secrets in `auth`; narrow event hook source |
| SEC-AUTHZ            | Enforce with sharing and authorities on the server; UI checks on top                      |
| SEC-EXT-FETCH        | Call `routes/<id>/run`; restrict the route                                                |
| SEC-XSS              | Text APIs or context-aware escaping; sanitize only when HTML is needed                    |
| SEC-AI               | Review-then-save; plain-text output; untrusted text marked as data                        |
| SEC-DATASTORE        | `userDataStore` for per-user data; `encrypt: true`; no wider copies                       |
| SEC-INPUT            | Typed parameters with an allowlist                                                        |
| SEC-CSV              | Prefix formula characters with `'`; quote every cell                                      |
| SEC-LEAK             | Log status codes; show messages, not raw errors; request the fields used                  |
| SEC-HARDCODE         | Resolve at runtime; admin-configured settings                                             |
| SEC-EXT-ASSETS       | Install the asset as a dependency, or copy the official file, and bundle it               |
| SEC-CSP              | Move scripts to files, drop `eval`, bundle assets; document overrides for what must stay  |
| SEC-DEPS             | Upgrade; replace copied libraries with official releases                                  |
| SEC-BACKEND          | Fail fast on missing secrets; reject bad tokens; lock down endpoints                      |
| SEC-LINKS            | Add `rel="noreferrer"`                                                                    |
| SEC-GLOBALS          | Wrap scripts in a module or IIFE; rename clashing names                                   |

---

## SEC-SUPPLY-CHAIN: stop and escalate

There is no code fix to offer for malicious code. In the report:

1. List each suspicious file or entry with what you saw (for example "`public/fonts/x.woff2` is
   JavaScript; `postinstall` runs it", or "`left-pad` resolves from a GitHub tarball").
2. Tell the user not to install, build, run, or deploy the repository, and not to install the
   app on any instance.
3. Recommend escalating to whoever handles security for the review, and asking the submitter
   to explain the files. For a PolinRider scanner `[ HIT ]`, also give the machine steps in
   `references/supply-chain-iocs.md` (stop using it, disconnect, contact the DHIS2 security
   team from a clean device, wipe and rotate credentials).

Do not run, decode by executing, or "test" the suspicious code. Reading it as text is fine.

For problems that are not malicious:

- **Secrets in history or old zips:** rotate them first. Then the owner can rewrite history
  (`git filter-repo`) and force-push, but treat the secret as public regardless: forks, clones,
  and downloaded zips keep it.
- **Release zip that doesn't match the source:** rebuild the zip from the tagged source in CI
  and publish that one.
- **Known-malicious dependency version (`MAL-` in OSV):** this is malicious code, so handle it
  as above. Also: anyone who installed with that lockfile should treat the machine as
  compromised and rotate credentials (see `references/supply-chain-iocs.md`). Then move to a
  version the advisory lists as safe, regenerate the lockfile, and check the other packages
  from the same maintainer.
- **Very recently published versions:** pin to an older version unless there is a reason, and
  set a minimum release age so new versions wait before they can be installed. Keep install
  scripts off by default too:

    ```ini
    # .npmrc (npm 11+): days
    min-release-age=7
    ignore-scripts=true
    ```

    ```yaml
    # pnpm-workspace.yaml (pnpm 10): minutes
    minimumReleaseAge: 10080
    onlyBuiltDependencies: [] # list only packages that really need install scripts
    ```

    For Yarn, use the release-age setting of the Yarn version in use, if it has one.
    Dependabot and Renovate have their own cooldown setting for update PRs.

- **Code that runs on open, install, or commit:** remove tasks, hooks, devcontainer commands,
  and `.pnpmfile.cjs` hooks that download or run anything beyond the project's own tools.
  Config files should only export configuration; move anything else into a script someone
  runs on purpose. Replace a committed Yarn release with the official one for that version.
  If a task or hook was malicious, it has probably already run on every machine that opened
  the repository: handle it as malicious code (above).
- **Non-registry lockfile sources:** replace with the published npm package, or document why
  a fork is needed and pin it to a commit hash.
- **Install scripts in dependencies:** keep them only for packages that need them (native
  builds); with pnpm, list the allowed ones in `onlyBuiltDependencies`.
- **Hidden Unicode:** remove the characters; add an editor or lint rule that flags them.

## SEC-CRED and SEC-EXT-FETCH: use a restricted DHIS2 Route

A Route is a server-side proxy built into DHIS2. The administrator stores the upstream URL
and credentials on the server (encrypted, not readable back through the API); the app calls
the route and never sees the credentials. Key rotation needs no app release.

**Steps for the user** (outside the code; write these in your report, don't do them):

1. Rotate the leaked credential with the third-party provider. Removing it from the code does
   not remove it from git history, release zips, or bundles already installed on instances.
2. Create a route in the Route Manager app or via the `routes` API: upstream URL, credentials
   in `auth` (for example `http-basic`, `api-token`, or `oauth2-client-credentials`), and an
   `authorities` list for who may call it. Remote upstreams must be allowed in the server
   configuration (`dhis.conf`); check the Route docs for the instance's DHIS2 version.
3. **Restrict the route's sharing** to the app's users (a user group), with no public access.
   A route anyone can run lets anyone use its credentials.
4. Tell the app which route to use: a route code stored in the app's settings, not a
   hardcoded UID.

**Code change (App Platform):**

```typescript
import { useDataEngine } from '@dhis2/app-runtime'

const engine = useDataEngine()

// Before: fetch('https://api.example.com/v1/lookup', { headers: { Authorization: `Bearer ${KEY}` } })
const { result } = await engine.query({
    result: {
        resource: `routes/${routeId}/run`,
    },
})
```

**Classic app:** `fetch(`../api/routes/${routeId}/run`, { credentials: 'include' })`.

For a path below the upstream URL, append it after `run/` (for example
`routes/${routeId}/run/v1/lookup`); check that the route was created with wildcard paths
enabled. Remove the key from the code, from `.env*` files, and from any settings screen that
collected it. Add committed `.env` files to `.gitignore`.

If the app creates the route itself during setup, see SEC-SETUP for the payload.

## SEC-DHIS2-AUTH: use the session

In a DHIS2 web app, remove the login form and any stored DHIS2 credentials. DHIS2 handles
sign-in; `@dhis2/app-runtime` (or a classic app's `../api/` requests) sends the user's
session. Remove `Authorization: Basic` headers built for DHIS2 and any password kept in Redux,
Zustand, Recoil, context, or a global variable.

For code outside a DHIS2 web app that must sign in (R, Python, browser extensions):

- Prefer a DHIS2 personal access token with only the authorities the tool needs, and an
  expiry.
- Store it with the OS keyring or the platform's secret store, never in a plain file the tool
  writes (`credentials.rds`, a JSON config) or in `localStorage`.
- Make clear in the UI that actions run with that user's permissions.

Never give unauthenticated users access to DHIS2 through a shared account. If anonymous data
collection is a requirement, it is an administrator decision about DHIS2's own mechanisms, not
an app-level workaround.

## SEC-DATASTORE-ACCESS: reserve the namespace and share keys

**Reserve the namespace** so that only users with access to the app (and superusers) can use
it:

```js
// d2.config.js (App Platform)
const config = {
    type: 'app',
    name: 'my-app',
    dataStoreNamespace: 'my-app',
    // ...
}
```

```json
// manifest.webapp (classic)
{
    "activities": {
        "dhis": {
            "href": "*",
            "namespace": "my-app"
        }
    }
}
```

Reservation applies when the app is installed. Tell the user that existing installations need
the new version installed, and that data already written by others should be checked.

A reserved namespace is still open to **every user of the app**, not only admins. Admin-only
settings need one of the next two steps.

**Set sharing on keys the app creates** when only some users should change them (for example
admin settings). A new key gets public `rw------` by default. After creating it, look up the
key's id and replace its sharing, so the public gets read-only access and an admin group gets
write access:

```js
// key id from the key's metadata
const { meta } = await engine.query({
    meta: { resource: 'dataStore/my-app/config/metaData' },
})
const id = meta.id

await engine.mutate({
    resource: 'sharing',
    type: 'create', // POST /api/sharing?type=dataStore&id=<id>
    params: { type: 'dataStore', id },
    data: {
        object: {
            publicAccess: 'r-------',
            userGroupAccesses: [{ id: adminGroupId, access: 'rw------' }],
        },
    },
})
```

Classic apps send the same body with `fetch('../api/sharing?type=dataStore&id=' + id, { method:
'POST', ... })`. Add this to the setup step so new installations get it too.

**Or use an additional namespace with authorities** (DHIS2 2.42+) for admin-only settings.
Older versions don't support it, so check the versions the app supports:

```js
// d2.config.js
additionalNamespaces: [{ namespace: 'my-app-admin', authorities: ['F_SYSTEM_SETTING'] }],
```

In `manifest.webapp`, add the same entry under `activities.dhis.additionalNamespaces`. The
server reads `authorities` (read and write) and `readOnlyAuthorities`, so use those names.

**Treat values as untrusted** even after this: escape them when rendering (SEC-XSS), and
validate settings that change behaviour (URLs, endpoints, ids) against an allowlist or format
before using them.

## SEC-SETUP: lock down what the app creates and ships

Create an admin user group the app can find again by `code`, then share every object the app
creates with that group only.

```typescript
const ADMIN_GROUP_CODE = 'MY_APP_ADMINS'

const ensureAdminGroup = async (engine: DataEngine): Promise<string> => {
    const { groups } = await engine.query({
        groups: {
            resource: 'userGroups',
            params: { filter: `code:eq:${ADMIN_GROUP_CODE}`, fields: 'id' },
        },
    })
    const existing = groups.userGroups[0]
    if (existing) {
        return existing.id
    }

    const { ids } = await engine.query({
        ids: { resource: 'system/id', params: { limit: 1 } },
    })
    const id = ids.codes[0]
    await engine.mutate({
        resource: 'userGroups',
        type: 'create',
        data: {
            id,
            name: 'My App administrators',
            code: ADMIN_GROUP_CODE,
            users: [],
        },
    })
    return id
}
```

```typescript
// SQL views, event hooks, routes, and other objects the app creates
const sharing = {
    publicAccess: '--------', // or 'r-------' if every user must read it
    userGroupAccesses: [{ id: adminGroupId, access: 'rw------' }],
}

// Event hook source: only the events and fields the receiver needs.
// The path is a prefix: 'metadata' would send every metadata change on the instance.
const source = {
    path: 'metadata.dataElement',
    fields: 'id,code,name,valueType',
}

// Event hook target: the secret goes in `auth` (encrypted, not returned), not in `headers`
const target = {
    type: 'webhook',
    url: `${apiUrl}/webhooks/dhis2`,
    contentType: 'application/json',
    // DHIS2 2.42+: send any header, e.g. a Bearer token
    auth: {
        type: 'api-headers',
        headers: { Authorization: `Bearer ${token}` },
    },
}
```

Choose the `auth` type that matches what the receiver expects:

| Receiver expects                   | `auth`                                                     | DHIS2 |
| ---------------------------------- | ---------------------------------------------------------- | ----- |
| `Authorization: Bearer <token>`    | `{ type: 'api-headers', headers: { Authorization: ... } }` | 2.42+ |
| Any other header, e.g. `X-API-Key` | `{ type: 'api-headers', headers: { 'X-API-Key': key } }`   | 2.42+ |
| `Authorization: ApiToken <token>`  | `{ type: 'api-token', token }`                             | 2.40+ |
| Basic auth                         | `{ type: 'http-basic', username, password }`               | 2.40+ |

`api-token` sends the `ApiToken` scheme, which suits a DHIS2 receiver. A receiver that
expects `Bearer` rejects it. On 2.40–2.41, change the receiver to accept basic auth or an
`ApiToken` header rather than putting the token in `headers`.

Newer DHIS2 versions use `sharing: { public: '--------', userGroups: { [id]: { id, access } } }`;
use the format the supported versions accept.

Also:

- **Routes:** share them with the app's user group only, never public; put credentials in
  `auth`.
- **Metadata packages:** set `publicAccess`/`sharing.public` to the least each object needs
  (often `r-------` for metadata and no public data access); give data write through user
  groups. Remove user roles from the package, or keep their authorities to what the app needs.
  Document which groups an admin must assign after import.
- **Idempotent setup:** before recreating an object, fetch it and compare the fields that
  matter (URL, sharing). Recreate only when they differ. Secrets in `auth` are not returned,
  so don't compare them.
- **Visible errors:** show setup errors to the admin (`useAlert`, a `NoticeBox`, or the classic
  app's own message area), not only in the console.
- **Steps for the user:** add the right people to the admin group in the Users app; fix sharing
  on objects the app already created openly; rotate any token that was stored in `headers`.
- **Documentation:** say in the UI and README what data each hook or integration sends, and
  where.

## SEC-AUTHZ: enforce on the server, check in the UI

The server enforces; the UI only reflects it. First fix sharing and authorities on what the
app writes (SEC-SETUP, SEC-DATASTORE-ACCESS), so that the API refuses what a role shouldn't
do. Then gate the UI:

```typescript
const meQuery = {
    me: { resource: 'me', params: { fields: 'id,username,authorities' } },
}

export const hasAuthority = (authorities: string[], required: string) =>
    authorities.includes('ALL') || authorities.includes(required)
```

```tsx
const { data, loading, error } = useDataQuery(meQuery)

if (loading) {
    return <CircularLoader />
}

const canConfigure =
    !error && hasAuthority(data?.me.authorities ?? [], 'F_SYSTEM_SETTING')

return canConfigure ? <SetupScreen /> : <NoticeBox>{i18n.t('...')}</NoticeBox>
```

If the app uses TanStack Query around the data engine (often through a wrapper such as
`useApiDataQuery`), fetch `me` with that wrapper and keep the same logic: deny while
`isLoading` and on `error`. Classic apps fetch `../api/me?fields=id,username,authorities`.

Use the authority the feature actually needs (for example `F_SYSTEM_SETTING`, or the
authority the related server endpoint checks); find it in the `dhis2-core` source when
unsure. Deny on error and while loading.

Match authorities exactly (`includes`), never by prefix. Keep the check in one small helper
and add unit tests for each case: has the authority, has `ALL`, lacks it, and loading or
error. When fixing an inverted or fall-through check, write the tests first.

## SEC-XSS: render as text, or escape for the context

**React and other frameworks:** render values as text; frameworks escape text content.

```tsx
// Before
<div dangerouslySetInnerHTML={{ __html: description }} />

// After
<p>{description}</p>
```

**Template-string HTML (classic apps):** build elements with DOM APIs and set `textContent`
and attributes through properties, or escape every interpolated value for its context.

```js
// Before
row.innerHTML = `<td>${name}</td><td><input value="${note}"></td>`

// After: DOM APIs, no parsing of untrusted text
const nameCell = document.createElement('td')
nameCell.textContent = name
const input = document.createElement('input')
input.value = note
```

When template strings stay, use one escape helper for HTML text and quoted attributes, and
use it on every value:

```js
const escapeHtml = (value) =>
    String(value ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;')

row.innerHTML = `<td>${escapeHtml(name)}</td><td><input value="${escapeHtml(note)}"></td>`
```

Escaping for HTML is not enough in every context:

- **URLs** (`href`, `src`): allow only `http:` and `https:` (or relative paths), then escape:

    ```js
    const isSafeUrl = (value) => {
        try {
            return ['http:', 'https:'].includes(
                new URL(value, location.href).protocol
            )
        } catch {
            return false
        }
    }
    ```

- **CSS** (`style="background:${color}"`): validate against a strict format, for example
  `/^#[0-9a-f]{3,8}$/i` for colours, or set `element.style.backgroundColor` from a validated
  value.
- **Event handler attributes** (`onclick="f('${id}')"`): don't build them from data. Use
  `addEventListener` and `data-*` attributes set through `dataset`.

If content genuinely needs HTML (rich text from a trusted editor), sanitize with DOMPurify and
keep the allowed tags small. For markdown, use a renderer that doesn't pass raw HTML through.
Replace `eval`/`new Function` with explicit parsing (for example `JSON.parse`).

**Custom forms** (`dataEntryForm.htmlCode`): the same rules apply to the HTML the app saves.
Escape every name, label and description with `escapeHtml` before putting it into the form,
and keep data out of `<script>` blocks and event handler attributes; put it in `data-*`
attributes (escaped) and read it from there.

## SEC-AI: review before saving, and keep untrusted text as data

Show AI output for review and save only on an explicit user action. Render it as text.

```tsx
const [suggestion, setSuggestion] = useState<string | null>(null)

const handleGenerate = async () => {
    const result = await generateSuggestion(input) // through a restricted Route, see SEC-CRED
    setSuggestion(result) // show for review, do not save yet
}

return suggestion ? (
    <>
        <p>{suggestion}</p>
        <Button primary onClick={() => save({ value: suggestion })}>
            {i18n.t('Save')}
        </Button>
        <Button onClick={() => setSuggestion(null)}>{i18n.t('Discard')}</Button>
    </>
) : (
    <Button onClick={handleGenerate}>{i18n.t('Generate')}</Button>
)
```

The same applies to background features such as auto-translation: show the result and let
the user accept it before it is saved.

**Prompt injection:** keep instructions and outside text apart. Put untrusted text in a
clearly delimited data section and tell the model to treat it as data. More important, don't
let model output trigger actions on its own: no writes, tool calls, or API requests from model
output without the user's approval, and validate any structured output (ids, fields) against
what the user is allowed to do.

**Where data goes:** keep AI settings (endpoint, provider, model) admin-only (see
SEC-DATASTORE-ACCESS), or better, fixed in a Route the admin controls.

When personal or patient data goes to an external AI service, add a visible notice in the UI
before sending (what is sent, to whom), document it in the README, and suggest a local model
for sensitive deployments. Send the smallest input that works: aggregates or summaries rather
than records, and only the fields the prompt needs. Name the provider and hosting in the UI,
and say that actions run with the user's DHIS2 permissions.

## SEC-DATASTORE: right store, encrypted, no wider copies

```typescript
// Per-user settings → userDataStore (scoped to the current user)
const saveUserSettings = {
    resource: 'userDataStore/my-app/settings',
    type: 'update' as const,
    data: { theme: 'dark' },
}

// Sensitive internal config → encrypt at rest
const saveConfig = {
    resource: 'dataStore/my-app/config',
    type: 'update' as const,
    params: { encrypt: true },
    data: config,
}
```

Use `create` for a key that doesn't exist yet and `update` for one that does; keep the app's
existing create/update logic.

For copies of metadata or data (backups, caches), store them where they get the same
protection as the originals: keys shared only with the users who could read the originals,
`userDataStore` for per-user copies, or don't copy at all.

## SEC-INPUT: typed parameters with an allowlist

```typescript
// Before: any key in the string becomes a query parameter
filterQuery.split('&').forEach((pair) => {
    const [key, value] = pair.split('=')
    params[key] = value
})

// After: keep filters as typed state and copy only known keys
const ALLOWED_FILTERS = ['auditType', 'createdBy', 'uid'] as const
type Filters = Partial<Record<(typeof ALLOWED_FILTERS)[number], string>>

const toParams = (filters: Filters) =>
    Object.fromEntries(
        ALLOWED_FILTERS.filter((key) => filters[key]).map((key) => [
            key,
            filters[key],
        ])
    )
```

Validate ids from the URL as DHIS2 UIDs (`/^[A-Za-z][A-Za-z0-9]{10}$/`) before using them, pick
resources and SQL views from a fixed map rather than from the URL, and encode values put into
URLs (`encodeURIComponent`) in classic apps.

## SEC-CSV: neutralise formula characters

Prefix text cells that start with a formula character with `'`, leave numbers alone, and quote
every cell:

```js
const FORMULA_START = /^[=+\-@\t\r]/
const NUMBER = /^-?\d+(\.\d+)?([eE][+-]?\d+)?$/

const csvCell = (value) => {
    if (value === null || value === undefined) {
        return ''
    }
    let text = String(value)
    if (
        typeof value !== 'number' &&
        !NUMBER.test(text) &&
        FORMULA_START.test(text)
    ) {
        text = `'${text}`
    }
    return `"${text.replace(/"/g, '""')}"`
}

const csvRow = (cells) => cells.map(csvCell).join(',')
```

With Papa Parse, `Papa.unparse(rows, { escapeFormulae: true })` does the same for text; pass
numbers as numbers, since it also prefixes numeric strings such as `'-5'`. With SheetJS
or exceljs, write user text as string cells and never build a cell formula from data.

## SEC-LEAK: log identifiers, show messages

```typescript
// Before
console.error('Save failed', error)
console.log('Response', data)

// After
console.error('Save failed:', error.type, error.details?.httpStatusCode)
```

The data engine throws a `FetchError`: `type` (`network`, `access`, `aborted`, `unknown`),
`message`, and `details`, which is the server's JSON error body. The HTTP status is under
`details` (`httpStatusCode`, `httpStatus`); there's no top-level `httpStatus`. This is the same
whether the app uses `useDataQuery`/`useDataMutation` or calls the data engine inside TanStack
Query (`useQuery`/`useMutation` `error` and `onError`). In classic apps, log `response.status`
(or `jqXHR.status`), not `responseText`.

Show a message, not the raw error:

```tsx
// Before
<pre>{JSON.stringify(error.details, null, 2)}</pre>

// After
<NoticeBox error title={i18n.t('Could not load audits')}>
    {i18n.t('Try again, or contact your administrator.')}
</NoticeBox>
```

If support needs the details, offer a "Copy details" button instead of rendering them.
Replace `fields: '*'` and `fields: ':all'` with the fields the code uses.

## SEC-HARDCODE: resolve at runtime

```typescript
// Before
const res = await fetch('https://play.dhis2.org/40/api/dataElements')

// After: the data engine resolves the current instance
const { de } = await engine.query({ de: { resource: 'dataElements' } })
```

Classic apps use relative paths (`../api/dataElements`). When a raw URL is needed (for
example a link to another DHIS2 app), build it from `useConfig().baseUrl`.

Move metadata UIDs, org unit levels, and country defaults into admin-configured settings in
the DataStore, with a setup screen that uses DHIS2 pickers, and show a clear message when the
configuration is missing. Read org unit levels from `organisationUnitLevels` instead of
assuming numbers. Make branding configurable, or default to neutral DHIS2 styling. External
service URLs belong in a Route, or in configuration with an empty default.

## SEC-EXT-ASSETS: bundle it

App Platform: install the library or font as a dependency (`pnpm add <pkg>`, or
`@fontsource/<font>`) and import it. Classic: copy the official release file into the app
(and record its version and source), then remove the `<script>`, `<link>`, or `@import` tag.

Map tiles and external images that can't be bundled: list each host in the App Hub
description and README, say what it receives (the user's IP address and the map area), and
let the admin change the tile URL or turn the basemap off in the app's settings.

## SEC-CSP: fix it in the app, document what must stay

The policy comes from dhis2-core PR #23753, which is not released yet: say that the fixes
prepare the app for it, and that nothing is broken on current versions.

Fix it in the app first:

- **Inline scripts**: move the code to a file in the app and load it with
  `<script src="...">`. For App Platform apps, put it in the React code instead of
  `public/index.html`. Analytics snippets usually also need an outside host (see below).
- **`on*` attributes and `javascript:` URLs**: attach listeners in code.

    ```js
    // Before: container.innerHTML = `<button onclick="remove('${id}')">Remove</button>`
    const button = document.createElement('button')
    button.textContent = i18n.t('Remove')
    button.addEventListener('click', () => remove(id))
    container.append(button)
    ```

- **`eval`, `new Function`, string timers**: replace them with plain code. For formulas or
  expressions users type, parse and evaluate them with a small parser of your own (or a
  maintained one with no open advisories) instead of compiling JavaScript; pass functions, not strings, to
  `setTimeout`. For libraries: precompile Handlebars or Ajv schemas at build time, use the
  runtime-only Vue build, and drop old `regenerator-runtime` by targeting modern browsers
  (`globalThis` instead of `Function("return this")()`).
- **Scripts, styles and fonts from CDNs**: bundle them (see SEC-EXT-ASSETS). Ship fonts as
  `woff2` files in the app, not as `data:` URLs.
- **Calls to other services**: go through a restricted DHIS2 Route (see SEC-EXT-FETCH), so
  `connect-src 'self'` is enough.

For a host the app really needs (map tiles, an external API the browser must call directly,
an identity provider), document the override in the README and App Hub description: the
host, the directive, the entrypoint, and why. An administrator with `F_SYSTEM_SETTING` adds
it with `PUT /api/security/csp/apps/<appKey>` (or in the App Management app):

```json
{
    "enabled": true,
    "entrypoints": {
        "app": {
            "enforced": {
                "add": {
                    "img-src": ["https://tile.openstreetmap.org"],
                    "connect-src": ["https://tile.openstreetmap.org"]
                }
            }
        },
        "plugin": {
            "enforced": {
                "add": {
                    "img-src": ["https://tile.openstreetmap.org"],
                    "connect-src": ["https://tile.openstreetmap.org"]
                }
            }
        }
    }
}
```

Use bare origins (`https://host[:port]`, no path); list each host instead of a wildcard. Add
`worker` only if the service worker fetches from that host itself. To try an override first,
put the same `add` under `reportOnlyDraft: { "enabled": true }` for the entrypoint: the
browser then reports, but doesn't block, and the reports are at
`GET /api/security/csp/apps/<appKey>/reports`.

Don't offer `'unsafe-inline'`, `'unsafe-eval'`, `data:` fonts, wildcards, or
`REPORT_ONLY_EXEMPT` as the fix: each weakens XSS protection for every user of the app, and
the admin UI flags them. Mention them only as an administrator's last resort for an app that
can't be changed.

## SEC-DEPS: upgrade and replace copied libraries

Upgrade the direct dependency to a fixed version. For a transitive dependency with no fixed
parent release, use `pnpm.overrides` (pnpm), `resolutions` (Yarn), or `overrides` (npm), then
reinstall and run the build and tests. Note any breaking-change risk in the report.

Pin the override to the fixed release in the same major version, so the parent still gets an
API it supports. For the `loader-utils` advisories that come with `@dhis2/ui` (through
`styled-jsx` 4):

```json
{
    "overrides": { "loader-utils": "^1.4.2" }
}
```

For pnpm, put the same map under `"pnpm": { "overrides": ... }` in `package.json`; for Yarn,
under `"resolutions"`. When the advisory comes from a DHIS2 package and no override works,
note the upstream package in the report rather than asking the developer to fork it.

For copied libraries: replace each with the official release of a fixed version (or an npm
dependency if the app has a build step), and keep a list of what was copied, from where, and
which version, for example in the README. Commit a lockfile when there is a `package.json`.

Remove dependencies that are never imported, keep one library per job, and remove
`--no-verify` from the build script (fix what the validation reports instead).

## SEC-BACKEND: basics

Report these as recommendations for the backend's maintainers; a full backend review is out of
scope.

- Load required secrets through one settings object that refuses to start when they are
  missing or too short.
- Reject invalid or expired tokens with 401; never fall back to anonymous.
- Restrict write and delete endpoints to the right role; rate-limit login.
- Turn off API docs in production; set request size and page size limits.
- Use `secrets` / `crypto.randomUUID` for ids and tokens.
- Don't print tokens or DHIS2 credentials; require secrets in compose files with no defaults,
  and don't publish the database port.
- Replace unmaintained or vulnerable auth libraries.

## SEC-LINKS: add rel

```tsx
<a href={url} target="_blank" rel="noreferrer">
    {i18n.t('Open documentation')}
</a>
```

For `window.open(url, '_blank', 'noopener,noreferrer')`.

## SEC-GLOBALS: keep names out of `window`

Load scripts as modules (`<script type="module">`), or wrap each script in an IIFE so its
top-level names stay local:

```js
;(() => {
    const performanceReport = () => {
        /* ... */
    }
    // ...
})()
```

Rename functions that clash with browser globals (`performance` → `showPerformance`).
