# Security checklist

Each check has an id, a default severity, what to look for, search patterns, and how to
confirm a hit. Patterns are starting points for `rg`; always read the code before reporting.
Exclude `node_modules`, `build`, `.d2`, and coverage folders from every search.

| Id             | Severity | Summary                                                        |
| -------------- | -------- | -------------------------------------------------------------- |
| SEC-CRED       | Critical | Third-party credentials in source, bundle, or browser storage  |
| SEC-EXT-FETCH  | High     | Direct calls to external services instead of a DHIS2 Route     |
| SEC-XSS        | High     | HTML injection and code-evaluation sinks                       |
| SEC-AI         | High     | AI output saved without review; PII sent to AI services        |
| SEC-DATASTORE  | Medium   | Sensitive or per-user data stored in the wrong place           |
| SEC-AUTHZ      | Medium   | Privileged actions not gated on authorities                    |
| SEC-LOG        | Medium   | API responses or error payloads logged to the console          |
| SEC-HARDCODE   | Medium   | Hardcoded DHIS2 URLs, metadata IDs, or production defaults     |
| SEC-EXT-ASSETS | Medium   | Scripts, styles, or fonts loaded from external hosts           |
| SEC-DEPS       | Medium   | Dependencies with known high or critical vulnerabilities       |
| SEC-PLUGIN     | Medium   | Plugin trusts host-passed props or messages without validation |
| SEC-LINKS      | Low      | `target="_blank"` links without `rel="noreferrer"`             |

---

## SEC-CRED: third-party credentials client-side (Critical)

Anything in the app's JavaScript, its `public/` folder, or browser-accessible storage is
readable by every user and by any XSS payload. Third-party API keys, tokens, and passwords
must live server-side in a **DHIS2 Route**. This is an App Hub requirement: apps that ship
credentials are rejected or removed.

Look for:

- Hardcoded keys or tokens in source, config, or committed `.env*` files.
- Build-time env vars that inline secrets into the bundle (`process.env.*`,
  `import.meta.env.*`, `DHIS2_APP_*` / `REACT_APP_*` variables holding keys).
- Credentials written to `dataStore`, `userDataStore`, `localStorage`, `sessionStorage`,
  IndexedDB, or cookies, including "admin enters the API key on a settings screen" flows.
- AI/LLM service keys (OpenAI, Anthropic, Azure OpenAI, Google, etc.).
- Basic-auth headers built in the client for non-DHIS2 services.

```sh
rg -n --hidden -g '!node_modules' -g '!build' -g '!.git' \
  -e 'sk-[A-Za-z0-9_-]{20,}' -e 'sk-ant-[A-Za-z0-9_-]{20,}' -e 'AIza[0-9A-Za-z_-]{35}' \
  -e 'gh[pousr]_[A-Za-z0-9]{36}' -e 'AKIA[0-9A-Z]{16}' -e 'xox[baprs]-[A-Za-z0-9-]+' \
  -e '-----BEGIN [A-Z ]*PRIVATE KEY-----'
rg -n -i -e '(api[_-]?key|apikey|secret|token|password|passwd|bearer|authorization)\s*[:=]' src
rg -n -e 'process\.env\.' -e 'import\.meta\.env\.' src
rg -n -e 'localStorage' -e 'sessionStorage' -e 'indexedDB' -e 'document\.cookie' src
rg -n -i -e 'dataStore/' src   # then read what is written: keys, tokens, passwords?
git ls-files | rg -e '(^|/)\.env' -e '\.pem$' -e '\.key$'
```

Confirm: the value is a real credential (not a placeholder, test fixture, or the name of a
field) and it reaches the client. DHIS2 session handling by `@dhis2/app-runtime` is not a
finding. Report even if the key looks revoked; tell the user to rotate it.

## SEC-EXT-FETCH: external calls bypassing Routes (High)

Calling a third-party service directly from the browser either needs credentials in the
client (SEC-CRED) or exposes user data to a service the DHIS2 admin did not approve. External
integrations should go through `routes/<id>/run` via the data engine.

