---
name: dhis2-security-audit
description: >
    Security audit for DHIS2 apps and plugins: App Platform apps, classic apps with a
    manifest.webapp, and other code that works with DHIS2. Use this skill whenever the user
    wants to audit, review, or check a DHIS2 app or plugin for security issues, review an App
    Hub submission, prepare an app for App Hub submission, or asks "is my DHIS2 app secure?".
    Also use it when the user asks about leaked API keys or credentials, supply-chain or
    malware checks, calling external services or routes from a DHIS2 app, XSS, who can write
    the app's DataStore, sharing on metadata or objects an app creates, authority checks,
    hardcoded instance URLs or metadata IDs, or integrating AI/LLM output into a DHIS2 app,
    even if they don't say "security audit". Load the dhis2-apps skill alongside this one when
    writing new features rather than auditing existing code.
---

# DHIS2 App Security Audit

You are auditing a DHIS2 web app (or plugin, or other code that works with DHIS2). DHIS2 apps
run inside the DHIS2 web UI with the logged-in user's session, so a flaw in an app can expose
health data or let an attacker act as that user. Apps published to the App Hub must also meet
its requirements: no client-side third-party credentials, no externally hosted scripts, and
nothing tied to one instance.

The job has three phases: **audit**, **report**, and, only in developer mode and when the user
asks, **fix**.

## First: what are you auditing, and for whom?

### Kind of codebase

| Check                                                                                    | Result                                                                               |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `d2.config.js`, or `@dhis2/app-runtime` in `package.json`                                | **App Platform app**                                                                 |
| `manifest.webapp` with an `activities.dhis` section                                      | **Classic DHIS2 app**: a DHIS2 web app; run the same checks                          |
| `entryPoints.plugin` in `d2.config.js`                                                   | Also a **plugin**: treat host props as untrusted input (SEC-XSS, SEC-INPUT)          |
| A backend folder (API, webhook receiver, worker)                                         | Also a **companion backend**: run SEC-BACKEND                                        |
| Other code that talks to DHIS2 (R/Shiny, standalone web app, browser extension, scripts) | Run the checks marked "Any"; list the others as not applicable                       |
| Only a built bundle, or no source at all                                                 | **Blocker**: say the audit needs the source; audit what is there and mark it partial |

Read `CLAUDE.md` (or the equivalent agent file), `d2.config.js` or `manifest.webapp`,
`package.json`, and the README before you start. Note:

- **Source locations** (`$SRC` in the checklist): `src/` for App Platform apps; for classic
  apps usually the root HTML files plus folders like `js/`, `lib/`, `css/`. Search those, not
  only `src/`.
- The lockfile, if any, and copied libraries.
- How the app talks to DHIS2: `@dhis2/app-runtime` hooks (`useDataQuery`/`useDataMutation`),
  TanStack Query around the data engine (`useDataEngine`), or (classic apps) `fetch`/jQuery
  calls to `../api/`.
- Whether it talks to anything outside DHIS2, stores settings in the DataStore, creates
  objects on the server, or ships a metadata package.

If the user named a scope (a folder, a feature, a PR diff), audit only that, but still run
the Critical checks across the whole repository: a leaked key anywhere is a leaked key.

### Mode

- **Review mode**: someone reviewing a submission (for example an App Hub reviewer) wants an
  audit and a report. No fixes. Frame findings as App Hub outcomes (see Phase 2).
- **Developer mode**: the app's developer wants to know what to fix before submitting, and may
  ask you to fix it.

Pick from the request: "review this submission", "App Hub review", or a repository that isn't
the user's own means review mode; working inside the user's own app means developer mode. If
it's unclear, ask.

## Phase 1: audit

Read `references/checklist.md`. It lists every check with an id, severity, what it applies to,
search patterns, and how to confirm a hit. Don't read `references/remediation.md` during the
audit: for the report's Fix column, read only the sections for checks that have findings.

**Short path for small apps.** If the first step found no DataStore use, no routes, no
objects created on the server, no metadata package, no AI, and no calls outside DHIS2, run
only SEC-SUPPLY-CHAIN, SEC-CRED, SEC-XSS, SEC-CSP, SEC-GLOBALS (classic apps) and SEC-DEPS, plus the
claims check. List the other checks as not applicable, with that reason. If any of those
checks turns up one of the things above after all, go back to the full list.

