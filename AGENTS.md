# AGENTS.md

Guidance for coding agents working in this repository.

## Project overview

`dsh-session-archive` is a community DeepSeek Harness (DSH) profile plugin that adds a **Settings → Archive management** section for manual and automatic session archiving, restore, and guarded permanent deletion. It is not an official DeepSeek package.

The package is dependency-free ESM (`"type": "module"`, Node.js >= 22) with no build step. Host behavior lives in `index.js`; browser behavior lives in `client.js`. The code and tests are the source of truth for every contract; this file only explains how to work here.

### Repository map

| Path | Role |
| --- | --- |
| `package.json` | Package identity, version, Node engine, scripts, exports, and the DSH bundle/client manifest. |
| `index.js` | Host plugin: durable settings, auto-archive scans, log-root resolution, permanent deletion, audit records. |
| `client.js` | Browser module: Settings section UI, Remote descriptor, zh/en dictionaries, navigation glyph. |
| `cordis.patch.yml` | DSH bundle registration for the `session-archive` plugin. |
| `icon.svg` | Package and marketplace icon. |
| `locale/en.json`, `locale/zh.json` | Package metadata translations for the marketplace/plugin list. |
| `test/host.test.mjs` | Host tests: fake services, disposable temporary profiles, standalone `node:assert` script. |
| `test/client.test.mjs` | Client tests: mocked module loader, React stub, descriptor/slot/dictionary/token checks, pure helper assertions. |
| `README.md`, `README.zh-CN.md` | User documentation in both supported languages, kept in sync. |
| `CHANGELOG.md` | Release history. |
| `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE` | Project policy. |
| `.github/workflows/ci.yml` | Test matrix and package-content check. |

## Commands

Use Node.js 22 or newer. No dependency installation is required.

```sh
npm run check        # syntax-check index.js and client.js
npm run test:host    # run the Host test script
npm run test:client  # run the Client test script
npm test             # run both test scripts
npm pack --dry-run   # inspect the package file list
```

CI runs the check and both test scripts on Ubuntu and Windows with Node.js 22, 24, and 26, plus a separate package-content job on Node.js 24.

## Architecture

### Host (`index.js`)

- Imports only Node.js builtins. Never import DSH packages: the profile-installed bundle cannot resolve them.
- `export const inject = ['typert', 'workspaceRegistry']`. The registry and logger are resolved at `apply`; every other service (`sessionController`, `agents`, `sessions`, `configEditor`, `dshHomePath`, `sessionPersistence`, `sessionQuery`) is read lazily through `ctx.get(...)`.
- Publishes the owner-only `sessionArchive` service and a Typert Remote invocation carrying one `request` parameter with the `src-json` codec. Actions: `getSettings`, `setSettings`, `scan`, `delete`, `unarchive`, `sessionMeta`, `state`. Request/result shapes and error codes are defined in `index.js` and asserted in `test/host.test.mjs`; keep `client.js` and both test files in step when they change.
- Durable state lives in `<profile>/plugin-state/`: `session-archive.json` (settings, written atomically via a temporary file and rename) and `session-archive-audit.log` (one JSON record per line, rotated at 1 MiB keeping one previous generation as `.1`). Never write state into the plugin's own package directory.
- All mutating work (settings saves, auto-archive batches, deletes, unarchives) runs through one promise queue so operations cannot interleave.
- Automatic archiving is off by default. It schedules a startup scan plus an interval, requests `sessionController.list` with a 30-second abort deadline, collects at most 50 candidates per scan, and only archives. Keep the candidate filters and interval bounds conservative; the scan must never delete data.
- `resolveLogRoots()` order: the explicit `sessionLogRoot` setting, then the JSONL persistence entry's configuration layers (including literal `dshHomePath('…')` Loader expressions), then the `dshHomePath('sessions')` service, then `$DSH_HOME/sessions` or `~/.dsh/sessions`. Only existing directories are used.
- Permanent deletion proves the target before any durable change: safe session id, not live, not pinned, exactly one matching log directory, and a persistence header naming the same id. It then removes the log directory, unarchives the Session, and detaches it from its workspaces. Keep these gates; an absent log is not an error. Audit writes must never fail the operation.

### Client (`client.js`)

