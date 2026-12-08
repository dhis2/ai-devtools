# Bumping DHIS2 Platform Libraries

This is the recipe for updating an app's `@dhis2/ui`, `@dhis2/app-runtime`, and `@dhis2/d2-i18n`
dependencies (Step 1), plus the shared `@dhis2/config-*` tooling packages and the React type
definitions (Step 2). This is independent of the pnpm, style-configs,
and CI migrations (`references/pnpm-migration.md`, `references/style-configs-migration.md`,
`references/ci-migration.md`) — an app can need any combination, in any order.

---

## Step 1: Bump `@dhis2/ui`, `@dhis2/app-runtime`, and `@dhis2/d2-i18n`

Check each one independently; they don't necessarily move majors at the same time:

```bash
node -e "
const p = require('./package.json')
for (const n of ['@dhis2/ui', '@dhis2/app-runtime', '@dhis2/d2-i18n'])
    console.log(n, p.dependencies?.[n] ?? p.devDependencies?.[n] ?? '(not present)')
"
npm view @dhis2/ui dist-tags
npm view @dhis2/app-runtime dist-tags
npm view @dhis2/d2-i18n dist-tags
```

**Check for libraries the app imports but doesn't declare.** pnpm's `publicHoistPattern`
(and yarn 1's flat hoisting) can make an undeclared import resolve anyway. Older
`create-app` scaffolds, for example, import `@dhis2/d2-i18n` without listing it. Declare it
at `latest` so the app doesn't depend on hoisting:

```bash
for n in @dhis2/ui @dhis2/app-runtime @dhis2/d2-i18n; do
    grep -rqE "from '$n'|require\('$n'\)" src \
        && ! node -e "const p=require('./package.json'); process.exit(p.dependencies?.['$n'] || p.devDependencies?.['$n'] ? 0 : 1)" \
        && echo "$n is imported but not declared"
done
```

For each library that's present, compare its current major against `latest`'s major:

- **Same major → just bump to `latest`.** This is the common case and needs no further
  decision — update `package.json` (keep whatever range style — `^`, `~`, exact — the app
  already uses) and move on.
- **Different major → this is a breaking bump, don't take it silently.** Ask the user which
  they want:
    - **Latest non-breaking** (the safer default if you can't ask — e.g. running
      unattended): stay within the app's current major.
        ```bash
        npm view @dhis2/ui@<current-major> version   # e.g. npm view @dhis2/ui@9 version
        ```
    - **Latest overall**: take the major bump. This needs real verification, not just an
      install — expect to fix actual breaking changes, not just lint noise. Check that
      library's changelog/migration guide for the specific major(s) being crossed before
      starting, and budget real time for it; don't bundle this silently into what's
      otherwise a low-risk PR.
      If you can't ask (no interactive user available) and choose the non-breaking default,
      say so explicitly in the summary — don't just skip the library without mentioning that a
      newer major exists.

Whichever path for whichever library, finish with:

```bash
pnpm install
pnpm lint      # tsc/eslint will flag any prop, export, or i18n API that actually changed
```

If a same-major bump breaks anything, that's a signal the release wasn't as non-breaking as
its version number implied — check that library's changelog for the affected
component/export before working around it, don't just silence the error. If a cross-major
bump breaks something, that's expected — fix it for real using the migration guide, don't
revert to avoid the work unless the user explicitly wants to defer it.

## Step 2: Bump the shared tooling configs and React types

**`@dhis2/config-*`.** Bump whichever of `@dhis2/config-eslint`, `config-prettier`,
`config-stylelint`, `config-lslint` and `config-commitlint` the app already has. They're
released together from the same `style-configs` repo, so one lookup covers them all:

```bash
npm view @dhis2/config-eslint dist-tags
```

They're still `0.x`, so a minor bump can change rules. After bumping, run `pnpm lint`. Fix
anything new it reports with `pnpm format`/`eslint --fix` where that's safe, and mention any
rule changes in the summary. Don't add a config package for a tool the app doesn't use.

**React types.** Check that `@types/react` and `@types/react-dom` have the same major as
`react`. Older `create-app` scaffolds pinned `^19` types next to React 18, which lets
TypeScript accept React 19-only APIs that fail at runtime. Pin the types to the app's React
major:

```bash
npm view @types/react@18 version
npm view @types/react-dom@18 version
```

Finish with `pnpm install` and `pnpm lint`, as in Step 1.

## Calendar libraries: `@dhis2/multi-calendar-dates` and `@js-temporal/polyfill`

Not part of this skill. If the app depends on `@dhis2/multi-calendar-dates` or imports
`@js-temporal/polyfill` directly, upgrading them is a separate, behavioural migration
(`multi-calendar-dates` `3.x` is a real breaking change) — use the
`multi-calendar-dates-upgrade` skill for it. It needs `@dhis2/ui` `10.19.3`+ to end up with a
single `multi-calendar-dates` `3.x` and `@js-temporal/polyfill@0.5.1`, so if this step bumped
`@dhis2/ui` past that, mention in the summary that the calendar upgrade is now unblocked.

## Troubleshooting

| Symptom                                                                        | Fix                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@dhis2/ui`/`app-runtime`/`d2-i18n` bump surfaces new TypeScript/ESLint errors | If it was a same-major bump, the release wasn't purely non-breaking for a prop/export the app uses — check that library's changelog entry rather than suppressing the error, and consider pinning back a version if it's a real regression. If it was a deliberate cross-major bump, this is expected — fix it using the migration guide. |
