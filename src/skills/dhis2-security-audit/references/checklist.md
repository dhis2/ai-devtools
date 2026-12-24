# Security checklist

Each check has an id, a default severity, what to look for, search patterns, and how to
confirm a hit. Patterns are starting points for `rg`; always read the code before reporting.

**`$SRC`** in the patterns stands for the app's source locations, found in SKILL.md's first
step: for example `src` for an App Platform app, or `index.html js lib css` for a classic app.
Searches that use `.` cover the whole repository. Always exclude `node_modules`, `build`,
`.d2`, `.git`, and coverage folders (add `-g '!node_modules' -g '!build'` and so on when
searching `.`).

The **Applies to** column says which kinds of codebase a check runs on:

- **Any**: every codebase, including R/Shiny apps, standalone web apps, browser extensions,
  and companion backends. Adapt the patterns to the language.
- **DHIS2 web apps**: App Platform and classic (`manifest.webapp`) apps.
- **App Platform**, **Classic**, **Backends**: only those.

List checks that don't apply as "not applicable" in the report.

**Severity.** The table gives each check's default. Some checks say when to rate a case lower
(build-time-only dependencies, limits that come from DHIS2 itself, non-personal data); use
those, and state the reason in the finding. In review mode every High is "must fix before
approval", so a High needs to be something the developer can and must fix.

| Id                   | Severity      | Applies to     | Summary                                                                   |
| -------------------- | ------------- | -------------- | ------------------------------------------------------------------------- |
| SEC-SUPPLY-CHAIN     | Critical      | Any            | Malicious or disguised code, install scripts, odd sources, leaked history |
| SEC-CRED             | Critical      | Any            | Third-party credentials in source, bundle, storage, or plain files        |
| SEC-DHIS2-AUTH       | Critical/High | Any            | App collects or stores DHIS2 passwords, or opens DHIS2 to anonymous users |
| SEC-DATASTORE-ACCESS | High          | DHIS2 web apps | Who can write the app's DataStore namespace and keys                      |
| SEC-SETUP            | High          | Any            | Sharing and secrets on objects the app creates, routes, shipped metadata  |
| SEC-AUTHZ            | High/Medium   | Any            | What each role can do through the API, not only what the UI hides         |
| SEC-EXT-FETCH        | High/Medium   | Any            | Direct calls to external services instead of a restricted DHIS2 Route     |
| SEC-XSS              | High          | Any            | Untrusted values placed into HTML, attributes, or code                    |
| SEC-AI               | High/Medium   | Any            | Unreviewed AI writes, prompt injection, personal data sent to AI          |
| SEC-DATASTORE        | Medium        | DHIS2 web apps | Data stored in the wrong place, unencrypted, or copied to wider access    |
| SEC-INPUT            | Medium        | Any            | User- or URL-controlled strings turned into API query parameters          |
| SEC-CSV              | Medium/Low    | Any            | CSV or spreadsheet exports that let a cell run as a formula               |
| SEC-LEAK             | Medium        | Any            | API responses or errors logged, or raw errors shown in the UI             |
| SEC-HARDCODE         | Medium        | Any            | Hardcoded URLs, metadata IDs, country defaults, or branding               |
| SEC-EXT-ASSETS       | Medium/Low    | DHIS2 web apps | Scripts, styles, fonts, map tiles, or images loaded from external hosts   |
| SEC-CSP              | Medium/Low    | DHIS2 web apps | Code that the DHIS2 app Content-Security-Policy would block               |
| SEC-DEPS             | Medium        | Any            | Vulnerable, outdated, modified, or unexplained dependencies               |
| SEC-BACKEND          | Medium        | Backends       | Basic hygiene of a companion backend shipped with the app                 |
| SEC-LINKS            | Low           | Any            | `target="_blank"` links without `rel="noreferrer"`                        |
| SEC-GLOBALS          | Low           | Classic        | Top-level names in non-module scripts that replace browser globals        |

---

## SEC-SUPPLY-CHAIN: malicious code and supply chain (Critical)

Run this check **first**, before installing dependencies, building, or running anything in
the repository. Reviewed submissions have shipped files that looked like malware, including
in `d2.config.js` and in a file named as a font, and npm supply-chain attacks spread through
install scripts and compromised packages.

### What to look for

1. **Obfuscated or encoded code** in files that should be hand-written: `d2.config.js`,
   `manifest.webapp`, other config files, `$SRC`, `public/`, scripts. Very long lines,
   decode-and-run (`eval(atob(...))`, `Function(...)` on built strings), `String.fromCharCode`
   chains, long hex or base64 strings, `child_process`, `require` of computed paths.
2. **Disguised files**: a "font" or "image" whose content is text, JavaScript, or an executable.
3. **Install and lifecycle scripts** (`preinstall`, `install`, `postinstall`, `prepare`) in the
   app's `package.json` that download or run code, **and in dependencies**: npm lockfiles mark
   them with `"hasInstallScript": true`; older pnpm lockfiles with `requiresBuild: true`. Yarn
   lockfiles don't record it: say so under "Not checked" unless you can look the packages up.
4. **Lockfile sources**: every package should resolve from the public npm registry. Flag git
   URLs, direct tarball URLs, `file:`/`link:` paths, and other registries.
5. **Hidden Unicode**: bidirectional control characters (U+202A–U+202E, U+2066–U+2069) and
   zero-width characters (U+200B–U+200D, U+FEFF other than at the start of a file) in source.
   They can make code read differently from how it runs ("Trojan Source").
6. **Known indicators of compromise**: run the DHIS2 PolinRider scanner on the repository
   (single-folder mode, after verifying its checksum, with the user's OK; see
   `references/supply-chain-iocs.md`), plus any scanner or indicators the DHIS2 security team
   has published for a newer incident. Packages are checked against OSV in item 10. Any
   `[ HIT ]` is Critical and stops the audit. Never invent indicators.
7. **Unexpected payloads**: crypto wallet, mining, or blockchain explorer code or endpoints with
   no reason to be in a health information app; unexpected network endpoints in config or
   build files.
8. **Secrets in git history**, including deleted files and committed zips. A key removed from
   the latest commit is still leaked.
9. **Release zips** committed to the repository (or attached to the listing) that don't match
   the source.
