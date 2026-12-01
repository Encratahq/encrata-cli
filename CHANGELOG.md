# Changelog

All notable changes to the Encrata CLI are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.16.0] - 2026-12-01

### Added

- `encrata phone whatsapp <number>`: is the number on WhatsApp, and if so its
  account type (personal or business), about text, linked devices, profile
  photo status and, for a business, its public business profile (categories,
  email, address, opening hours). An empty About reads "Not available", since
  WhatsApp shares it only when the person's About privacy is "Everyone".
  `--fail-on-finding` exits 2 when the number is not on WhatsApp; `--out` and
  `--json` work as on the other phone lookups. 2 credits per number WhatsApp
  answers; a repeat within 24 hours, or a number WhatsApp did not answer, is
  free. Needs the cli service's `whatsapp` namespace (`POST /api/cli/whatsapp`).

### Fixed

- `encrata phone voip` help and README said 1 credit; a VoIP check costs 2, and
  an invalid or undetermined number is free.

## [0.15.0] - 2026-11-26

### Added

- `encrata phone` for single phone number lookups: `search` (full report,
  `--include` to pick sections), `validity`, `risk`, `breaches`, `identity`
  (reverse lookup) and `voip` (`--current` for portability). Numbers are
  normalized to E.164 locally, and one without a country code is refused before
  any request. `risk`, `breaches` and `voip` take `--fail-on-finding` (exit 2).
  Needs the cli service's `phone` namespace (`POST /api/cli/phone/*`). Bulk
  phone lookups are not included yet.
- `encrata doctor`: checks the version (and whether a newer one exists), the
  install method, which `encrata` is on PATH (flagging duplicate installs),
  whether the CLI can update itself, the config file and API key in use
  (masked), and API access. `--json` supported; exits 1 when a check fails.
- `encrata update --check` reports whether a newer version exists, and
  `encrata update --rollback` restores the version before the last update.
- A once-a-day "new version available" notice on stderr. Off in CI, off a
  terminal, with `--json` / `--quiet`, or with `ENCRATA_NO_UPDATE_NOTIFIER=1`.
- The npm launcher downloads the binary on first run when npm skipped the
  install script (`--ignore-scripts`), instead of failing.

### Fixed

- Windows: `encrata update` said "Updated" before anything changed, then
  replaced the binary from a background `.bat` after the CLI exited. That could
  fail silently (for example if `encrata` was started again meanwhile) or wait
  on the wrong process. The running binary is now renamed aside and the new one
  moved in at once, so the update is complete, and verified, when the command
  returns.
- `encrata update` installed downloads without checking them. Archives are now
  verified against the release's `checksums.txt`, and an update is refused when
  they do not match.
- A new binary that fails to start is rolled back automatically, instead of
  leaving a broken install.
- `encrata update` could install an older release over a newer build (it only
  checked whether the versions differed); versions are now compared properly.
- The release lookup no longer depends on the GitHub API, whose 60 requests an
  hour per IP address shared networks and CI could exhaust (the API remains a
  fallback).
- An unwritable install directory now says how to update (`sudo`, or an
  Administrator terminal on Windows) instead of a bare permission error.
- Leftover files from interrupted or locked updates (including the `.old` file
  earlier versions left) are cleaned up automatically.

## [0.14.3] - 2026-11-16

### Fixed

- Bulk email validity (`email bulk`, `email validity --bulk`) gave different
  Deliverable / Undeliverable / Risky counts, reports and credits than the
  dashboard for the same file, and could charge the same addresses twice
  (ENC-2783). Lists of up to 1,000 emails streamed through the legacy
  `bulk-validity-search` route, which runs another engine and bills every row.
  Every list now runs as the dashboard's validity job on
  `POST /api/cli/jobs/bulk`, whatever its size, and the CLI no longer calls
  `bulk-validity-search`. `--stream` and `--job` are hidden and ignored, so
  existing scripts keep working.

## [0.14.2] - 2026-11-16

