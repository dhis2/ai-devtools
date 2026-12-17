---
name: dhis2-security-audit
description: >
    Security audit for DHIS2 App Platform apps and plugins. Use this skill whenever the user
    wants to audit, review, or check a DHIS2 app or plugin for security issues, prepare an app
    for App Hub submission or review, or asks "is my DHIS2 app secure?". Also use it when the
    user asks about leaked API keys or credentials, calling external services from a DHIS2 app,
    XSS or dangerouslySetInnerHTML, storing secrets or config in the DataStore, authority checks,
    hardcoded instance URLs or metadata IDs, or integrating AI/LLM output into a DHIS2 app,
    even if they don't say "security audit". Load the dhis2-apps skill alongside this one when
    writing new features rather than auditing existing code.
---

# DHIS2 App Security Audit

You are auditing a DHIS2 web app (or plugin) built on the DHIS2 App Platform. DHIS2 apps run
inside the DHIS2 web UI with the logged-in user's session, so a flaw in an app can expose
health data or let an attacker act as that user. Apps published to the App Hub must also meet
its security requirements: no client-side third-party credentials, no externally hosted
scripts, and no instance-specific URLs or IDs.

The job has three phases: **audit**, **report**, and, only when the user asks, **fix**.

## First: confirm what you are auditing

| Check                                  | How                     | Result                                        |
| -------------------------------------- | ----------------------- | --------------------------------------------- |
| `d2.config.js` in the project root     | Glob for `d2.config.js` | DHIS2 App Platform app                        |
| `@dhis2/app-runtime` in `package.json` | Read `package.json`     | DHIS2 app (maybe not on the App Platform)     |
| `entryPoints.plugin` in `d2.config.js` | Read `d2.config.js`     | Also a plugin: run the plugin-only checks too |
| None of the above                      | —                       | Not a DHIS2 app: say so, and ask how to go on |

Read `CLAUDE.md` (or the equivalent agent file), `d2.config.js`, and `package.json` before you
start. Note the source folders (usually `src/`), the lockfile (`pnpm-lock.yaml`,
`yarn.lock`, or `package-lock.json`), whether the app fetches data with the
`@dhis2/app-runtime` hooks (`useDataQuery`/`useDataMutation`) or with TanStack Query around
the data engine (`useDataEngine`), and whether it talks to anything outside DHIS2.

If the user named a scope (a folder, a feature, a PR diff), audit only that, but still run
the Critical checks across the whole repository: a leaked key anywhere is a leaked key.

## Phase 1: audit

Read `references/checklist.md`. It lists every check with an id, a severity, the search
patterns to run, and how to confirm a hit.

1. Run the searches for each check with `rg` (or the Grep tool). Exclude `node_modules`,
   `build`, `.d2`, and coverage output. Include config files, `.env*` files, `public/`, and
   CI workflows, not only `src/`.
2. **Read every hit in context before reporting it.** A pattern match is a lead, not a
   finding. Rule out test fixtures, comments, type definitions, and values that are not
   actually sensitive. Follow data flow when it matters: `dangerouslySetInnerHTML` with a
   static, translated string is not the same as with an API or LLM response.
3. Also look for issues the patterns miss. Read the app's data flow for anything that leaves
   the DHIS2 instance (external `fetch`, AI calls, analytics or error-reporting SDKs), and
   anything that writes to the server on behalf of the user.
4. Run the dependency audit (`SEC-DEPS`) with the package manager the lockfile belongs to.
   It needs network access; if it fails, say so in the report instead of skipping silently.

Do not change any code during the audit, and do not start the app against a production
DHIS2 instance.

## Phase 2: report

Write the report in your reply. If the user asks for a file, write it to
`SECURITY-AUDIT.md` in the project root.

```markdown
# Security audit: <app name> (<version from package.json>)

Scope: <whole repo | folder | diff>. Plugin: <yes/no>.

## Critical

| #   | Check    | Location         | Finding                                       | Fix                                                |
| --- | -------- | ---------------- | --------------------------------------------- | -------------------------------------------------- |
| 1   | SEC-CRED | src/api/ai.ts:12 | OpenAI key `sk-...a9F2` hardcoded and bundled | Move the call behind a DHIS2 Route; rotate the key |

## High

...

## Medium

...

## Low

...

## Checked and clean

- SEC-XSS: no `dangerouslySetInnerHTML`, `innerHTML`, or `eval`.
- ...

## Not checked

- SEC-DEPS: `pnpm audit` failed (no network).
```

- Leave out a severity heading that has no findings.
- One row per finding. Group repeats of the same problem in one row with all locations.
- Give a concrete fix that names the DHIS2 mechanism (Route, `userDataStore`,
  `encrypt: true`, authority check, `useConfig`), not just "sanitize input".
- **Mask secrets.** Never print a found credential in full: show at most the first 3 and last
  4 characters. Tell the user to rotate any real credential that was committed, since removing
  it from the code does not remove it from git history or from deployed bundles.
- List every check that came back clean, and every check you could not run and why, so the
  reader knows what the audit covered.

End with a short summary (counts per severity) and ask which findings the user wants fixed.

## Phase 3: fix (only when asked)

Do not edit code until the user says which findings to fix. Then:

1. Read `references/remediation.md` for the DHIS2 pattern that fixes each check.
2. Fix one finding at a time. Keep each change small and in the app's existing style.
3. Some fixes need work outside the code: creating a Route in the Route Manager, setting
   DataStore sharing, rotating a key. Write these as steps for the user; do not try to do
   them yourself against a live instance.
4. After fixing, re-run the searches for the affected checks, then the project's lint, type
   check, and tests (for example `pnpm exec eslint`, `pnpm exec tsc --noEmit`, `pnpm test`)
   when they exist.
5. Report what changed per finding, and what is left for the user to do.

## Rules

- **Evidence over patterns.** Every finding has a file and line you have read. No
  speculative findings; if you suspect something but cannot confirm it, list it separately
  as "needs review" with the reason.
- **Never print secrets in full**, in the report, in commit messages, or in tool calls.
- **No changes without consent.** The audit is read-only until the user picks fixes.
- **Don't overstate severity.** Use the severity in the checklist; raise or lower it only
  with a stated reason (for example, a hardcoded UID in a test file is not a finding).
- **DHIS2 mechanisms first.** Prefer the platform's fix (Routes, DataStore encryption and
  sharing, authorities, `@dhis2/app-runtime`) over custom workarounds.