10. **Compromised packages and code that runs on its own.** A hijacked package is published
    under its real name to the official registry, and its payload sits in `node_modules`, which
    the audit never reads; a planted task or config file runs as soon as someone opens or
    installs the repository. Check:
    - **Known-malicious versions:** every lockfile entry against [OSV](https://osv.dev), which
      includes the OpenSSF malicious-packages feed (ids starting `MAL-`), usually before
      `npm audit`. Any `MAL-` match is Critical.
    - **Very recent versions:** versions less than about 7 days old when they entered the
      lockfile. Most hijacked versions are removed within days. Check direct dependencies
      (production and dev: dev dependencies run on the developer's machine at install and
      build, which is what attacks like PolinRider go after) and any package with an install
      script (item 3), not every transitive package. A new `@dhis2/*` release is normal;
      confirm the version has a matching release or tag in the package's GitHub repository
      instead of trusting the name, since a hijacked `@dhis2` package would look the same.
      `needs review` (Medium), High with an install script.
    - **Code that runs without running the app:** a `folderOpen` task in `.vscode/tasks.json`
      and `.vscode/settings.json` pointing tools at repository files; devcontainer
      `postCreateCommand`/`initializeCommand`; committed git hooks (`.husky/`, `.githooks/`,
      `lefthook.yml`, `simple-git-hooks`, `core.hooksPath`); `.npmrc`/`.yarnrc.yml` registry
      overrides or `yarnPath`, a committed `.yarn/releases/*.cjs`, `.pnpmfile.cjs`; and config
      files tooling runs (`d2.config.js`, `*.config.*`, `.*rc.js`) that do more than export
      configuration (network calls, `eval`, `child_process`, file writes, reading secrets from
      the environment, long encoded strings). A hook that runs lint is fine; one that downloads,
      decodes, or runs anything else is Critical.
11. **Other branches and tags.** Code that isn't on the default branch is still in the
    repository, and the App Hub zip may be built from it. List every branch and tag, and for
    each one that has commits the default branch doesn't, run the item 1, 5 and 8 searches
    on what differs. The PolinRider scanner covers branches too, but this check runs even
    when the scanner can't.

### Searches

```sh
# 1, 7: obfuscation, decode-and-run, payloads
# very long lines, in hand-written files only (not copied libraries, docs, or translations)
rg -n --hidden -g '!node_modules' -g '!.git' -g '!*.lock' -g '!*-lock.*' -g '!pnpm-lock.yaml' \
  -g '!*.min.*' -g '!{lib,libs,vendor,third_party}/**' -g '!*.md' -g '!*.po' -g '!*.pot' \
  -g '!{i18n,locales,translations}/**' \
  --max-columns 300 --max-columns-preview -e '.{500,}' .
# encoded strings and decode-and-run, everywhere (malware is often appended to a library)
rg -n --hidden -g '!node_modules' -g '!.git' \
  -e 'eval\(\s*atob' -e '(eval|Function)\(.*fromCharCode' -e 'fromCharCode\(.*fromCharCode\(' \
  -e 'fromCharCode\.apply' -e 'child_process' -e '\\x[0-9a-f]{2}\\x[0-9a-f]{2}' \
  -e '[A-Za-z0-9+/]{200,}={0,2}' .
rg -n -i -g '!node_modules' -e 'wallet' -e 'blockchain' -e 'etherscan' -e 'web3' -e 'bitcoin' \
  -e 'monero' -e 'coinhive' -e 'crypto-?miner' .

# 2: disguised files
git ls-files | rg -i -e '\.(woff2?|ttf|otf|eot|png|jpe?g|gif|ico|svg)$' \
  | xargs -I{} file --mime-type {} | rg -v -e 'font/' -e 'image/' -e 'application/(vnd\.ms-fontobject|font)'
git ls-files -z | xargs -0 file --mime-type | rg -e 'executable' -e 'x-sharedlib' -e 'x-mach' -e 'x-dosexec'

# 3, 4: install scripts and lockfile sources
rg -n -e '"(pre|post)?install"\s*:' -e '"prepare"\s*:' package.json
rg -n -e '"hasInstallScript": true' package-lock.json
rg -n -e 'requiresBuild: true' pnpm-lock.yaml
rg -n -e '"resolved":' package-lock.json | rg -v 'https://registry\.npmjs\.org/'
rg -n -e 'tarball:' -e 'git\+' -e 'github\.com' -e 'file:' -e 'link:' pnpm-lock.yaml
rg -n -e '^\s+resolved ' yarn.lock | rg -v -e 'registry\.yarnpkg\.com' -e 'registry\.npmjs\.org'

# 5: hidden Unicode
rg -n --hidden -g '!node_modules' -g '!.git' -e '[\x{202A}-\x{202E}\x{2066}-\x{2069}\x{200B}-\x{200D}]' .
rg -n --hidden -g '!node_modules' -g '!.git' -e '.\x{FEFF}' .

# 8: secrets in history (use gitleaks if installed: `gitleaks detect --redact`)
git log -p --all | rg -n -e 'sk-[A-Za-z0-9_-]{20,}' -e 'AKIA[0-9A-Z]{16}' -e 'AIza[0-9A-Za-z_-]{35}' \
  -e '-----BEGIN [A-Z ]*PRIVATE KEY-----' -e '(?i)(api[_-]?key|secret|token|password)["'\'']?\s*[:=]\s*["'\''][A-Za-z0-9_+/=.-]{16,}["'\'']'
git log --all --diff-filter=D --name-only --format= | sort -u     # deleted files to look at
git log --all --name-only --format= -- '*.zip' | sort -u           # committed zips, past and present
# 10a: known-malicious versions (reads the lockfile only; install osv-scanner from
# github.com/google/osv-scanner releases, NOT `npm i osv-scanner`, which is someone else's placeholder)
osv-scanner --lockfile package-lock.json     # or pnpm-lock.yaml / yarn.lock
# 10b: versions that changed in recent lockfile commits, then publish times
git log -p -10 --format='commit %h %cs' -- package-lock.json pnpm-lock.yaml yarn.lock \
  | rg -B3 -e '^commit ' -e '^\+.*"version":' -e '^\+\s+/?[@a-z0-9._/-]+@[0-9]' -e '^\+"?[@a-z0-9._/-]+@'
# (-B3 shows the package path above each npm "version" line)
npm view <package> time --json               # publish date of each version; compare with the commit date
# 10a without OSV: npm audit also reports GitHub malware advisories ("Malware in <package>");
# run it without --omit=dev so dev dependencies are covered (reads the lockfile only)
npm audit --json | rg -i -e '"title": "Malware in'
# 10c: code that runs without running the app
rg -n -e 'runOn' -e 'folderOpen' .vscode/ 2>/dev/null
rg -n -e 'Command"\s*:' .devcontainer/ 2>/dev/null
git ls-files | rg -e '^\.husky/' -e '^\.githooks/' -e 'lefthook\.ya?ml$' -e '^\.pnpmfile\.cjs$' \
  -e '^\.npmrc$' -e '^\.yarnrc' -e '^\.yarn/releases/'
rg -n -e 'simple-git-hooks' -e 'core\.hooksPath' -e '"prepare"' package.json
rg -n -e 'registry' -e 'yarnPath' -e 'ignore-scripts' .npmrc .yarnrc.yml 2>/dev/null
rg -n -g '*.config.{js,cjs,mjs,ts}' -g '.*rc.{js,cjs}' -g 'd2.config.js' \
  -e 'fetch\(' -e 'https?://' -e 'require\(.(https?|child_process|net|dns)' -e 'child_process' \
  -e 'eval\(' -e 'Function\(' -e 'writeFile' -e 'process\.env' -e '[A-Za-z0-9+/]{120,}' .

# 11: other branches and tags (remote branches show as remotes/origin/<name>); run from the
# default branch, or set DEFAULT by hand
DEFAULT=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || git branch --show-current)
git branch -a; git tag
git log --oneline "$DEFAULT"..<ref>          # commits only on <ref>; empty means nothing to check
git diff --stat "$DEFAULT" <ref>
git diff "$DEFAULT" <ref> | rg -n -e '^\+.{500,}' -e 'eval\(\s*atob' -e 'child_process' \
  -e '[\x{202A}-\x{202E}\x{2066}-\x{2069}\x{200B}-\x{200D}]' -e 'sk-[A-Za-z0-9_-]{20,}' \
  -e '(?i)(api[_-]?key|secret|token|password)["'\'']?\s*[:=]\s*["'\''][A-Za-z0-9_+/=.-]{16,}["'\'']'
```

**Without `osv-scanner`** (item 10): query the OSV API for the packages instead
(`POST https://api.osv.dev/v1/querybatch` with
`{"queries":[{"package":{"name":"<name>","ecosystem":"npm"},"version":"<version>"}]}`). If
OSV can't be reached but the npm registry can, `npm audit` (or `pnpm audit`, `yarn npm
audit`) reports GitHub's malware advisories for npm packages ("Malware in <package>"); any
such hit is Critical. That covers fewer feeds than OSV, so say which one you used. With
neither, list the check under "Not checked". Don't skip it silently.

For each committed zip, past or present, list it without extracting into the repository:
`git show <commit>:<path> > "$SCRATCH/app.zip" && unzip -l "$SCRATCH/app.zip"`, then
`unzip -p` the text files through the SEC-CRED patterns.

**Release zip vs source (9).** For a classic app, unpack the zip into a scratch folder and
`diff -r` it against the repository's files; any file that differs or exists only in the zip
needs a reason. For an App Platform app, a built bundle can't be compared byte for byte; check
that the zip's `manifest.webapp`/`d2.config` version matches the source, and scan its
JavaScript with the patterns above.

### Confirm

Read every hit as text; never run or "decode by running" it. Minified vendor files with a clear
source (a copied library with its license header) belong to SEC-DEPS, not here, unless they
contain an encoded or decode-and-run hit. Dense but readable code (long lines of normal
names and logic) is not obfuscation; obfuscation means encoded strings, computed names, and
code that decodes and runs itself. `fromCharCode` on its own (turning a column number into a
letter, for example) is not a finding. In git history, a key name with a variable or
parameter as its value (`client_secret: E.secret`, `token` arguments) is not a secret; a
quoted value that looks like a key is. Hidden Unicode
inside translation files or emoji sequences can be legitimate; check where it sits.

When a hit is real: report it as Critical, say **do not install, build, run, or deploy this
repository**, skip every step that executes code (dependency audit, lint, tests, live checks),
and recommend escalating and contacting the submitter. Secrets found in history are Critical
under SEC-CRED: the owner must rotate them.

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
  IndexedDB, cookies, or extension storage (`chrome.storage`), including "admin enters the
  API key on a settings screen" flows.
- Credentials written to plain files by non-JS apps (R `saveRDS`/`.rds`, Python `pickle`,
  JSON/YAML config files).
- AI/LLM service keys (OpenAI, Anthropic, Azure OpenAI, Google, etc.).
- Basic-auth headers built in the client for non-DHIS2 services.
- Tokens in plain fields of DHIS2 objects the app creates (see SEC-SETUP).
- Secrets in git history or committed zips (found by SEC-SUPPLY-CHAIN).

```sh
rg -n --hidden -g '!node_modules' -g '!build' -g '!.git' \
  -e 'sk-[A-Za-z0-9_-]{20,}' -e 'sk-ant-[A-Za-z0-9_-]{20,}' -e 'AIza[0-9A-Za-z_-]{35}' \
  -e 'gh[pousr]_[A-Za-z0-9]{36}' -e 'AKIA[0-9A-Z]{16}' -e 'xox[baprs]-[A-Za-z0-9-]+' \
  -e '-----BEGIN [A-Z ]*PRIVATE KEY-----' .
rg -n -i -e '(api[_-]?key|apikey|secret|token|password|passwd|bearer|authorization)\s*[:=]' $SRC
rg -n -e 'process\.env\.' -e 'import\.meta\.env\.' $SRC
rg -n -e 'localStorage' -e 'sessionStorage' -e 'indexedDB' -e 'document\.cookie' \
  -e 'chrome\.storage' $SRC
rg -n -i -e 'dataStore/' $SRC   # then read what is written: keys, tokens, passwords?
rg -n -e 'saveRDS' -e 'pickle\.dump' -e 'write_json' .
git ls-files | rg -e '(^|/)\.env' -e '\.pem$' -e '\.key$' -e '\.rds$'
```

Confirm: the value is a real credential (not a placeholder, test fixture, or the name of a
field) and it reaches the client or a plain file. DHIS2 session handling by
`@dhis2/app-runtime`, or a classic app calling `../api/` with the session cookie, is not a
finding. Report even if the key looks revoked; tell the user to rotate it.

## SEC-DHIS2-AUTH: DHIS2 credentials and anonymous access (Critical/High)

A DHIS2 web app runs inside the user's DHIS2 session and never needs the user's password.
Apps that ask for it, or keep it, widen what an attacker can take.

- **Critical:** shared DHIS2 credentials (a service account) embedded in the app or a
  companion service so that people who are not logged in can read or write DHIS2 data, for
  example a public form that posts with a stored account. This bypasses DHIS2's access
  control entirely.
- **Critical:** DHIS2 passwords saved in plain text (a "save credentials" option writing to
  a file, `localStorage`, or the DataStore).
- **High:** the app collects a DHIS2 username and password itself (a custom login form, a
  "direct mode") instead of using the session, or builds `Authorization: Basic` headers for
  DHIS2.
- **High:** a password or token kept in global client state (Redux, Zustand, Recoil, React
  context, a global variable) where devtools and state-logging middleware can read it.

```sh
rg -n -e 'type=["'\'']password' -e 'type=\{["'\'']password' -e 'passwordInput' $SRC
rg -n -e 'btoa\(' -e 'Basic \$\{' -e "'Basic '" -e '"Basic "' -e 'api/auth' -e 'j_username' $SRC
rg -n -i -e 'password' -e 'credentials' $SRC | rg -i -e 'slice' -e 'store' -e 'atom' -e 'state' -e 'context' -e 'window\.'
rg -n -i -e 'username' -e 'password' -e 'personal.?access.?token' -g '*.R' -g '*.py' .
```

Confirm what the credentials are for and where they go. A password field that changes the
current user's own password through the DHIS2 API is not a finding. For code outside a DHIS2
web app that legitimately needs to sign in (R, scripts, extensions), the finding is about
storage and scope: no plain-text files, and prefer a DHIS2 personal access token with the
fewest authorities.

## SEC-DATASTORE-ACCESS: who can write the app's DataStore (High)

Apps keep settings, templates, translations, and saved text in the DataStore, then trust
what they read back. If other users can write those keys, they can change the app's behaviour
or plant content that runs in an admin's browser (see SEC-XSS).

- **Unreserved namespace.** An app reserves its namespace with `dataStoreNamespace` in
  `d2.config.js` (App Platform) or `activities.dhis.namespace` in `manifest.webapp` (classic).
  Without that, users who don't even have the app can read and write the namespace.
- **Reserved is not admin-only.** A reserved namespace is open to every user who can open
  the app (its `M_` app authority) and to app managers. Admin-only settings in that namespace
  are still writable by every app user, unless key sharing or a separate namespace restricts
  them (next two points).
- **Keys created without explicit sharing.** A new DataStore key gets public access
  `rw------` by default, so anyone who passes the namespace check can change or delete it.
  Look for whether the app restricts sharing after creating admin-only keys
  (`POST /api/sharing?type=dataStore&id=<key id>`, where the id comes from
  `GET /api/dataStore/<namespace>/<key>/metaData`).
- **Additional namespaces** (DHIS2 2.42+) declared with `additionalNamespaces` in
  `d2.config.js`, or under `activities.dhis` in `manifest.webapp`, are open only to users with
  the listed authorities. Check that those authorities fit the data. The server reads
  `authorities` (read and write) and `readOnlyAuthorities`. A `readAuthorities` or
  `writeAuthorities` entry in `d2.config.js` is not one of those names, so check the built
  manifest to see whether the restriction actually reaches the server (`needs review`).
- **Settings that control behaviour** (AI endpoint or model, templates, route ids, URLs,
  feature flags, user lists) writable by non-admins. Changing them can redirect data or
  disable checks.
- **Several namespaces.** Apps that read or write other namespaces (shared with another app,
  or a generic one like a "settings" namespace) need the same check for each.

```sh
rg -n -e 'dataStoreNamespace' -e 'additionalNamespaces' d2.config.js
rg -n -e '"namespace"' -e '"activities"' manifest.webapp
rg -n -o -e 'dataStore/[A-Za-z0-9_.-]+' $SRC | sort -u    # namespaces the app uses
rg -n -e 'sharing' -e 'publicAccess' -e 'metaData' $SRC | rg -i -e 'datastore' -e 'key' -e 'type=dataStore'
```

Confirm: the namespaces the app writes, whether each is reserved, and whether admin-only keys
get restricted sharing. High when settings that affect other users or that are rendered as
HTML are writable by everyone; Medium when only the app's own non-sensitive state is exposed.
Live checks (SKILL.md) can confirm with a user who doesn't have the app.

## SEC-SETUP: objects the app creates, routes, and shipped metadata (High; Critical for exposed secrets)

Many apps create DHIS2 objects during setup or on load (SQL views, event hooks, routes, user
groups, programs, data sets, scheduled jobs), or ship a metadata package to import. Those
objects outlive the app and are readable through the API, so their payloads matter.

First tell apart two kinds of object:

- **Objects the app creates for its own use**: routes, DataStore keys, event hooks, SQL
  views, user groups, jobs, and metadata packages it installs. Nobody chooses their sharing
  but the app, so the payload must set it explicitly. The points below apply to these.
- **Metadata the user authors through the app** (an authoring app that builds data sets,
  indicators, programs or forms on purpose, like the Maintenance app). DHIS2's default
  sharing is expected here. Check instead that the app lets the user set sharing (for
  example with the `SharingDialog` from `@dhis2/ui`, or a link to it) and doesn't quietly
  widen it (public write, or data write for everyone). Not exposing sharing at all is Low.
  Don't report the default sharing in the payload as a SEC-SETUP finding.

- **Over-permissive sharing in payloads.** `publicAccess: "rwrw----"` on SQL views or
  `"rw------"` on an event hook lets every logged-in user edit, delete, or trigger them. Expect
  `"--------"` (or `"r-------"` where read is needed) for public access, and write access
  through `userGroupAccesses` for an admin group found by `code`. Check the newer
  `sharing: { public, userGroups, users }` format too.
- **Routes.** A route (`POST /routes`) created with public read, or with no sharing at all, lets
  any user run it and use its stored credentials. Routes need explicit sharing limited to the
  app's users, and an `authorities` list where it fits. Credentials belong in the route's
  `auth`, not in `headers` or the URL.
- **Event hook secrets (Critical).** An event hook target with the token in
  `targets[].headers` (for example `Authorization: Bearer ...`) is returned in plain text by
  `GET /api/eventHooks`. Secrets in the webhook target's `auth` field are encrypted on the
  server and not returned by the API. The available types are `http-basic` and `api-token`
  (sent as `Authorization: ApiToken <token>`) since 2.40, and from 2.42 also `api-headers`,
  `api-query-params` and `oauth2-client-credentials`. A `Bearer` token needs `api-headers`.
- **Shipped or installed metadata.** Metadata packages in the repository (JSON with
  `programs`, `programStages`, `dataElements`, `dataSets`, `trackedEntityTypes`, `userGroups`,
  `userRoles`, …) and setup pages that import them. Check `publicAccess`/`sharing.public` on
  each object, data sharing on programs, stages, and data sets (who can read and write the
  data, not only the metadata), and user roles that grant more authorities than the app needs.
- **Hardcoded UIDs** for the objects it creates or depends on. Look them up by `code`, or get
  new ids from `system/id`.
- **Destructive or silent setup.** Deleting and recreating objects on every load, with no
  check for changes, and errors that are only logged: a failed create leaves the instance
  without the hook or view and nobody knows.
- **Event hook scope (High when broader than needed).** An event hook sends every event whose
  path starts with `source.path` to its targets. `source.path: 'metadata'` sends every
  metadata change on the instance (users, user roles, sharing, org units, …) off the server,
  and `fields` defaults to `*`, so whole objects go with it. Expect the narrowest path the
  app needs (`metadata.dataElement`, not `metadata`) and a `fields` list. Rate it High when
  the scope is wider than the app's stated purpose or the target isn't the app's own
  documented service; Medium when it is wider but goes to a documented service. Report it
  as its own finding, not only as a note on the hook's sharing or secrets.
- **Data leaving the instance.** For each event hook, route, job, or companion service, note
  what data goes out, to where (an `http://` target sends it unencrypted), and whether the UI
  and README say so.

```sh
rg -n -e 'publicAccess' -e 'userGroupAccesses' -e 'sharing' $SRC
rg -n -e 'eventHooks' -e 'sqlViews' -e "'routes'" -e '"routes"' -e 'routes/' \
  -e 'jobConfigurations' -e "resource: 'metadata'" -e 'resource: "metadata"' -e 'api/metadata' \
  -e 'userGroups' -e 'userRoles' $SRC
rg -n -e 'targets' -e 'headers' -e 'source:' -e "path: 'metadata" -e 'path: "metadata' $SRC
rg -l -g '*.json' -g '!node_modules' -g '!package*.json' \
  -e '"programs"' -e '"dataElements"' -e '"dataSets"' -e '"userRoles"' -e '"eventHooks"' -e '"routes"' .
rg -n -g '*.json' -g '!node_modules' -e '"publicAccess"' -e '"public":' .
```

Confirm by reading the payload the app sends (often a JSON constant merged at runtime) and the
code that sends it. For metadata packages, list each object type with its public and data
sharing in the report's access model.

## SEC-AUTHZ: what each role can do (High when the server doesn't enforce; Medium for UI gaps)

Hiding a button is not access control. The server decides, through authorities on endpoints
and sharing on metadata, data, DataStore keys, and routes. The question for this check is:
**what can each role do through the API?** Use the access model from SKILL.md.

- **Server-side gaps (High).** The UI hides an action, but the server allows it for users who
  shouldn't have it: open sharing on the objects or keys it writes (SEC-SETUP,
  SEC-DATASTORE-ACCESS), a route anyone can run, a metadata package that grants write to all.
- **UI gaps (Medium).** Privileged screens or actions with no authority check, including
  configuration pages any user can open; actions shown while the `me` query is loading or
  failed; checks that forget `ALL`; decisions based on state the user can change (URL params,
  `localStorage`).
- **Wrong logic.** Read the check branch by branch: one reviewed app returned `true` in exactly
  the cases that should deny, which enabled metadata rollback for users without the authority.
  Look for inverted conditions, default-allow fallthroughs, and string matching that lets one
  authority match another as a prefix (`startsWith`, unanchored regex).
- **No tests** for the authorization helper. Recommend tests for every branch, including `ALL`,
  a missing authority, and loading/error.

Destructive actions (delete, rollback, bulk update, metadata import) raise the severity.

**Limits that come from DHIS2 itself.** Some gaps can't be closed by the app: for example,
any user who can write a program's data can change its tracked entity attributes, and DHIS2
has no per-group restriction on attribute writes. Rate such a gap Medium instead of High when
all of these hold, and say so in the finding: the limit is in DHIS2, not in the app's own
sharing or code; the app documents it (README, `SECURITY.md`, or the App Hub description);
and the changes are kept in DHIS2's audit log. If the app could narrow it (sharing it
creates, an authority check on a write it makes), it stays High.