### Fixed

- `encrata email validity` showed blank fields and `Credits used: 0`: the email
  service now wraps validity in `{success, result, message}`. The report is
  unwrapped (also for `--enrich`, `--json` and `--out`), keeping the bare report
  shape scripts already read.
- Validity bulk jobs (`email validity --bulk --job`, `email bulk --job`,
  `jobs create|results|download|cancel|retry`) called the retired
  `/api/jobs/validity/...` routes (405/404). They now create through the typed
  bulk entrypoint and address the job by id, and job status reads the wrapped
  response instead of polling forever.

### Changed

- `encrata email validity` renders the live mail-server report: status
  (deliverable / undeliverable / unknown), the verdict, reason, catch-all,
  mailbox-full, disposable, role and free-provider flags, provider and score.
  `--full` adds the outcome, DNS, connection, SMTP, TLS, catch-all test,
  blocklist and score details. An address whose server refused the check is
  marked unverified, never invalid, and an unanswered check says it was free.
- Validity exports gain `deliverability`, `score`, `score_grade` and
  `mailbox_full` columns, and fill reason, message, provider, MX, SPF/DMARC/DKIM
  and the other columns from the new report. `jobs results` rows carry the
  full report fields for `--fields`.

## [0.14.1] - 2026-11-12

### Fixed

- `encrata malware` scans now print `Credits used` for each lookup (ENC-2755).
- `encrata malware qr` / `barcode` now list the warnings raised on each decoded
  link (e.g. "URL uses a raw IP address"), matching the dashboard (ENC-2756).

### Changed

- `encrata workflows` (`wf`) is hidden from help, the command list and shell
  completion, and removed from the README. It still runs if invoked directly.

## [0.14.0] - 2026-11-03

### Added
- `malware url|file|image|qr|barcode` - single malware scans returning a verdict
  (`clean`, `suspicious`, `malicious`, `unknown`), a 0-100 risk score, the
  signals behind it, decoded codes (qr/barcode) and indicators of compromise.
  `malware file` uploads up to 10MB inline, or scans a larger file (up to 100MB)
  by download link with `--source-url`. `--stix` attaches a STIX 2.1 bundle and
  `--fail-on-finding` exits 2 on a suspicious or malicious verdict. Targets
  `POST /api/cli/malware/scan`.
- `jobs watch [--job <id>] [--type <kind>]` - wait for bulk jobs to finish over
  the live completion stream (`GET /api/cli/subscribe`) instead of polling. With
  `--job` it exits 0 when the job completed and 1 when it failed or was
  cancelled; without it, it follows every job until Ctrl+C (`--json` prints one
  object per job). The stream reconnects with backoff and de-duplicates
  replayed events.
- `email breaches --bulk` (job mode) now also listens on the completion stream,
  so the wait ends as soon as the server announces the job finished; the status
  poll remains for the progress bar and as the fallback.
- Desktop notifications when a bulk job finishes: Encrata-branded, with a
  **View results** button that opens the job on the dashboard (Windows; the link
  is in the text on macOS/Linux). Off by default and local to the machine:
  `config notifications on|off|test`, `--on completed,failed,cancelled`, and
  per-run `--notify` / `--no-notify`. Jobs under 30s in the foreground don't
  notify unless `--notify` is passed, and bursts while following `jobs watch`
  are grouped into one notification.
- `--job` and `--stream` on `email breaches --bulk` to force an async job or a
  live stream (mutually exclusive, like `email bulk`). Ctrl+C while waiting on
  the job stops watching without cancelling it and prints the job ID.
- `jobs ... --type breaches` - `create`, `list`, `status`, `results`,
  `download`, `cancel` and `retry` for bulk email-breaches jobs.
- Insufficient-credits (402) failures now follow the server's message with how
  to check your balance and top up.

