# ai-devtools

AI development tools for the DHIS2 ecosystem — published as standalone npm packages from this monorepo.

For guidance on using AI agents to build DHIS2 applications, see the [AI-assisted App Development guide](https://developers.dhis2.org/docs/guides/ai-development) on the DHIS2 Developer Portal.

## Install skills

> **Attribution** — `@dhis2/skill-dhis2-apps` is based on [dhis2-app-skills](https://github.com/devotta-labs/dhis2-app-skills) by [Eirik Haugstulen](https://github.com/eirikur-haugstulen) at [Devotta Labs](https://github.com/devotta-labs).

Available skills:

- `dhis2-apps` — build custom DHIS2 web applications with the DHIS2 App Platform
- `discourse` — search, read and draft posts on the [DHIS2 Community of Practice](https://community.dhis2.org) via the Discourse MCP server

```sh
# All skills (interactive prompt to select)
npx skills add dhis2/ai-devtools

# A specific skill by name
npx skills add dhis2/ai-devtools --skill dhis2-apps
npx skills add dhis2/ai-devtools --skill discourse

# A specific skill by path
npx skills add https://github.com/dhis2/ai-devtools/tree/main/src/skills/dhis2-apps
```

## `@dhis2/skill-dhis2-apps`

An AI skill for building production-quality custom DHIS2 web applications. It guides an AI agent through the full development lifecycle — scaffolding, data fetching, UI, testing, and App Hub compliance — using the DHIS2 App Platform, `@dhis2/ui`, and the DHIS2 Web API.

The skill reads `@dhis2/api-types` OpenAPI specs and platform library source directly from `node_modules` before writing any code, so it never guesses at API shapes or component props. It cross-checks endpoints across bundled version specs (v40–v43) and surfaces differences to the developer before implementation.

### How it works

```mermaid
flowchart TD
    U([User request]) --> S[SKILL.md]

    S --> Q{New or existing\nproject?}

    Q -->|Neither d2.config.js\nnor app-runtime found| BOOT[bootstrapping.md]
    Q -->|Existing project| RT[Routing table]

    BOOT --> RT

    RT --> RUN[running-your-app.md]
    RT --> DF[data-fetching.md]
    RT --> UI[ui-patterns.md]
    RT --> RO[routing.md]
    RT --> TY[types.md]
    RT --> TE[testing.md]

    DF -->|version differences\nacross DHIS2 releases| TY

    UI --> UIF[ui-patterns/forms.md]
    UI --> UIT[ui-patterns/tables.md]
    UI --> UIS[ui-patterns/sidebar.md]
    UI --> UIW[ui-patterns/widget.md]
    UI --> UID[ui-patterns/dashboards.md]

    RO --> UIS
    UIW --> UID

    S --> RULES["Rules (always active)\n─────────────────────\nReact 18 only · @dhis2/ui only\nRead source before writing code\ni18n via @dhis2/d2-i18n · displayName\nCSS Modules + design tokens\nVerify after each turn"]
```

### Install

```sh
npx skills add dhis2/ai-devtools --skill dhis2-apps
```

## `@dhis2/skill-modernise-apps`

An AI skill for bringing an existing DHIS2 app's tooling up to date. It covers six things an
app can need any combination of, or none:

- **Yarn → pnpm.** Bumps `@dhis2/cli-app-scripts` to a pnpm-capable version, adds a
  `pnpm-workspace.yaml` with the hoist patterns `@dhis2/app-shell` needs, converts the
  lockfile, fixes the phantom-dependency imports that Yarn 1's flat hoisting used to paper
  over, and updates git hooks and CI to call `pnpm` instead of `yarn`.
- **`@dhis2/cli-style` → shared configs.** Replaces the `d2-style` CLI with the shared
  `@dhis2/config-eslint`/`@dhis2/config-prettier`/`@dhis2/config-stylelint`/`@dhis2/config-lslint`/`@dhis2/config-commitlint`
  packages (whichever tools the app already had configured) and migrates git hooks from the
  old `.hooks/` + `d2-style` setup to native `husky`/`lint-staged` — the same setup a
  freshly scaffolded app already uses by default.
- **Platform library bumps.** Updates `@dhis2/ui`, `@dhis2/app-runtime`, and
  `@dhis2/d2-i18n` — non-breaking (current major) by default for each, with an explicit
  choice offered whenever `latest` would cross a major version. Upgrading
  `@dhis2/multi-calendar-dates`/`@js-temporal/polyfill` is left to the separate
  `calendar-upgrade` skill.
- **README refresh.** A pnpm badge alongside existing badges, an app description pulled from
  the App Hub when the app is published there, and the scaffold's verbose "Available
  Scripts" section collapsed into a concise "Get Started".
- **CI modernisation.** Replaces bespoke GitHub Actions workflows with the shared
  `dhis2/workflows-platform` reusable workflows wherever one exists, and bumps outdated
  action versions and the Node version in whatever stays custom.
- **App Hub continuous delivery.** Wires the app to `dhis2/workflows-platform`'s shared
  `release.yml` workflow so releases publish to apps.dhis2.org automatically on every
  conventional-commit push, instead of the manual version-bump-and-draft-release flow —
  offered when it's missing rather than added unprompted, since it needs an App Hub app ID
  and API key from the user.

Each task ends with an install/build/lint pass to catch anything the change broke, plus an
optional sanity check that starts the app against a real DHIS2 server and confirms the UI
still renders after logging in.

### Install

```sh
npx skills add dhis2/ai-devtools --skill modernise-apps
```

## `@dhis2/skill-calendar-upgrade`

An AI skill for moving an existing DHIS2 app onto `@dhis2/multi-calendar-dates` `3.x` and
`@js-temporal/polyfill` `0.5.1`. `3.x` removed Temporal types from the library's public API,
so this is treated as a behavioural migration rather than a routine bump:

- **Library bump.** A before/after regression snapshot test of every direct import
  (`getNowInCalendar`, the period helpers, `useDatePicker`) across the `gregory`,
  `ethiopian` and `nepali` calendars, captured before bumping and re-run unmodified after.
- **Helper migration.** Replaces the app's own calendar date formatting and arithmetic with
  the library's `formatCalendarDate`, `addToCalendarDate` and `getDaysInMonth`.
- **Direct polyfill upgrade.** Moves apps that import `@js-temporal/polyfill` from `0.4.3` to
  `0.5.1`, with snapshot tests and a revertable patch for CLDR 48's Ethiopic era codes.
- **Bundle check.** Lists the Temporal copies that end up in the production build from its
  source maps, and works to get them down to one.

### Install

```sh
npx skills add dhis2/ai-devtools --skill calendar-upgrade
```

## `@dhis2/skill-dhis2-security-audit`

An AI skill for auditing a DHIS2 app or plugin for security problems and App Hub security
compliance. It works on App Platform apps, classic apps with a `manifest.webapp`, and other
code that works with DHIS2.

- **Supply chain first.** Obfuscated or disguised code, install scripts, lockfile sources,
  hidden Unicode, known indicators of compromise, secrets in git history and release zips. It
  never installs, builds, or runs the repository until this check is clean.
- **Access.** Who can write the app's DataStore, sharing on routes, on objects the app creates,
  and on metadata it ships, and what each role can do through the API rather than only what the
  UI hides.
- **Code.** Third-party and DHIS2 credentials, external calls, XSS including attribute and
  stored (DataStore) injection, AI integrations, logging and error exposure, hardcoded instance
  values, external assets, and dependencies, including copied libraries.
- **Claims.** It checks what the README and listing say ("read-only", "no external calls")
  against the code.

Every pattern match is confirmed by reading the code before it is reported. The report groups
findings by severity, with file and line, a confidence level, and the DHIS2 fix, and masks any
secrets. In **review mode** (for App Hub reviewers) it reports only, with an App Hub outcome;
in **developer mode** it changes code only for the findings the user picks.

### Install

```sh
npx skills add dhis2/ai-devtools --skill dhis2-security-audit
```

---

## Contributing

```sh
pnpm install        # install dependencies
pnpm lint           # check formatting
pnpm changeset      # record a changeset before opening a PR
```

See [CLAUDE.md](./CLAUDE.md) for repo structure and release flow details.

### Testing a skill locally, on another project

`npx skills add` accepts a local filesystem path, not just a GitHub org — no need to push
your changes anywhere first:

```sh
cd /path/to/some-other-project
npx skills add /path/to/ai-devtools --skill modernise-apps -y
```

This copies the skill into that project's `.agents/skills/<name>/` (with a `.claude/skills/`
symlink for Claude Code to discover it) and records the source path in `skills-lock.json`.
It's a one-time snapshot, not a live link — re-run the same command (or `npx skills update`)
after editing the skill to pick up changes. Add `-g`/`--global` instead to install it for
every local project under this machine's Claude Code profile, rather than just one.

Once installed, open a Claude Code session in that project and either describe a matching
task naturally (the skill's description should trigger it) or invoke it explicitly with
`/<skill-name>`.

For fast iteration while actively editing a skill, skip installing entirely and just point a
session at the file directly — always reflects your latest edits, but doesn't exercise
auto-triggering: _"Read and follow `/path/to/ai-devtools/src/skills/<name>/SKILL.md` to do
the task."_
