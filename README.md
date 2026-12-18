# dsh-session-archive

[中文文档](README.zh-CN.md) · [Releases](https://github.com/ailawu0409/dsh-session-archive/releases) · [Report an issue](https://github.com/ailawu0409/dsh-session-archive/issues)

[![CI](https://github.com/ailawu0409/dsh-session-archive/actions/workflows/ci.yml/badge.svg)](https://github.com/ailawu0409/dsh-session-archive/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A community plugin for DeepSeek Harness that adds an **Archive management** page to Settings. It supports manual and automatic archiving, restore, search, project grouping, and guarded permanent deletion.

> **Unofficial plugin:** This project is not published or endorsed by DeepSeek. DeepSeek Harness extension APIs may change between releases.

> **Warning:** Permanent deletion removes session log data and cannot be undone by the plugin. Back up important sessions before deleting them.

## Features

- Open **Settings → Archive management** (归档管理) and switch between **Archived sessions** and **Unarchived sessions** on one page.
- Archive or restore single sessions, whole project groups, or every eligible session in the current view.
- Automatically archive inactive sessions after a retention period, or choose **Never** to keep automatic archiving off. Automatic archiving is **off by default** and never deletes session data.
- Skip running, live, pinned, blank, subagent or otherwise parented, migration-required, and already archived sessions during automatic scans. Closed persisted sessions remain normal candidates.
- Search by session title, id, or project name; filter by project; sort by last update or creation time; collapse or expand project groups.
- Permanently delete sessions through a confirmation dialog, with session-id and session-log checks before anything is removed.
- Keep settings and a deletion audit record in the DSH profile. There is no telemetry and no network request.

## Compatibility

- DeepSeek Harness desktop 0.3.0-rc.4 with profile plugin and Settings extension support (checked against 0.3.0-rc.4). The contracts this plugin uses are unchanged from 0.3.0-rc.3; the declared `engines.dsh` range already admits rc.4 and also keeps 0.2.2-rc.1, later 0.2.2 releases, and the whole 0.3.0 line working. On 0.2.2 and newer the plugin shows its own icon in the Settings navigation; older versions keep the default glyph without errors.
- Node.js 22 or newer for local development and tests. CI runs Node.js 22, 24, and 26, and there are no third-party runtime dependencies. DeepSeek Harness 0.3.0-rc.4 itself requires Node.js `^24.22.3 || >=26.13.1`.
- The Settings UI is available in English and Chinese; other interface languages fall back to English for this plugin's text.
- Install only one copy. Older development builds used the package name `@local/session-archive`; remove that build before installing this one.

## Installation

Open DeepSeek Harness Desktop once so its desktop profile exists, then fully quit the application before running any `dsh plugin --profile desktop ...` command. The command manages the profile and must not run while the app is using it.

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive
```

Restart DeepSeek Harness, then open **Settings → Archive management** (归档管理). If you use a profile other than `desktop`, replace `desktop` consistently in these commands. To install a specific release, use its tag, for example:

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive#v0.2.4
```

### Upgrade

Back up important session data, fully quit DeepSeek Harness, run the installation command again to fetch the desired revision, and restart the application. Check the [release notes](https://github.com/ailawu0409/dsh-session-archive/releases) before upgrading. If an old development build named `@local/session-archive` is still installed, remove it first:

```sh
dsh plugin --profile desktop remove @local/session-archive
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive
```

Do not run the old and new packages together. Existing plugin state is not intentionally cleared by an upgrade.

### Uninstall

Turn off automatic archiving, fully quit DeepSeek Harness, then remove the package and restart:

```sh
dsh plugin --profile desktop remove dsh-session-archive
```

Removing the package does not request permanent session deletion. Local settings and audit files may remain in the profile; back them up before removing them manually.

## Usage

### Automatic archiving

Automatic archiving is **off by default**. In Settings, the auto-archive control offers **Never**, 3, 7, 14, and 30 day choices, plus any custom value already stored. Choosing **Never** turns automatic archiving off; choosing a day count enables it with that retention period.

The plugin scans only while DeepSeek Harness is running. After automatic archiving is enabled (or at startup when it is already enabled), the first scan runs within about one minute and later scans run every 60 minutes by default. Each scan archives at most 50 sessions.

A session must have a safe id and an update time older than the retention cutoff to become a candidate. Running, live, pinned, blank, subagent or otherwise parented, migration-required, and already archived sessions are excluded; a persisted session that is merely closed (not open in the app) remains a normal candidate. Scans only archive sessions; they never delete session logs. The scan interval is an advanced setting and is not exposed in Settings; see [Advanced settings](#advanced-settings).

### Browsing, archiving, and restoring

Use the **Session scope** selector to switch between **Archived sessions** and **Unarchived sessions**. The archived view lists the sessions that DSH currently holds as archived; the unarchived view lists normal sessions that are not archived, excluding subagent sessions and blank sessions except the live main session. Search matches the session title, id, and project name using a literal, case-insensitive substring; choose a project to filter, sort by last update or creation time, and expand or collapse project groups. The unassigned group is listed last.

| Entry point | Archived sessions | Unarchived sessions |
| --- | --- | --- |
| Session row | **Unarchive** and **Delete** | **Archive** (disabled for running rows) and **Delete** |
| Project-group menu | **Unarchive all** and **Delete all** | **Archive all** (running rows are skipped) and **Delete all** |
| Page button | **Delete all** | **Archive all** |

The page-level **Delete all** and **Archive all** buttons apply to the whole view, not only to rows matching the current search or project filter. A group menu applies to that group's currently visible rows. Delete is unavailable for pinned and in-use sessions; the page-level **Delete all** button targets the deletable rows in the view and omits those blocked rows. Archive skips running rows and reports them in the summary. There is no page-level unarchive-all action; unarchive all is available from each project group's menu.

The **Delete** action in either view is permanent deletion. Use **Unarchive** when you only want to return a session to the normal sidebar.

### Permanent deletion

Permanent deletion can be started from the row-level or group-level **Delete** action in either view, or from the page-level **Delete all** button in the **Archived sessions** view. It requires confirmation and **there is no trash or undo operation. Export or back up anything you may need later.**

Before removing anything, the plugin checks that the session id is a safe directory name, that the session is not running or pinned, and, when a log directory exists, that exactly one matches the id and that its stored log header names the same session. It then removes the log directory, clears the archive flag, and detaches the session from its workspaces. A session without a log directory is still cleaned up and reported as already gone, and a log removal that is followed by a failure to clear the archive flag or detach a workspace is reported as a partial failure and recorded in the audit log.

After a successful deletion the session disappears from both session lists immediately and stays gone when Settings is closed and reopened. Refused sessions stay in the list and show the reason (pinned, in use, unreadable log, identity mismatch, and so on). Deleting a session removes its session log directory; it does not delete files in the session's working directory.

### Advanced settings

The Settings page intentionally exposes only the auto-archive choice (**Never** or a retention period). Choosing **Never** stores `autoArchiveEnabled: false` and keeps the last retention value; choosing a period stores `autoArchiveEnabled: true` and that `retentionDays`. The other durable settings can be changed by fully quitting DeepSeek Harness, editing `<profile>/plugin-state/session-archive.json`, and restarting the application. The plugin reads this file at startup; edits made while the app is running may be overwritten when Settings saves.

| Field | Default | Accepted value |
| --- | --- | --- |
| `autoArchiveEnabled` | `false` | Boolean. |
| `retentionDays` | `30` | Integer from 1 to 3650 days. |
| `scanIntervalMinutes` | `60` | Integer from 1 to 1440 minutes. Values below 5 are scheduled as 5 minutes. |
| `sessionLogRoot` | `null` | Path string to an existing JSONL session-log root, or `null` to use DSH's configured and default locations. Used only to locate logs during permanent deletion. |

Malformed JSON falls back to defaults, and invalid individual fields are ignored when the file is loaded.

### Troubleshooting

- **Settings → Archive management is missing:** confirm the package is installed and enabled in the active profile, that the running DeepSeek Harness version is inside the package's `engines.dsh` range (0.2.2-rc.1 or later), then remove any old `@local/session-archive` build and restart DeepSeek Harness. The dedicated navigation icon appears on DeepSeek Harness 0.2.2 and newer; older versions use the default glyph.
- **The page says archive management is unavailable:** the plugin could not reach its background service. Refresh the page or restart DeepSeek Harness, and verify that the DeepSeek Harness version and profile plugin are supported.
- **Automatic archiving does not run:** it is set to **Never** by default; the app must be running; sessions must be older than the retention period and must not be running, live, pinned, blank, parented, migration-required, or already archived. Closed persisted sessions are valid candidates, and each scan handles at most 50 sessions.
- **A session cannot be deleted:** pinned and in-use sessions are refused. The plugin also refuses when no log root can be found, when more than one log directory matches, or when the stored log header belongs to another session. Set `sessionLogRoot` only when you know the correct DSH JSONL root, and inspect `plugin-state/session-archive-audit.log` for the recorded outcome.
- **A deleted session still appears in the sidebar:** close and reopen Settings, or refresh the session list. If it persists, restart DeepSeek Harness and check the audit log.

## Local data and privacy

The plugin has no telemetry, analytics, or network requests. Settings and deletion audit records are stored locally in the active DSH profile:

- `plugin-state/session-archive.json` — durable settings: the auto-archive choice (`autoArchiveEnabled` and `retentionDays`), scan interval, and an optional session-log root override. This file is created when settings are saved.
- `plugin-state/session-archive-audit.log` — one JSON line per deletion outcome, rotated at about 1 MiB while keeping one previous generation as `.1`.

Each DSH profile has its own `plugin-state` directory. To locate session logs for deletion, the plugin checks the optional `sessionLogRoot` setting, DSH's JSONL session-log configuration, and the default locations (`$DSH_HOME/sessions`, otherwise `~/.dsh/sessions`). Only existing directories are searched. Session logs remain in DSH's session storage until explicitly deleted. Audit records can contain session IDs and local log paths, so review and redact them before attaching them to a public issue.

## Development

Node.js 22 or newer is required. The project has no third-party runtime dependencies and does not require a dependency-install step for its tests.

```sh
npm run check
npm test
npm pack --dry-run
```

Use `npm run test:host` or `npm run test:client` for focused iteration; Host tests use temporary profiles, synthetic sessions, and fake services, and Client tests load `client.js` through a mocked browser module loader. Do not run destructive tests against a real DSH profile.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and [CHANGELOG.md](CHANGELOG.md) for contribution, security, and release information. Coding agents should start with [AGENTS.md](AGENTS.md).

## License

Released under the [MIT License](LICENSE).