### Changed
- Breaches jobs use the jobs service's current routes: create goes through
  `POST /api/cli/jobs/bulk` (`{"type":"breaches", ...}`), and results, download,
  cancel and retry address the job by id (`/api/cli/jobs/{id}[/download|/cancel|/retry]`).
  The previous per-kind `/api/cli/jobs/breaches/...` routes were removed
  server-side and returned 405/404. Results are keyset-paged only, so
  `jobs results --type breaches --page N` walks the cursor to page N.

### Fixed
- `email breaches <file> --bulk` no longer dies part-way through large lists with
  `stream error: stream ID 1; INTERNAL_ERROR; received from peer`. The whole list
  used to go out as one streaming request, which the server caps at 120s; lists
  over 200 emails now run as an async breaches job (create, live progress while
  polling, then the rows are downloaded into the same result file, columns and
  summary as a live run). Lists of 200 or fewer still stream live.
- A bulk stream that is cut off (`email breaches --bulk --stream`,
  `email bulk --stream`) no longer discards the rows that already arrived: they
  are saved to the result file (`Saved 455 of 8,569 results to ... (partial).`),
  or included in the `--json` output, and the raw transport error is replaced
  with how long the run lasted, how far it got, and the `--job` command to re-run
  it.

## [0.13.0] - 2026-09-18

### Added
- `email compliance <email>` - resolve whether you may cold-email an address and
  under whose law, returning the governing jurisdiction, its rule, main laws and
  restrictions, and attribution confidence. Targets `/api/cli/email/compliance`.
- `breaches github scan <repo>` and `breaches github get <scan-id>` - scan a
  GitHub repository for committed secrets and fetch a prior scan by ID. `--deep`
  walks the full commit history in the background; `--ref`, `--min-severity`,
  `--fail-on-finding` and `--out` are supported. Targets
  `/api/cli/breaches/github[/{id}]`.

## [0.12.1] - 2026-09-02

### Changed
- Migrated all CLI API calls to the restructured nested `/api/cli/*` route tree.
  Email verbs now target `/api/cli/email/*` (`email/validity`, `email/identity`,
  `email/breaches`, `email/validity/bulk`, `email/bulk-validity-search`,
  `email/bulk-breaches-search`), password breach lookups target
  `/api/cli/email/password/breaches[/bulk]`, and every async job/export route
  moved under `/api/cli/jobs/*` (`jobs/validity`, `jobs/identity`,
  `jobs/password`, `jobs/bulk`, `jobs/exports`, plus their
  `results`/`download`/`cancel`/`retry` sub-paths). No user-facing command or
  flag changes - the surface is identical, only the backend endpoints moved.

## [0.12.0] - 2026-08-26

### Removed
- `email verify` and `email enrich` commands (and their `/api/cli/email-verify`
  and `/api/cli/email-enrich` calls) - these are no longer backed by the API.
  Use `email validity` for the deliverability verdict and full report.

### Changed
- Unified row filtering on a single `--only valid|invalid|found|breached` flag
  across `email bulk`, `email breaches`, and `jobs results` / `jobs download`.
  The old `--valid-only` / `--found-only` / `--breached` flags still work as
  hidden aliases.
- Clarified `email bulk` help: `--job` runs and waits like the `jobs` command,
  and `--enrich` fills every export column (same 1 credit/email, just slower).
- Example addresses in help now use `jane@acme.com` instead of
  `user@example.com`.

### Added
- `email bulk` prints a notice when a batch auto-switches to async job mode
  (>1000 emails), and a hint that lean exports only fill `email,status,reason`
  unless `--enrich` is set.

## [0.11.2] - 2026-08-17

### Changed
- Maintenance release; no user-facing command changes.

## [0.11.1] - 2026-08-17

### Fixed
- Windows `encrata update` no longer leaves the old binary behind: the npm
  update now runs in a detached process that waits for the CLI to exit, then
  installs the new version and removes the leftover `.encrata-cli-*` staging
  folders (fixes the `EPERM ... unlink ... encrata-bin.exe` cleanup warnings).