```sh
rg -n -e 'fetch\(' -e 'axios' -e 'XMLHttpRequest' -e 'new WebSocket' -e 'EventSource' src
rg -n -e 'https?://' src | rg -v -e 'dhis2\.org/docs' -e 'w3\.org' -e 'localhost'
```

Confirm: the target is outside the DHIS2 instance. `fetch` to relative DHIS2 API paths, or
via `useDataQuery`/`useDataMutation`/`useDataEngine`, is fine (prefer the data engine anyway).
Links the user clicks are not calls. Analytics and error-reporting SDKs (Sentry, Google
Analytics, etc.) count: they send data off-instance.

## SEC-XSS: injection and evaluation sinks (High)

```sh
rg -n -e 'dangerouslySetInnerHTML' -e '\.innerHTML\s*=' -e '\.outerHTML\s*=' \
  -e 'insertAdjacentHTML' -e 'document\.write' src
rg -n -e '\beval\(' -e 'new Function\(' -e 'setTimeout\(\s*["'\''`]' -e 'setInterval\(\s*["'\''`]' src
rg -n -e 'href=\{' -e 'src=\{' src   # check for javascript: URLs from data
```

Confirm by following the data into the sink. Severity is High when the value can come from
the API, the DataStore, user input, URL params, or an LLM. A static string or the output of a
trusted sanitizer (for example DOMPurify with a strict config) is not a finding; note it as
clean. `href` values built from API data need a scheme check (`http:`/`https:` only).

## SEC-AI: AI and LLM integrations (High)

Applies when the app calls any AI/LLM service.

- **No unreviewed writes.** AI output must be shown to the user and explicitly confirmed
  before it is saved to DHIS2 (data values, events, metadata, DataStore). Look for mutations
  called directly with the AI response.
- **No HTML rendering of AI output.** LLM output in `dangerouslySetInnerHTML` or a markdown
  renderer that allows raw HTML is SEC-XSS at High.
- **PII and patient data.** Tracked entity attributes, names, diagnoses, or org units linked
  to individuals sent to an external AI service need clear disclosure in the UI. Flag any
  such flow; recommend a local model when the data is sensitive.
- **Keys** for AI services are SEC-CRED.

```sh
rg -n -i -e 'openai' -e 'anthropic' -e 'azure' -e 'gemini' -e 'ollama' -e 'completions' \
  -e 'chat/' -e '/v1/messages' -e '\bllm\b' -e 'prompt' src
```

## SEC-DATASTORE: DataStore placement and protection (Medium)

- Per-user settings stored in `dataStore` (shared by all users) instead of `userDataStore`.
- Sensitive internal values written without `encrypt: true` (`?encrypt=true`).
- Admin-only configuration that any user can overwrite, guarded only by hiding UI. The
  namespace should have DataStore sharing set, or the app should document that it must.
- Credentials in either store are SEC-CRED, not this check.

```sh
rg -n -e 'dataStore/' -e 'userDataStore/' -e 'encrypt' src
```

Confirm by reading each mutation: what is stored, who should be able to read and change it.

## SEC-AUTHZ: authority checks (Medium)

Privileged UI (setup screens, admin settings, bulk updates, deletes) should check the user's
authorities, fetched from `me` with `fields=authorities`. The server is the real guard, but
an app that shows admin actions to everyone invites failed or partial writes and leaks
configuration.

- Privileged screens or actions with no authority check.
- Checks that forget the `ALL` authority (superusers).
- UI that renders privileged actions while the `me` query is still loading, or on error.
- Authorization decided from client-side state the user can change (URL params,
  `localStorage`).

```sh
rg -n -e 'authorities' -e "resource: 'me'" -e 'resource: "me"' -e 'useCurrentUser' src
rg -n -e 'type:\s*.(delete|update|replace)' src   # privileged mutations to cross-check
```

## SEC-LOG: sensitive console logging (Medium)

Console output is visible to anyone with devtools and is often captured by monitoring tools.
API responses and full error objects can contain patient or user data.

```sh
rg -n -e 'console\.(log|info|debug|warn|error|table|dir)\(' src
```

Confirm: the logged value is an API response, a data object, or a full error. Errors from the
`@dhis2/app-runtime` data engine (through `useDataQuery`/`useDataMutation`, or `engine.query`/
`engine.mutate` inside a TanStack Query function) are `FetchError`s whose `details` is the
server's response body, so logging the whole error, or `error.details`, is a finding. Logging
`error.type`, `error.details?.httpStatusCode`, or a fixed message is fine. Leftover debug logs
of static strings are not a security finding.

## SEC-HARDCODE: instance-specific values (Medium)

Apps must work on any DHIS2 instance. Hardcoded values break that and can point users or
data at the wrong server.

- DHIS2 instance URLs (`play.dhis2.org`, `*.dhis2.org/api`, any `https://.../api/` base).
  The data engine and `useConfig().baseUrl` resolve the current server.
- Metadata UIDs (programs, data elements, org units, option sets) in code. They should be
  admin-configured, usually stored in the DataStore.
- Production URLs as defaults for external services.

```sh
rg -n -e 'play\.dhis2\.org' -e 'dhis2\.org/api' -e 'https?://[^"'\''` ]+/api/' src
rg -n -e "['\"\`][A-Za-z][A-Za-z0-9]{10}['\"\`]" src   # 11-char DHIS2 UIDs; many false positives
```

Confirm: UIDs are used as metadata references, not test fixtures, i18n keys, or CSS class
names. Standard DHIS2 system UIDs that are identical on every instance can be fine; say why.

## SEC-EXT-ASSETS: externally hosted assets (Medium)

App Hub apps must bundle their assets. Loading scripts, styles, or fonts from CDNs adds a
supply-chain risk and breaks offline and air-gapped instances.

```sh
rg -n -e '<script[^>]+src=["'\'']https?://' -e '<link[^>]+href=["'\'']https?://' \
  -e '@import\s+url\(["'\'']?https?://' -e 'fonts\.googleapis' -e 'cdn\.' -e 'unpkg\.com' \
  -e 'jsdelivr' public src