```sh
rg -n -e 'authorities' -e "resource: 'me'" -e 'resource: "me"' -e 'api/me' -e 'useCurrentUser' $SRC
rg -n -e 'type:\s*.(delete|update|replace)' -e 'engine\.(delete|post|put)' \
  -e "method:\s*['\"](POST|PUT|PATCH|DELETE)" $SRC   # writes to cross-check
rg -n -e 'startsWith\(' -e 'new RegExp\(' $SRC | rg -i 'auth'
```

## SEC-EXT-FETCH: external calls bypassing Routes (High/Medium)

Calling a third-party service directly from the browser either needs credentials in the
client (SEC-CRED) or exposes user data to a service the DHIS2 admin did not approve. External
integrations should go through `routes/<id>/run`, and the route itself must be restricted:
**a route is only the fix if its sharing limits who can run it** (see SEC-SETUP).

Severity depends on what the call sends:

- **High**: credentials, personal or patient data, or DHIS2 data that isn't public.
- **Medium**: only non-personal data, such as search terms sent to a public API. The user's
  IP address and the fact that they use the app still go to the third party.
- Either way it is a finding when the app's claims say nothing leaves the server (see the
  claims check in SKILL.md).

```sh
rg -n -e 'fetch\(' -e 'axios' -e 'XMLHttpRequest' -e '\$\.(ajax|get|post|getJSON)' \
  -e 'new WebSocket' -e 'EventSource' $SRC
rg -n -e 'https?://' $SRC | rg -v -e 'dhis2\.org/docs' -e 'w3\.org' -e 'localhost'
```