## [0.11.0] - 2026-08-17

### Changed
- Default API base URL is now `https://cli.encrata.com` (was `https://api.encrata.com`).
- Workflows commands (`encrata workflows` / `wf` and their subcommands) are
  hidden from help and command listings. They remain functional if invoked
  directly, but are no longer part of the documented surface.

## [0.10.0] - 2026-08-14

### Added
- Routing path migration hardening across CLI command groups and related docs.

### Changed
- Version bump for the latest CLI release package line.

## [0.9.1] - 2026-08-12

### Changed
- Maintenance release; no user-facing command changes.

## [0.9.0] - 2026-08-10

### Added
- Bulk email jobs — submit, poll, summarise and download large enrichment runs
  for validity, identity and breach modes.

### Changed
- Internal reorganisation: large command and API files split into focused units
  (jobs, keys, lists, webhooks, workflows, workspace, render/export helpers) for
  maintainability. No user-facing command surface removed.

## [0.8.0] - 2026-07-31

### Added
- **Workflows (bulk enrichment)** — `encrata workflows` (alias `wf`):
  - `upload <file>` — upload a CSV/TXT/XLSX of emails (`POST /api/workflows/files`,
    multipart field `file`); prints `{id, filename, row_count, identifier_type,
    identifier_column}`.
  - `run <workflow-id> --file <file-id>` — trigger a bulk run
    (`POST /api/workflows/{id}/run` with body `{file_id}`); supports
    `--idempotency-key` for safe retries.
  - `status <run-id>` — run status, credits and per-step breakdown
    (`GET /api/workflows/runs/{id}` → `{run, steps}`).
  - `runs` — list recent runs (`GET /api/workflows/runs`).
  - `cancel <run-id>` — request cooperative cancellation.
  - `download <run-id> --out <file>` — stream the enriched results CSV
    (follows the `302` to the presigned URL).
- **Integrations** — `encrata workflows integrations` (alias `int`):
  - `list`, `providers`, `session`, `save`, `create-sheet <id>`, `disconnect <id>`.
  - Tokens and connection secrets are never printed; `503` (Nango not configured)
    is surfaced as a clear, non-leaking message.
- `encrata --version` flag (in addition to `encrata version`), now printing
  version, commit and build date.

### Changed
- Version metadata moved to a single source of truth, `internal/version`
  (`Version`/`Commit`/`Date`), injected at build time via `-ldflags`. GoReleaser
  now stamps commit and date as well as the tag.

### Notes / contract reconciliation
- Validate export columns already match the backend: the verdict is read from
  `status` (with `validity` as the backward-compat alias) — there is no `verdict`
  field and no top-level `deliverable` boolean, so none was added. `disposable`,
  `role`/`role_name` and `reason` are included; transport failures
  (`ip_blocked`/`unreachable`/`greylist_unresolved`) surface via `reason`.
- Breaches use the canonical nested shape `breached` + `breach_info{breach_count,
  services[{name,domain,breach_date,data_types}], interests, exposed_data}`;
  `interests` are `{category, signal}` objects. The canonical `/api/email/breaches`
  endpoint has no flat `count`/string-`services` aliases.
- The connected-account spreadsheet route is `/api/workflows/integrations/{id}/sheet`
  (not `/create-sheet`) and returns `{spreadsheet_id, spreadsheet_url, sheet_name}`.

[Unreleased]: https://github.com/Encratahq/encrata-cli/compare/v0.14.3...HEAD
[0.14.3]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.14.3
[0.14.2]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.14.2
[0.14.1]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.14.1
[0.14.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.14.0
[0.13.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.13.0
[0.12.1]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.12.1
[0.12.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.12.0
[0.11.2]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.11.2
[0.11.1]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.11.1
[0.11.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.11.0
[0.10.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.10.0
[0.9.1]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.9.1
[0.9.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.9.0
[0.8.0]: https://github.com/Encratahq/encrata-cli/releases/tag/v0.8.0
