# Changelog

All notable changes to PackWrite are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-22

- Verify the offline suite on Kujo 1.11.0 and report retained publication locks.

- Require Kujo 1.4.0 for isolated launcher imports and expose the launcher through Kennel.
- Serialize pack publication, reserve private staging and backups, preserve unverified siblings, and handle Unicode output paths.
- Scope model credentials and endpoint selection, disable redirects, and preserve the runtime endpoint allowlist in the bounded HTTP adapter.
- Read README summaries through a bounded regular-file handle and reduce duplicate repository scans.


## [1.1.1] - 2026-10-13

### Fixed

- Return errors when repository context or pack directories cannot be read, including in quiet and JSON modes.
- Preserve the old pack and remove staging files when overwrite enumeration fails; report output-parent cleanup failures before staging.
- Make `make install` return a failure when it cannot create the launcher symlink.

- Reject non-finite model temperature and timeout values before JSON output or provider dispatch.
- Count phase files relative to the configured output directory, excluding unrelated ancestor and auxiliary directories named `phases`.
- Make doctor report empty, non-file, and unreadable mega prompts as blockers; strict mode now rejects them.
- Return operational errors and remove partial staging output when directory creation fails.
- Avoid early-closing prompt test pipes that can cause false broken-pipe failures.
- Clarify that omitted repository include lists use defaults; an empty list includes all eligible names.
- Preserve rendering of legacy repository context summaries without omission metadata.
- Match built-in secret filenames regardless of case across context collection,
  manifest safety, and existing-pack validation; retain exact custom exclusions.
- Report unreadable auxiliary Markdown as validation errors while preserving binary
  attachments and placeholder warnings for readable files.
- Fail closed when an explicit offline response fixture is invalid, preserving file
  precedence without falling through to a live provider or inline response.
- Reject manifest file/directory ancestor conflicts during dry-run and before writes;
  reject existing file ancestors of nested output paths before generation.
- Return operational errors for unreadable, directory, or symlinked saved prompts;
  preserve verbatim valid prompts and missing-file fallback behavior.
- Apply repository context filters to README excerpts and stack detection; skip
  symlinks and bound sorted directory summaries with explicit omission counts.
- Reject directories, empty/unreadable required files, symlinks, and nested
  secret-looking paths during pack validation. Check every TODO phase reference
  without silently dropping references after 1,000 or stripping subdirectories.
- Reject malformed configuration sections and missing explicit configuration files;
  return error envelopes for unreadable prompt/config files.
- Check every Bash script in the syntax gate and isolate unit test workspaces with
  `mktemp` and argument-vector subprocess calls.

### Validation

- Verify 248 unit and 116 CLI assertions offline, including 24 permission checks when run as a non-root user.
- Verify compatibility with the pinned Kujo 1.2.2 runtime in hosted CI.

## [1.1.0] - 2026-08-30

### CI

- Replaced the hosted-CI runtime placeholder with the pinned Kujo v1.1.0 Linux x64
  release artifact and SHA-256 verification before extraction or execution.
- Updated both workflows to a commit-pinned Node 24 checkout action, removing the
  hosted runner's Node 20 deprecation warning.

### Added

- Added the read-only `summary` command, machine-readable `--json` output for
  `summary`, `validate`, and `doctor`, a quiet `init` mode, and a committed golden pack
  fixture validated by the offline suite.
- Renamed the command module to avoid a Kujo v1.1 module-name collision with the
  first-party `cli` parser package on Linux.
- Added a repeatable official-release checklist covering version synchronization,
  verification, hosted gates, tagging, publication, and post-release checks.

### Fixed

- Nested output directories such as `build/agent` now stage, promote, roll back, and
  clean-replace correctly.
- Wrong TOML types and invalid phase bounds fail as actionable configuration errors
  instead of being silently coerced or reaching runtime type failures.
- Large invalid non-JSON provider responses no longer trigger unbounded full-response
  diagnostic sanitization.

### Security

- Reject output symlink ancestors, path control characters, and malformed/credentialed
  endpoints, and bound model-output amplification before writes or network calls.
- Raw model-response saves are atomic, owner-only, and no-overwrite.
- Provider error bodies and control-bearing repository filenames are excluded from
  default terminal/model-visible output.

### Tests

- Added nested-output, symlink-boundary, config-type, endpoint, resource-limit,
  prompt-context, and raw-response regression coverage.
- Added Bash syntax checking to the default `make test` gate.

## [1.0.0] - 2026-08-08

PackWrite 1.0 stabilizes the local prompt-to-agent-pack compiler, including
offline fake-response validation, staged path-safe writes, deterministic pack
validation, and the documented CLI/configuration contracts.

### Added

- `packwrite doctor --strict` exits non-zero when a blocking issue would stop `init`
  (no resolvable endpoint, no API key, or a missing mega prompt), making `doctor`
  usable as a CI gate. Plain `doctor` still always exits `0`.

### Changed

- Numeric CLI flags (`--temperature`, `--timeout`) are now validated up front: a
  malformed or out-of-range value returns a clear, actionable error instead of crashing
  the runtime with an uncaught parse exception. `--temperature` is bounded to `0.0`–`2.0`
  and `--timeout` must be positive.

### Security

- Added output-directory validation so configured pack directories must stay relative,
  non-empty, and non-traversing before model calls or filesystem operations.
- Rejected secret-looking generated manifest paths before dry-runs or writes report
  success, and made manifest traversal checks segment-aware.
- Hardened manifest path validation further: in addition to absolute paths and `..`
  traversal, the sandbox now rejects backslash separators and `~` home-expansion
  prefixes so a model-supplied path cannot escape the output directory on non-POSIX
  layouts.

### Docs

- Added launch-readiness Spec and Eval metadata for the Kujo prelaunch review.
- Documented production-readiness scope, intentional root-file layout, and the latest
  follow-up review backlog.
- Improved contributor/agent guidance around canonical examples, search hygiene, and
  generated/bulk path exclusions.
- Tightened quickstart and provider recipe snippets so copyable docs examples are
  easier to run.
- Reduced repeated CLI help-output printing through a small local line helper, backed by
  exact CLI help-output assertions.
