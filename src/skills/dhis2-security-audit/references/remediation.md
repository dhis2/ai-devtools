# Remediation patterns

Fixes for each check in `checklist.md`, using DHIS2 platform mechanisms. Read the app's
existing code first and match its style (TypeScript or JavaScript, `useDataQuery` or a
TanStack Query wrapper, etc.). Before using a hook, check its signature in
`node_modules/@dhis2/app-runtime/`.

| Check          | Fix                                                                   |
| -------------- | --------------------------------------------------------------------- |
| SEC-CRED       | Move the call behind a DHIS2 Route; rotate the leaked credential      |
| SEC-EXT-FETCH  | Call `routes/<id>/run` through the data engine                        |
| SEC-XSS        | Render as text; sanitize only when HTML is truly needed               |
| SEC-AI         | Review-then-save flow; plain-text rendering; disclose data sharing    |
| SEC-DATASTORE  | `userDataStore` for per-user data; `encrypt: true`; namespace sharing |
| SEC-AUTHZ      | Fetch `me.authorities`, check with `ALL`, hide until loaded           |
| SEC-LOG        | Log status codes and messages, not payloads                           |
| SEC-HARDCODE   | Data engine / `useConfig`; admin-configured IDs in the DataStore      |
| SEC-EXT-ASSETS | Install the asset as a dependency and bundle it                       |
| SEC-DEPS       | Upgrade or override to the fixed version                              |
| SEC-PLUGIN     | Validate props; check `event.origin`                                  |
| SEC-LINKS      | Add `rel="noreferrer"`                                                |

---

## SEC-CRED and SEC-EXT-FETCH: use a DHIS2 Route

A Route is a server-side proxy built into DHIS2. The administrator stores the upstream URL
and credentials on the server (encrypted, not readable back through the API); the app calls
the route and never sees the credentials. Key rotation needs no app release.

**Steps for the user** (outside the code; write these in your report, don't do them):

1. Rotate the leaked credential with the third-party provider. Removing it from the code does
   not remove it from git history or from bundles already installed on instances.
2. Create a route in the Route Manager app or via the `routes` API: upstream URL, auth type
   (for example `http-basic`, `api-token`, or `oauth2-client-credentials`), and an
   `authorities` list for who may call it. Remote upstreams must be allowed in the server
   configuration (`dhis.conf`); check the Route docs for the instance's DHIS2 version.
3. Tell the app which route to use: a route code stored in the app's DataStore
   configuration, not a hardcoded UID.

**Code change:**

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

For a path below the upstream URL, append it after `run/` (for example
`routes/${routeId}/run/v1/lookup`); check that the route was created with wildcard paths
enabled. Remove the key from the code, from `.env*` files, and from any settings screen that
collected it. Add committed `.env` files to `.gitignore`.

## SEC-XSS: render as text

```tsx
// Before
<div dangerouslySetInnerHTML={{ __html: description }} />

// After: React escapes text content
<p>{description}</p>
```

If the content genuinely needs formatting (rich text from a trusted editor), sanitize with
DOMPurify before rendering and keep the allowed tags small. For markdown, use a renderer that
does not pass raw HTML through. Replace `eval`/`new Function` with explicit parsing (for
example `JSON.parse`). For URLs from data, allow only `http:` and `https:`:

```typescript
const isSafeUrl = (value: string) => {
    try {
        return ['http:', 'https:'].includes(new URL(value).protocol)
    } catch {
        return false
    }
}
```

## SEC-AI: review before saving

Show AI output for review and save only on an explicit user action. Render it as text.

```tsx
const [suggestion, setSuggestion] = useState<string | null>(null)

const handleGenerate = async () => {
    const result = await generateSuggestion(input) // through a Route, see SEC-CRED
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

When personal or patient data goes to an external AI service, add a visible notice in the UI
before sending (what is sent, to whom), document it in the README, and suggest a local model
for sensitive deployments.

## SEC-DATASTORE: right store, encrypted, shared correctly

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
existing create/update logic. For admin-only configuration, tell the user to set sharing on
the namespace (or its keys) so only admins can write it; the app-side authority check
(SEC-AUTHZ) is a convenience, not the guard.

## SEC-AUTHZ: check authorities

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
`isLoading` and on `error`.

Use the authority the feature actually needs (for example `F_SYSTEM_SETTING`, or the
authority the related server endpoint checks); find it in the `dhis2-core` source when
unsure. Deny on error and while loading.

## SEC-LOG: log identifiers, not payloads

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
Query (`useQuery`/`useMutation` `error` and `onError`).

Remove debug logging of responses. Show errors to the user with `useAlert` or a `NoticeBox`
instead of only logging them.

## SEC-HARDCODE: resolve at runtime

```typescript
// Before
const res = await fetch('https://play.dhis2.org/40/api/dataElements')

// After: the data engine resolves the current instance
const { de } = await engine.query({ de: { resource: 'dataElements' } })
```

When a raw URL is needed (for example a link to another DHIS2 app), build it from
`useConfig().baseUrl`. Move metadata UIDs into an admin-configured DataStore entry, with a
setup screen that uses DHIS2 pickers, and show a clear message when the configuration is
missing. External service URLs belong in a Route, or in configuration with an empty default.

## SEC-EXT-ASSETS: bundle it

Install the library or font as a dependency (`pnpm add <pkg>`, or `@fontsource/<font>`) and
import it, then remove the `<script>`, `<link>`, or `@import` tag.

## SEC-DEPS: upgrade

Upgrade the direct dependency to a fixed version. For a transitive dependency with no fixed
parent release, use `pnpm.overrides` (pnpm), `resolutions` (Yarn), or `overrides` (npm), then
reinstall and run the build and tests. Note any breaking-change risk in the report.

## SEC-PLUGIN: validate input

Treat host props as data: render them as text, validate shapes and formats you rely on, and
fall back safely when a value is missing. For raw message listeners:

```typescript
window.addEventListener('message', (event) => {
    if (event.origin !== window.location.origin) {
        return
    }
    // handle event.data
})
```

Prefer the props the App Platform passes over raw `postMessage`.

## SEC-LINKS: add rel

```tsx
<a href={url} target="_blank" rel="noreferrer">
    {i18n.t('Open documentation')}
</a>
```

For `window.open(url, '_blank', 'noopener,noreferrer')`.