Confirm: the target is outside the DHIS2 instance. Requests to relative DHIS2 API paths (the
data engine, or `../api/` in a classic app) are fine. Links the user clicks are not calls.
Analytics and error-reporting SDKs (Sentry, Google Analytics, etc.) count: they send data
off-instance. Integrations that are present but unused (dead code, unused client libraries)
are a Low finding: remove them.

## SEC-XSS: untrusted values in HTML (High)

Look at **every interpolated value that ends up in HTML**, not only at known sinks. In apps
that build HTML with template strings, almost everything goes through `innerHTML`, so
searching for `innerHTML` alone gives no signal. The risk is in the values inside the string,
including attributes:

- Text: `` `<td>${name}</td>` ``
- Attributes: `` `value="${x}"` ``, `` `title="${x}"` ``, `` `data-id="${x}"` `` (a `"` in the
  value breaks out of the attribute)
- URLs: `` `href="${url}"` ``, `` `src="${url}"` `` (`javascript:` and `data:` URLs)
- CSS: `` `style="background:${color}"` `` (breaks out of the attribute or injects CSS)
- Event handlers: `` `onclick="select('${id}')"` `` (JavaScript context: escaping for HTML is
  not enough)

**Sinks:** `innerHTML`/`outerHTML` assignment, `insertAdjacentHTML`, `document.write`, jQuery
`.html()`, `.append()`/`.prepend()`/`.after()`/`.before()`/`.replaceWith()` with strings,
`$('<...>' + x)`, Handlebars/Mustache triple braces `{{{ }}}`, Vue `v-html`, Angular
`[innerHTML]`, React `dangerouslySetInnerHTML`, `eval`/`new Function`/string `setTimeout`.

