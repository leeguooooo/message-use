# Changelog

## 0.1.7

- The macOS installer rejects malformed or duplicate checksums and stops if shasum fails, even if it printed a matching digest. The existing executable stays in place.

## 0.1.6

- The daily new-version check also stops when `USE_NO_AUTOUPDATE` is set, the switch every `*-use` tool shares. `message-use upgrade` still works.
- Releases now also carry one `SHA256SUMS` file next to the per-file checksums.

## 0.1.5

- `upgrade --check` and the daily new-version notice send `Authorization: Bearer` with the first non-empty of `GH_TOKEN` / `GITHUB_TOKEN` when looking up the latest release, so they no longer hit the anonymous GitHub API rate limit. A 401/403 with the token is retried once without it, so a stale token does not break the check. The token is never printed.

## 0.1.4

- `message-use skill install` (also run by the installer and `upgrade`) no longer writes `~/.claude/skills/message-use` or `~/.codex/skills/message-use` when the Claude Code or Codex plugin already provides the skill, so it is not listed twice. A copy it wrote earlier (a lone, unchanged `SKILL.md`) is removed; anything else in that folder is left alone.

## 0.1.3

- The Skill moved to `skills/message-use/`, the standard folder Claude Code and Codex enumerate. `message-use skill install` still installs the embedded copy offline.

## 0.1.2

- `code --wait --json` now returns a structured timeout object with database readability, newest local-message timestamp/age, incoming counts (last 10 minutes and during the wait), sender-filter presence and troubleshooting guidance. Diagnostic output omits message bodies, codes, sender identifiers and database paths; an old local timestamp does not claim a sync failure.
- Timeout JSON is now `{ "status": "timeout", "codes": null, "diagnostics": ... }` (`codes: []` with `--all`), replacing `null`/`[]`. Successful code output and non-wait empty output are unchanged. Timeout remains exit 4; an unreadable database at the end of the wait returns `database_error` and exit 3.
- `doctor --json` emits aggregate JSON diagnostics; database access failure exits 3. Human-readable doctor output remains available.

## 0.1.1

- `code --json` now exits 4 when no code is found (it still prints `null`, or `[]` with `--all`), including when `--wait` times out. Before, it exited 0 and scripts could not tell a timeout from a code.
- `code --wait` no longer quits with exit 3 when a poll collides with Messages.app writing the database (often the moment the awaited text arrives): reads wait out SQLite locks and a failed poll is retried.

## 0.1.0

First release. Read, search, watch and send iMessage / SMS through macOS Messages, and extract verification codes from incoming texts (`message-use code --wait`). Read-only database access, send previews unless `--yes`, contact names from Contacts, *-use family upgrade convention (`upgrade --check/--json`, daily notice), Developer ID signed and notarized binaries.