- Load through `window.__ModuleLoader__.load({ id: 'dsh-session-archive', factory(require) { … } })`. Do not convert the plugin to a bundler-specific entry point. React arrives through the loader's `require`; every other service arrives through the DSH context.
- Injects `slots`, `locale`, `remote`, `typert`, `uiWorkspace`. Registers the `settings.section` slot (id `archived-sessions`, `order: 100`) and, on hosts that declare it, `settings.section.icon` with the same id. Older hosts keep their default glyph. Never patch host DOM.
- Style only with `--dsw-*` tokens the host actually defines; danger text and error notices use `--dsw-alias-state-error-primary`. `test/client.test.mjs` pins the token set, so a new token needs a matching test update.
- All user-facing copy lives in the `zh` and `en` dictionaries in this file, with identical keys. `locale/*.json` is package metadata only.
- Permanent delete is Host-first: only ids the Host reports as `deleted` or `skipped` leave the page list, a refusal keeps the row and shows the reason, and archive-set reconciliation is read-only. Do not hide rows before the Host confirms them.
- Service preference: archive prefers `uiWorkspace.archiveSession`, then `workspaces.archiveSession`; unarchive prefers `workspaces.unarchiveSession`, then `uiWorkspace.unarchiveSession`, then the Host `unarchive` action.
- Settings exposes only the merged auto-archive control (`Never` or a retention period); `scanIntervalMinutes` and `sessionLogRoot` are advanced Host settings.

## Test expectations

- Both test files are standalone `node:assert/strict` scripts, not test-framework suites.
- Host tests build a fake Cordis context with `boot(options, stateDir)` and use `withStateDir` (`mkdtemp` plus `DSH_PROFILE_DIR`/`DSH_HOME`) for disposable profiles. Add a new `async function testX()` and append it to the `tests` array at the bottom of `test/host.test.mjs`.
- Client tests load `client.js` through a mocked `window.__ModuleLoader__`, use a minimal `ReactStub`, and assert the strict Remote descriptor, slot registrations, dictionary parity, and the exact `--dsw-*` token set. Pure helpers are exported under `plugin.__test`; update that object and its assertions when helpers change.
- Add a regression test for every behavior change and bug fix. Never use real sessions, a real DSH profile, production logs, credentials, or personal paths in tests.
- `testManifestDeclarations()` pins the manifest contract: `name`, `version`, `engines`, `exports`, `files`, the `dsh.bundle` and `dsh.client` blocks, and the package identity in `cordis.patch.yml` and `client.js`. Update it together with any manifest change.

## Change guidelines

- Keep the package identity `dsh-session-archive` synchronized across `package.json`, `index.js`, `client.js`, `cordis.patch.yml`, `locale/`, and tests.
- Do not add third-party runtime dependencies or DSH imports to `index.js`. Do not add `@deepseek-ai/dsh*` peer dependencies: the plugin imports no DSH package.
- Declare the verified host line in `engines.dsh` and widen it when a verified release falls outside the range; never add a comparator for a prerelease the existing range already admits. That range alone decides whether a profile accepts the plugin. Mind the SemVer prerelease rule when typing it: `^0.3.0-rc.1` admits `0.3.0-rc.1` through `0.3.x` releases (including `0.3.0-rc.2`, `0.3.0-rc.3`, and `0.3.0-rc.4`) but not a later prerelease such as `0.3.1-rc.1`, which needs its own comparator.
- Keep Remote actions, payloads, result shapes, and error codes synchronized between Host, Client, and both test files.
- Preserve every Host-side safety check for unsafe ids, live sessions, pinned sessions, ambiguous logs, and log identity mismatches. Automatic archiving must remain disabled by default.
- The plugin targets the DeepSeek Harness 0.3.0-rc.4 Settings extension points while keeping the 0.2.2 contracts its `engines.dsh` range still admits. Do not adopt newer ones (`hoc` slots, `settings.launcher.openSettings`, the `workspace/archive-notice` waterfall, `workspace.picker`, `sidebar.session.action`) without a scoped proposal, tests, and documentation.
- Keep changes focused; avoid unrelated formatting or refactoring.

## Data safety

- Never use real user sessions, a real DSH profile, or production session logs for destructive tests.
- Use disposable profiles, temporary directories, synthetic sessions, and mocked services.
- Permanent deletion is irreversible. Preserve safeguards for unsafe IDs, live sessions, pinned sessions, ambiguous logs, and log identity mismatches.
- Do not commit credentials, `.env` files, `plugin-state`, audit logs, session content, or personal filesystem paths.

## Commits and releases

- Do not commit, push, tag, or publish unless the user requests it.
- Before a release, run `npm run check`, `npm test`, and `npm pack --dry-run`; review the complete package file list.
- Keep `package.json`, changelog entries, Git tags, and GitHub Releases consistent when a release is requested. Use `v<version>` tags and verify the documented installation command against the released revision.
- Verify GitHub Actions and the documented installation flow before publishing a release.

## Documentation duties

Each file has one job. Keep it that way:

- `README.md` is the English user contract: what the plugin does, installation, usage, safety, local data, troubleshooting, and development.
- `README.zh-CN.md` mirrors `README.md` section for section with the same commands, versions, links, and tables.
- This `AGENTS.md` is working guidance for coding agents. Do not restate behavior contracts, API tables, or release history here; update it only when the workflow, architecture, or test mechanics change.
- `CHANGELOG.md` records release-relevant changes; `CONTRIBUTING.md` and `SECURITY.md` hold contribution and security policy.
- Keep this file in English.