**DHIS2 custom forms** are a stored sink with a wide reach. An app that writes a data set or
program stage custom form (`dataEntryForm.htmlCode`, `dataSets/<id>/form`, `programStages`
with a `dataEntryForm`) saves HTML that Data Entry or Capture renders, scripts included, for
every user who enters data for it. Custom forms are meant to hold HTML, so the HTML itself is
not the finding: check every value the app puts into it (data element and option names,
labels, descriptions, user input) and that each is escaped for its context. High, stored.

**Sources** to treat as untrusted: API data (names and descriptions are user-editable
metadata), **DataStore values** (settings, templates, translations, saved notes or AI text,
written by whoever can write the key: see SEC-DATASTORE-ACCESS; this is stored XSS against
whoever opens the page, often an admin), URL and hash params, user input, LLM output, plugin
props.

```sh
rg -n -e 'innerHTML' -e 'outerHTML' -e 'insertAdjacentHTML' -e 'document\.write' $SRC
rg -n -e '\.html\(' -e '\.(append|prepend|after|before|replaceWith)\(\s*[`'\''"]<' -e '\$\(\s*[`'\''"]<' $SRC
rg -n -e '\{\{\{' -e 'v-html' -e '\[innerHTML\]' -e 'dangerouslySetInnerHTML' $SRC
rg -n -e '<[a-zA-Z][^`]*\$\{' $SRC                                   # template strings that build HTML
rg -n -e '=\s*"\$\{' -e "=\s*'\\\$\{" -e 'style="[^"]*\$\{' -e 'on[a-z]+="[^"]*\$\{' $SRC   # attribute interpolation
rg -n -e '\beval\(' -e 'new Function\(' -e 'setTimeout\(\s*["'\''`]' -e 'setInterval\(\s*["'\''`]' $SRC
rg -n -e 'href=\{' -e 'src=\{' $SRC   # React: check for javascript: URLs from data
rg -n -e 'htmlCode' -e 'dataEntryForm' -e 'dataSets/[^ ]*/form' $SRC   # custom forms
```

**Many hits.** In apps that build HTML with template strings, the attribute and template
searches can return hundreds of lines. Don't list them one by one. Start from the sources:
find where the app reads DataStore values, metadata names and descriptions, URL parameters,
and user input, and follow those values to the HTML. Then group the remaining hits by how
they are escaped ("all 140 cells in `table.js` go through `esc()`, which escapes quotes") and
check each escaping helper once.

Confirm by following each value from its source into the HTML. A value passed through an
escape function suited to its context (HTML text, attribute, URL, CSS, JS) is not a finding;
check that the helper escapes `"` and `'`, not only `<` and `>`. A static or translated string
is not a finding. Severity is High for any untrusted source; note "stored" when the source is
the DataStore or metadata.

## SEC-AI: AI and LLM integrations (High)

Applies when the app calls any AI/LLM service, directly, through a Route, or through a
companion service.

- **No unreviewed writes.** AI output must be shown to the user and explicitly confirmed
  before it is saved to DHIS2 (data values, events, metadata, DataStore). This includes
  automatic writes such as auto-translation or summaries saved in the background, and agents or
  tool calls that can reach write APIs. High when the output is written to data or metadata,
  or to anything other users rely on. Medium when the write is a translation of text the
  user has already reviewed, and it is only ever rendered as text: the model can still get
  the translation wrong, but it can't add content the user didn't write.