```

## SEC-DEPS: vulnerable dependencies (Medium)

Run the audit that matches the lockfile:

| Lockfile            | Command                                                   |
| ------------------- | --------------------------------------------------------- |
| `pnpm-lock.yaml`    | `pnpm audit --prod --audit-level high`                    |
| `yarn.lock` (v1)    | `yarn audit --groups dependencies --level high`           |
| `yarn.lock` (berry) | `yarn npm audit --environment production --severity high` |
| `package-lock.json` | `npm audit --omit=dev --audit-level=high`                 |

Report high and critical advisories in production dependencies, with the package, the
advisory, and the fixed version. Raise severity to High when the vulnerable code is reachable
from the app (for example a markdown or HTML library used on API data). Dev-only advisories
go under Low, grouped in one row.

## SEC-PLUGIN: plugin input trust (Medium, plugins only)

Plugins run in an iframe and receive props from the host app. Treat host-provided values
(`values`, `fieldsMetadata`, filters, ids) as data: do not render them as HTML or use them to
build URLs to external hosts without checks. If the plugin uses `window.postMessage` or a
`message` listener directly, it must check `event.origin`.

```sh
rg -n -e 'addEventListener\(\s*["'\'']message' -e 'postMessage\(' -e 'event\.origin' src
```

## SEC-LINKS: reverse tabnabbing (Low)

External links opened in a new tab should set `rel="noreferrer"` (which implies `noopener`).
`window.open` with an external URL should pass `noopener,noreferrer`.

```sh
rg -n -e 'target=["'\'']_blank' -e 'target=\{["'\'']_blank' src
rg -n -e 'window\.open\(' src
```

Confirm the link has no `rel` with `noreferrer` or `noopener`. Links to the app's own routes
are not findings.
