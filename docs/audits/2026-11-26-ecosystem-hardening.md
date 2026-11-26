# PackWrite hardening on 2026-11-26

Review baseline `b8467535c74263abc59fd3f48028b67d42cd7e68`. The pass covered launcher and package setup, configuration and endpoint provenance, the provider boundary, repo context, pack validation and publication, artifacts, and offline verification.

| Priority | Finding | Correction |
|---|---|---|
| P0 | The caller’s project and configured module roots could change the installed CLI before parsing arguments. | Load isolated modules from the installed launcher while retaining the caller’s working directory. |
| P0 | Stage and backup paths were reserved by checking sequential names. Cleanup treated old sibling names as proof of ownership. | Reserve private working directories, lock each output during publication, repeat the overwrite check under the lock, and retain unverified siblings. |
| P0 | The adapter accepted remote plaintext and could send a named provider key to a custom endpoint. | Scope ambient provider keys to their official HTTPS origins, require explicit selection of custom remote gateways, disable redirects, and keep endpoint allowlist checks. |
| P1 | Unicode prefixes could produce the wrong staging path. README metadata and content used separate opens. Summary scans repeatedly classified omitted entries. | Remove output prefixes by path components, bound README reads to a regular file beneath the project, and classify only displayed entries. |

Existing published tags retain their original runtime requirements. The current launcher needs Kujo 1.4.0. The default project config can use the configured provider’s preset or anonymous loopback HTTP. Select custom remote gateways through the existing `--endpoint`, `--config`, or global config. A process interrupted during publication can leave a lock or recovery backup. Inspect those artifacts before removing them.

## Verification

- Baseline `make test` passed on checksum-verified Kujo 1.2.2 and 1.4.0 with 248 unit and 116 integration assertions.
- Candidate `make test` passed on official 1.4.0 and development 1.10.0 with 255 unit and 119 integration assertions. Regressions cover a separate caller module tree, Unicode paths, simultaneous publication, preserved unverified siblings, and endpoint scope.
- A local HTTP fixture confirmed anonymous chat transport and observed the initial redirect response without a follow-up request. No paid model or external service was called.
- A context fixture used six directories with 350 files each, 130 top-level files, and a Unicode README. Six alternating measurements after warmup gave medians of 3,494.5 ms before and 1,556.5 ms after on the same Intel Mac and Kujo 1.4.0 interpreter. The rendered context matched exactly, SHA-256 `7d89e61ba2433ec0c8a6c6063b81f88cf307e610e775bbddfe449e9ed83ae2a4`.