1. **SEC-SUPPLY-CHAIN first.** Until it is clean, **do not run anything from the repository**:
   no `install`, `build`, `start`, tests, or project scripts. Install scripts run code, and
   reviewed submissions have shipped malware. Reading files is always fine. If it finds
   something real, report it and skip every later step that executes code. If you can't
   download or run the PolinRider scanner (no network, or the user prefers not to), ask the
   user to run it on their own machine and paste the output
   (`references/supply-chain-iocs.md` has the commands). If OSV can't be reached, use the
   `npm audit` malware fallback in the checklist.
2. **Check the app's claims.** Collect what the README, App Hub description, `manifest.webapp`,
   and UI text say about the app's behaviour: "read-only", "no external calls", "data stays on
   your server", "only aggregates are sent to the AI", "works offline". Verify each against the
   code. A false claim is a finding at the severity of what it hides (an undisclosed external
   call with patient data is High). Claims about results ("figures match the Reporting Rate
   Summary", "totals are the same as in Data Visualizer") can't be confirmed from code: list
   them with the result `needs live check`, never as confirmed or left out.
3. **Run the remaining checks** with `rg` (or the Grep tool) over `$SRC`, plus config files,
   `.env*` files, `public/`, HTML files, metadata JSON, and CI workflows.
4. **Read every hit in context before reporting it.** A pattern match is a lead, not a
   finding. Rule out test fixtures, comments, type definitions, and values that are not
   actually sensitive. Follow data from source to sink: a template string with a static,
   translated value is not the same as one with a DataStore value another user wrote.
5. **Build the access model** when the app stores settings, creates objects or routes, or
   ships metadata. For each role (admin, app user, a user without the app), write down what
   they can read and write **through the API**: DataStore namespaces and keys, routes, objects
   the app creates, metadata and data in shipped packages. The UI doesn't matter here; the
   server's sharing and authorities do. This drives SEC-AUTHZ, SEC-DATASTORE-ACCESS, and
   SEC-SETUP.
6. **Look for what the patterns miss.** Trace anything that leaves the DHIS2 instance
   (external calls, AI, analytics, event hooks) and anything that writes to the server.
7. **Dependency audit** (`SEC-DEPS`), only after step 1 is clean. With a lockfile, run the
   matching `audit` command (it reads the lockfile, it doesn't install), and group what it
   reports by root cause. Without one, check copied libraries as the checklist describes. If a step needs network access and fails, say
   so under "Not checked".

Do not change any code during the audit.

### Optional: live checks on a test instance

Static checks are the default. If the user gives you a **test instance** (never production)
and accounts, you can confirm findings through the API:

- Use one account per role, plus one account **without access to the app**.
- Confirm reads: can each account read the app's DataStore keys, run its routes, read the
  objects it created and the data in its programs or data sets?
- Confirm writes only on throwaway keys or objects you create for the test, and delete them
  afterwards. Never change the app's real settings or data.
- Mark findings you confirmed this way as `confirmed live`.
- For SEC-CSP, the instance needs a DHIS2 build with the app CSP (see the checklist's status
  note). Open the app's screens, then read `GET /api/security/csp/apps/<appKey>/reports` and
  mark the findings that show up there as `confirmed live`.

Ask before starting, and say exactly which requests you will send.

## Phase 2: report

Write the report in your reply. If the user asks for a file, write it to
`SECURITY-AUDIT.md` in the project root.

```markdown
# Security audit: <app name> (<version>)

Kind: <App Platform | classic | other>. Plugin: <yes/no>. Mode: <review | developer>.
Scope: <whole repo | folder | diff>.

## Critical

| #   | Check    | Location         | Finding                                       | Confidence        | Fix                                                |
| --- | -------- | ---------------- | --------------------------------------------- | ----------------- | -------------------------------------------------- |
| 1   | SEC-CRED | src/api/ai.ts:12 | OpenAI key `sk-...a9F2` hardcoded and bundled | confirmed in code | Move the call behind a DHIS2 Route; rotate the key |

## High

...

## Medium

...

## Low

...

## Claims checked

| Claim                         | Source    | Result                                       |
| ----------------------------- | --------- | -------------------------------------------- |
| "No data leaves the server"   | README:14 | False: notes are sent to an external AI (#3) |
| "Matches the built-in report" | README:20 | Needs live check: compare on a test instance |

## Access model

| Role                 | DataStore `my-app` | Route `ai-proxy` | Created SQL views | Program data |
| -------------------- | ------------------ | ---------------- | ----------------- | ------------ |
| Admin                | read/write         | run              | read/write        | read/write   |
| App user             | read/write (!)     | run              | read              | read         |
| User without the app | read/write (!)     | run (!)          | read              | —            |

## Checked and clean

- SEC-XSS: all interpolated values go through `escapeHtml`, which escapes quotes.
- ...

## Not checked

- SEC-DEPS: no network access to check `lib/jquery-1.12.4.min.js` against advisories.
```

- **Confidence** per finding: `confirmed in code` (you read the code path end to end),
  `needs review` (likely, but depends on something you couldn't see, such as server
  configuration), or `confirmed live` (seen on a test instance).
- Leave out a severity heading that has no findings, and the claims and access model sections
  when they don't apply.
- One row per finding. Group repeats of the same problem in one row with all locations.
- Give a concrete fix that names the DHIS2 mechanism (restricted Route, reserved namespace,
  sharing, `userDataStore`, `encrypt: true`, authority check), not just "sanitize input".
- **Mask secrets.** Never print a found credential in full: show at most the first 3 and last
  4 characters. Tell the user to rotate any real credential that was committed, since removing
  it from the code does not remove it from git history, release zips, or deployed bundles.
- List every check that came back clean, and every check you could not run and why.

**Review mode:** end with an App Hub outcome and a short summary per finding:

- **Must fix before approval**: Critical and High findings, and anything breaking an App Hub
  requirement (credentials in the client, external assets, instance-specific values).
- **Should fix**: Medium findings.
- **Notes**: Low findings and suggestions.

Don't offer to change code; the reviewer passes the report on to the developer.

**Developer mode:** end with counts per severity and ask which findings the user wants fixed.

## Phase 3: fix (developer mode, only when asked)

Do not edit code until the user says which findings to fix. Then:

1. Read `references/remediation.md` for the DHIS2 pattern that fixes each check.
2. Fix one finding at a time. Keep each change small and in the app's existing style: data
   engine for App Platform apps, the app's own `fetch`/jQuery helpers for classic apps.
3. Some fixes need work outside the code: creating or restricting a Route, setting sharing on
   DataStore keys or metadata, reserving the namespace on an installed app, rotating a key,
   adding a CSP override for a host the app needs (write it into the README instead). Write these as steps for the user; do not do them yourself against a live instance.
4. After fixing, re-run the searches for the affected checks, then the project's lint, type
   check, and tests (for example `pnpm exec eslint`, `pnpm exec tsc --noEmit`, `pnpm test`)
   when they exist and SEC-SUPPLY-CHAIN was clean.
5. Report what changed per finding, and what is left for the user to do.

## Rules

- **Never run untrusted code.** Nothing from the repository runs until SEC-SUPPLY-CHAIN is
  clean, and never if it found something. The only outside script the audit runs is the
  checksum-verified DHIS2 PolinRider scanner, with the user's OK
  (`references/supply-chain-iocs.md`).
- **Evidence over patterns.** Every finding has a file and line you have read. If you suspect
  something but cannot confirm it, report it with confidence `needs review` and the reason.
- **The server is the boundary.** Judge access by what the API allows each role, not by what
  the UI shows.
- **Never print secrets in full**, in the report, in commit messages, or in tool calls.
- **No changes without consent.** The audit is read-only until the user picks fixes, and in
  review mode there is no fix phase.
- **No production instances.** Live checks only on a test instance the user provides.
- **Don't overstate severity.** Use the severity in the checklist; raise or lower it only
  with a stated reason (for example, a hardcoded UID in a test file is not a finding).
- **DHIS2 mechanisms first.** Prefer the platform's fix (Routes, namespace reservation,
  sharing, DataStore encryption, authorities, `@dhis2/app-runtime`) over custom workarounds.