- **Prompt injection.** Outside text placed in prompts (DataStore values, metadata names and
  descriptions, user input, documents, API data) can instruct the model. It matters most when
  model output drives actions (tool calls, API requests, writes) or is rendered as HTML.
- **No HTML rendering of AI output.** LLM output in `innerHTML`, `dangerouslySetInnerHTML`, or a
  markdown renderer that allows raw HTML is SEC-XSS at High.
- **Who controls where data goes.** AI settings (endpoint, model, provider, key reference)
  stored where other users can change them (SEC-DATASTORE-ACCESS) let someone redirect data to
  their own server.
- **Personal and patient data.** Tracked entity attributes, names, diagnoses, pregnancy
  status, or org units linked to individuals sent to an external AI service need clear
  disclosure in the UI before sending.
- **Data minimisation.** Prefer aggregates or summaries over records. Flag prompts built from
  whole API responses.
- **Provider transparency.** The UI and README should name the provider and where it is
  hosted, and say that calls run with the logged-in user's DHIS2 permissions. Offering a local
  model (for example Ollama) for sensitive data is a plus.
- **Keys** for AI services are SEC-CRED.

```sh
rg -n -i -e 'openai' -e 'anthropic' -e 'azure' -e 'gemini' -e 'ollama' -e 'completions' \
  -e 'chat/' -e '/v1/messages' -e '\bllm\b' -e 'prompt' -e 'translat' $SRC
```

## SEC-DATASTORE: DataStore placement and protection (Medium)

Who can write the namespace is SEC-DATASTORE-ACCESS. This check is about what goes where.

- Per-user settings stored in `dataStore` (shared by all users) instead of `userDataStore`.
- Sensitive internal values written without `encrypt: true` (`?encrypt=true`).
- **Copies that widen access.** Metadata or data copied into a DataStore namespace (a
  "backup", a cache, an export) that more users can read than could read the originals. High
  when it copies tracker or personal data.
- Credentials in either store are SEC-CRED, not this check.

```sh
rg -n -e 'dataStore/' -e 'userDataStore/' -e 'encrypt' $SRC
rg -n -i -e 'backup' -e 'snapshot' -e 'cache' $SRC | rg -i 'datastore'
```

Confirm by reading each write: what is stored, who should be able to read and change it.

## SEC-INPUT: query parameter injection (Medium)

Strings from the user, the URL, or a plugin's host props turned into API query parameters without an allowlist let a
user add parameters the app didn't intend (`paging=false`, `fields=*`, `rootJunction`,
`order`, other filters), and can reach resources or SQL view variables the UI wouldn't offer.

- Filter strings parsed back into a params object (`str.split('&')` then `params[key] = value`).
- URL or hash params used directly as resource names, ids, or SQL view `var` values.
- Free text put into `filter=` expressions or URLs without encoding.

Values passed in the data engine's `params` object (``params: { filter: `name:ilike:${q}` }``)
are URL-encoded by the engine, so they can't add parameters: not a finding. The check is about
values joined into the **resource path or a URL string** (`` resource: `programs/${id}` ``,
`` `../api/events?${query}` ``), and strings parsed back into a params object.

```sh
rg -n -e "split\(['\"]&['\"]\)" -e 'URLSearchParams' -e 'useSearchParams' -e 'useParams' \
  -e 'location\.(hash|search)' $SRC
rg -n -e 'params\[' -e 'var:' -e 'sqlViews/.*/data' -e 'api/.*\$\{' -e "api/.*' \+" $SRC
```

Confirm the value can be controlled by the user or URL and reaches the request unchecked.

## SEC-CSV: formula injection in exports (Medium/Low)

A CSV or spreadsheet cell that starts with `=`, `+`, `-`, `@`, a tab, or a carriage return
can run as a formula when the file is opened in Excel, LibreOffice or Google Sheets. Formulas
can pull data out (`=HYPERLINK(...)`, `=WEBSERVICE(...)`) or, with older settings, run
commands. DHIS2 exports often contain text other users wrote: org unit and data element
names, comments, tracked entity attributes, event data.

- Each text cell that starts with one of those characters needs a leading `'` (and the usual
  CSV quoting). Leave real numbers alone, including negative ones (`-5`, `-0.25`): check the
  type or match a number pattern, rather than skipping every cell that starts with `-`.
- Spreadsheet libraries (SheetJS `xlsx`, `exceljs`) are safe when user text is written as a
  string cell; they are a finding when the app writes cell formulas built from data.
- **Medium** when cells hold text other users can edit (metadata names, comments, data
  values, attributes); **Low** when the only text is the app's own or the user's own.

```sh
rg -n -e 'text/csv' -e 'text/tab-separated' -e '\.csv' -e '\.tsv' -e 'download=' -e 'new Blob\(' \
  -e 'unparse\(' -e 'json2csv' -e 'papaparse' -e 'xlsx' -e 'exceljs' -e 'sheet_to_csv' $SRC
rg -n -e '\.join\(\s*["'\''][,;\t]["'\'']\s*\)' $SRC   # rows built by joining cells
```

Confirm by following a text value from the API into the cell. A helper that prefixes the
characters above (or a library option that does it) is clean; check it doesn't skip `-` and
`@` or tabs.

## SEC-LEAK: logging and error exposure (Medium)

Console output is visible to anyone with devtools and is often captured by monitoring tools.
API responses and full error objects can contain patient or user data, and so can errors
rendered in the UI.

```sh
rg -n -e 'console\.(log|info|debug|warn|error|table|dir)\(' $SRC
rg -n -e 'JSON\.stringify\((error|err|e)\b' -e '<pre' -e 'error\.details' -e 'error\.response' \
  -e 'responseText' $SRC
rg -n -e "fields:\s*['\"]\*['\"]" -e "fields:\s*['\"]:all['\"]" -e 'fields=\*' -e 'fields=:all' \
  -e 'system/info' $SRC
```

Confirm: the logged value is an API response, a data object, or a full error. Errors from the
`@dhis2/app-runtime` data engine (through `useDataQuery`/`useDataMutation`, or `engine.query`/
`engine.mutate` inside a TanStack Query function) are `FetchError`s whose `details` is the
server's response body, so logging the whole error, or `error.details`, is a finding. Logging
`error.type`, `error.details?.httpStatusCode`, a status code, or a fixed message is fine.
Leftover debug logs of static strings are not a security finding.

Also flag:

- **Raw errors in the UI.** `JSON.stringify(error)`, `error.details`, or `responseText`
  rendered in a modal or `<pre>` shows response bodies and internal identifiers to every user.
  An external service's error shown on an admin configuration screen (for example the result
  of "test connection" for an AI provider) is not a finding: the admin needs it to fix the
  setup, and it holds no DHIS2 data. Rate it Low only if it can echo a secret, such as the
  key or request headers the app sent.
- **Over-fetching** (Low). `fields=*` or `:all`, especially on `system/info` or users, pulls
  data the app doesn't need into memory, logs, and caches.

## SEC-HARDCODE: instance-specific values (Medium)

Apps must work on any DHIS2 instance (an App Hub "generic" requirement). Hardcoded values break
that and can point users or data at the wrong server.

- DHIS2 instance URLs (`play.dhis2.org`, `*.dhis2.org/api`, any `https://.../api/` base).
  The data engine, `useConfig().baseUrl`, or relative `../api/` paths resolve the current
  server.
- Metadata UIDs (programs, data elements, org units, option sets) in code. They should be
  admin-configured, usually stored in the DataStore.
- One country's setup baked in: org unit hierarchies, facility lists, country defaults
  (language, calendar, currency, phone formats), and **fixed org unit levels** ("level 3 is
  district").
- Default branding (logos, names, colours of one organisation) that every installation shows.
- UIDs of server objects the app creates or relies on (routes, event hooks, SQL views): look
  them up by `code` instead.
- Production URLs as defaults for external services or companion APIs.

```sh
rg -n -e 'play\.dhis2\.org' -e 'dhis2\.org/api' -e 'https?://[^"'\''` ]+/api/' $SRC
rg -n -e "['\"\`][A-Za-z][A-Za-z0-9]{10}['\"\`]" $SRC   # 11-char DHIS2 UIDs; many false positives
rg -n -i -e 'level\s*[:=]\s*[0-9]' -e 'level=[0-9]' -e 'LEVEL_[0-9]' $SRC
```

Confirm: UIDs are used as metadata references, not test fixtures, i18n keys, or CSS class
names. Standard DHIS2 system UIDs that are identical on every instance can be fine; say why.

## SEC-EXT-ASSETS: externally hosted assets (Medium; Low for map tiles and images)

App Hub apps must bundle their assets. Loading scripts, styles, or fonts from CDNs adds a
supply-chain risk and breaks offline and air-gapped instances (Medium).

**Map tiles and other external images** (Low). Basemap tiles from OpenStreetMap, Esri, Carto,
Mapbox or Google, and images loaded from other hosts, can't always be bundled, but every
request sends the user's IP address and the map area they are looking at to that host. They
should be declared in the App Hub description and README, ideally with a way for the admin
to change or turn off the basemap. Undeclared, they are also a false "no external calls"
claim (see the claims check in SKILL.md).

```sh
rg -n -e '<script[^>]+src=["'\'']https?://' -e '<link[^>]+href=["'\'']https?://' \
  -e '@import\s+url\(["'\'']?https?://' -e 'fonts\.googleapis' -e 'cdn\.' -e 'unpkg\.com' \
  -e 'jsdelivr' -e 'cdnjs' $SRC public
rg -n -e '\{z\}/\{x\}/\{y\}' -e 'tileLayer' -e 'openstreetmap' -e 'arcgisonline' -e 'cartocdn' \
  -e 'mapbox' -e 'maps\.googleapis' -e 'TileLayer' -e '<img[^>]+src=["'\'']https?://' $SRC public
```

## SEC-CSP: code the DHIS2 app CSP would block (Medium/Low)

**Status.** This check follows dhis2-core PR #23753 ("centralize CSP handling"), which is not
merged or released yet. Today DHIS2 sends only `frame-ancestors`, so nothing below breaks on
current versions. Say so in the report, and if you have network access, check the PR or the
release notes for the version the app targets, since the policy may change before it ships.

With that change, every page of an installed app (the app, its plugin, its service worker,
and any other HTML file in it) gets this policy:

```text
default-src 'self'; style-src 'self' 'unsafe-inline'; child-src 'self' blob:;
img-src 'self' data: blob: https://apps.dhis2.org; connect-src 'self';
base-uri 'self'; form-action 'self'; object-src 'none';
```

On HTTPS instances `upgrade-insecure-requests` is added. `script-src`, `font-src`,
`frame-src`, `media-src` and `worker-src` are not listed, so they fall back to `'self'`
(frames and workers also allow `blob:`). An administrator can add sources per app and per
entrypoint (`app`, `plugin`, `worker`, or `*`), but only bare origins without a warning;
`'unsafe-inline'`, `'unsafe-eval'`, `'wasm-unsafe-eval'`, `data:`, `blob:`, `*`, `https:`,
`http://` origins and wildcard hosts need an extra confirmation and are flagged as unsafe in
the admin UI. Even DHIS2's own Maps and Reports apps need such overrides.

**What gets blocked:**

- Inline `<script>` blocks (no `src`), `on*=` attributes in HTML, template strings or
  `setAttribute('onclick', ...)`, and `javascript:` URLs. React's `onClick` props are fine.
- `eval`, `new Function`, `Function(...)()`, string arguments to `setTimeout` or
  `setInterval`, and libraries that compile code at runtime: `_.template`, Handlebars
  `compile`, Ajv without precompiled validators, the full Vue build, old `regenerator-runtime`
  (`Function("return this")`). WebAssembly needs `'wasm-unsafe-eval'`.
- Scripts, stylesheets, fonts (including `data:` fonts in `@font-face`), media and workers
  from other hosts. Inline `<style>` and `style` attributes are allowed.
- `fetch`, XHR, axios, WebSocket and EventSource to other hosts (see also SEC-EXT-FETCH).
- Images from other hosts, including map tiles (see SEC-EXT-ASSETS); `http://` resources.
- `<iframe src="https://...">` to other hosts, `<object>` and `<embed>`, forms that submit to
  another host, and `<base href>` to another host.

```sh
rg -n -U -P '<script(?![^>]*\bsrc=)[^>]*>\s*\S' -g '*.html' -g '*.htm' $SRC public .
rg -n -i -e '\son[a-z]+\s*=\s*["'\'']' -g '*.html' -g '*.htm' -g '*.js' $SRC public
rg -n -e "setAttribute\(['\"]on" -e 'javascript:' $SRC public
rg -n -e '\beval\(' -e 'new Function\(' -e '\bFunction\(' \
  -e 'set(Timeout|Interval)\(\s*["'\''`]' -e '_\.template\(' -e 'Handlebars\.compile' \
  -e 'WebAssembly\.' -e 'new Ajv' $SRC
rg -n -e 'src=["'\'']https?://' -e '<link[^>]+href=["'\'']https?://' \
  -e '@import\s+url\(["'\'']?https?://' -e '@font-face' -e 'url\(["'\'']?data:font' \
  -e 'action=["'\'']https?://' -e '<base\s' -e '<(object|embed)\b' $SRC public
rg -n -e 'new (WebSocket|EventSource|Worker|SharedWorker)\(\s*["'\''`]https?://' \
  -e 'wss?://' -e "['\"\`]http://" $SRC
```

Also reuse the hits from SEC-EXT-FETCH (absolute URLs in `fetch`, axios and XHR) and
SEC-EXT-ASSETS (CDNs, tiles, external images): each of those is blocked by this policy too.

**Built output.** Dependencies bring in `eval` and `new Function` that the source never shows.
In developer mode, once SEC-SUPPLY-CHAIN is clean, search an existing `build/` folder, or ask
before running the app's build:

```sh
rg -n -o -e '\beval\(' -e 'new Function\(' -e 'Function\("return this"\)' build | sort | uniq -c
```

In review mode, don't build: search a committed or released bundle if there is one, and
otherwise list the built-output search under "Not checked". Trace each hit to its package
(source maps or the surrounding code) before reporting it.

**Severity:**

- **Medium**: a feature would stop working and the fix belongs in the app (inline script,
  `eval`, a CDN script or font), or the app could only work if an administrator adds an unsafe
  source (`'unsafe-inline'` or `'unsafe-eval'` in `script-src`, `data:` fonts) or exempts it.
- **Low**: an external host the app really needs (map tiles, a documented external API, an
  identity provider) that an administrator can allow as a bare origin. It must be documented,
  with the override it needs.
- **Not a finding**: inline styles and styled-jsx, `data:` and `blob:` images, same-origin
  calls to the DHIS2 API, and calls through `routes/<id>/run`.

Group the findings by cause: one row per pattern (for example "inline scripts in
`index.html`") or per external host, not one row per line. For each host the app keeps, give
the directive and entrypoint it needs.

## SEC-DEPS: dependencies (Medium)

Only run commands here after SEC-SUPPLY-CHAIN is clean.

**With a lockfile**, run the audit that matches it. `audit` reads the lockfile and does not
install anything:

| Lockfile            | Command                                                   |
| ------------------- | --------------------------------------------------------- |
| `pnpm-lock.yaml`    | `pnpm audit --prod --audit-level high`                    |
| `yarn.lock` (v1)    | `yarn audit --groups dependencies --level high`           |
| `yarn.lock` (berry) | `yarn npm audit --environment production --severity high` |
| `package-lock.json` | `npm audit --omit=dev --audit-level=high`                 |

**Without a lockfile**, "no lockfile" is not a reason to skip the check:

- If the app has no dependencies at all (no `package.json` dependencies, no copied libraries),
  mark SEC-DEPS as clean. That is the best case.
- Otherwise find **copied (vendored) libraries**: `<script src>` tags in `index.html` and other
  HTML files, `lib/`, `vendor/`, `js/libs/` folders, and minified files with license headers.
  For each, identify the library and version (header comment, a `VERSION` constant, the file
  name). Compare the file with the official release when you can (download the same version's
  file from the project's release page or npm and compare checksums; a mismatch is
  SEC-SUPPLY-CHAIN). Check the version against advisories (OSV, GitHub advisories, the
  project's security page). Without network access, list each library and version under
  "Not checked".
- `package.json` without a lockfile: the installed versions are not pinned. Flag it (Low) and
  audit the declared ranges where possible.

```sh
rg -n -e '<script[^>]+src=' -g '*.html' .
git ls-files | rg -i -e '(^|/)(lib|libs|vendor|third[-_]?party)/' -e '\.min\.js$'
rg -n -m1 -e '@version' -e 'v[0-9]+\.[0-9]+\.[0-9]+' -e 'VERSION\s*=' $(git ls-files | rg '\.min\.js$')
```

**Group advisories by root cause.** An audit often reports dozens of advisories that all come
from one package deep in the tree. Find the path for each (`npm explain <pkg>`, `pnpm why
<pkg>`, `yarn why <pkg>`) and report **one row per root cause**: the vulnerable package and
version, the path that brings it in, the advisory ids, and the fix. Never list each advisory
as its own finding.

**Rate by where the code runs**, not by the advisory's own severity:

- **High**: the vulnerable code runs in the browser or on a server and is reachable from the
  app (for example an old jQuery used on API data).
- **Medium**: it runs in the browser or on a server but isn't reachable, or it only runs at
  build time and the developer can fix it with an override.
- **Low**: it only runs at build time (bundler loaders and plugins, Babel, CLIs, test tools)
  and there is no fix the developer can apply. Dev-only advisories go here too, in one row.

**Advisories that come with DHIS2's own packages.** Most App Platform apps get the same
advisories through `@dhis2/*` packages, and the developer didn't choose them. Say so in the
row, give the override if there is one, and point to the upstream package. A known example:
`@dhis2/ui` needs `styled-jsx` 4, which pins `loader-utils` 1.2.3. `npm audit` reports a
batch of Critical and High advisories for it (prototype pollution and ReDoS), but
`loader-utils` is only used by styled-jsx's webpack loader at build time, and 1.4.2 fixes
them. Rate it Medium, with the fix
`"overrides": { "loader-utils": "^1.4.2" }` (npm), `"pnpm": { "overrides": { ... } }`, or
`"resolutions"` (Yarn). Check versions with `npm explain` before reporting: newer releases may
already have moved on. In review mode these rows are "should fix", not "must fix".

Also, as Low:

- An unusually large dependency list for what the app does, duplicate libraries for the same
  job (`clsx` and `classnames`), and dependencies declared but never imported.
- Unmaintained packages in security-relevant roles (auth, crypto, sanitizing).
- `d2-app-scripts build --no-verify`, which skips the platform's build validation.

## SEC-BACKEND: companion backend hygiene (Medium; only when the repo includes one)

Some apps ship a backend (an API, a webhook receiver, a worker) next to the DHIS2 app. A full
backend review is out of scope for this skill; say so in the report. Check the basics, which
reviews have found missing:

- Required secrets (signing keys, DB passwords) fail fast at startup instead of defaulting to
  `None` or an empty string. A JWT key that can be `None` lets anyone forge tokens (Critical).
- Invalid or expired tokens are rejected with 401, not treated as an anonymous user.
- Write and delete endpoints restricted to the right role; login has rate limiting.
- API docs (Swagger/OpenAPI UI) off in production; request body and page size limits set.
- Secure randomness (`secrets`, `crypto.randomUUID`) for ids and tokens, not `random`.
- No tokens or passwords printed to stdout or CI logs; DHIS2 credentials it holds are not
  logged.
- Deployment files: no default DB passwords, no DB port published to the host.
- Known-vulnerable auth libraries (run the language's audit tool after SEC-SUPPLY-CHAIN is
  clean).

```sh
rg -n -e 'os\.getenv\(' -e 'process\.env\.' -e 'SECRET_KEY' -e 'JWT' -e 'jwt\.' .
rg -n -e 'docs_url' -e 'swagger' -e 'rate.?limit' -e 'import random' -e 'print\(' .
rg -n -g '*compose*.y*ml' -e 'PASSWORD' -e 'ports:' .
```

If the backend's source is not in the repository, list it under "Not checked" and say whether
it holds DHIS2 data or credentials.

## SEC-LINKS: reverse tabnabbing (Low)

External links opened in a new tab should set `rel="noreferrer"` (which implies `noopener`).
`window.open` with an external URL should pass `noopener,noreferrer`.

```sh
rg -n -e 'target=["'\'']_blank' -e 'target=\{["'\'']_blank' $SRC
rg -n -e 'window\.open\(' $SRC
```

Confirm the link has no `rel` with `noreferrer` or `noopener`. Links to the app's own routes
are not findings.

## SEC-GLOBALS: global name clashes in classic scripts (Low, classic apps)

In scripts loaded without `type="module"`, top-level `function` and `var` declarations become
properties of `window`. A top-level `function performance()` or `var status` replaces the
browser's own (one reviewed app replaced `window.performance`). Not a security issue in
itself, but it breaks libraries and is cheap to check.

```sh
rg -n -e '^(async\s+)?function\s+(performance|fetch|name|status|open|close|history|location|length|top|parent|self|event|print|alert|stop|find|focus|blur|crypto|origin|screen|navigator)\b' \
  -e '^var\s+(performance|fetch|name|status|open|close|history|location|length|top|parent|self|event|print|crypto|origin|screen|navigator)\b' $SRC
rg -n -e '<script(?![^>]*type=["'\'']module)' -P -g '*.html' .   # non-module scripts
```

Confirm the script is not a module and the name is at the top level.
