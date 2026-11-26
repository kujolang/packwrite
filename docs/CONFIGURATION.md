# Configuration reference

PackWrite resolves configuration from four layers. Later layers win:

```text
defaults  <  global config  <  project packwrite.toml  <  CLI flags
```

- **defaults** — built in; the tool works with zero config.
- **global config** — `~/.config/packwrite/config.toml` (skipped if `$HOME` is unset or
  the file is absent).
- **project config** — `packwrite.toml` in the working directory, or the file passed to
  `--config <file>`.
- **CLI flags** — highest precedence.

Inspect the fully resolved result and its sources at any time:

```console
$ packwrite config
Resolved configuration:
  sources: defaults -> project:/abs/packwrite.toml -> flags
{ ... }
```

## `packwrite.toml` keys

Types, defaults, and how each key maps to a CLI flag. **Active** keys change observable
behavior; **reserved** keys are parsed but not yet wired (they belong to deferred
features and currently do nothing).

### `[prompt]`

| Key | Type | Default | Flag | Status | Effect |
| --- | --- | --- | --- | --- | --- |
| `file` | string | `"MEGA_PROMPT.md"` | positional arg to `init` | active | Mega prompt path used when none is passed on the command line. |

### `[output]`

| Key | Type | Default | Flag | Status | Effect |
| --- | --- | --- | --- | --- | --- |
| `dir` | string | `"agent"` | `--output` | active | Directory the pack is written to / validated from. Must be a non-empty relative project path (maximum 4096 bytes) with no control characters, backslashes, home expansion, `.`/`..`, empty segments, or existing symlink components. Nested paths such as `"build/agent"` are allowed. |
| `overwrite` | bool | `false` | `--overwrite` | active | Allow replacing an existing pack dir (clean replace; orphans pruned). |
| `mode` | string | `"autopilot"` | — | **reserved** | Parsed but not wired (future generation-mode toggle). |

### `[model]`

| Key | Type | Default | Flag | Status | Effect |
| --- | --- | --- | --- | --- | --- |
| `provider` | string | `"deepseek"` | `--provider` | active | Selects an endpoint preset and the provider-specific API-key env var. |
| `model` | string | `"deepseek-v4-pro"` | `--model` | active | Model identifier sent to the endpoint. |
| `temperature` | number | `0.1` | `--temperature` | active | Sampling temperature. Configured values must be finite. A `--temperature` flag value must be a number in `0.0`–`2.0`; an invalid/out-of-range value fails with a clear error. |
| `timeout` | number | `120` | `--timeout` | active | Request timeout in seconds; configured values must be finite. A `--timeout` flag value must be a positive number; an invalid/non-positive value fails with a clear error. |
| `endpoint` | string | `""` | `--endpoint` | active | Explicit OpenAI-compatible chat-completions URL; overrides the provider preset. Uses HTTPS or anonymous loopback HTTP. Select a custom remote endpoint via `--endpoint`, an explicit `--config`, or global configuration. |

### `[repo_context]`

| Key | Type | Default | Flag | Status | Effect |
| --- | --- | --- | --- | --- | --- |
| `include` | string[] | see below | — | active | Top-level allow-list. When non-empty, only these top-level names are shown to the model (included directories are summarized one level deep). Empty = include everything not excluded; omitted uses the default allow-list. |
| `exclude` | string[] | see below | — | active | Names always skipped (in addition to secret-looking paths). |

Default `include`:
```toml
["README.md", "package.json", "pyproject.toml", "Cargo.toml", "go.mod", "kujo.toml", "src", "tests", "docs"]
```

Default `exclude`:
```toml
[".env", ".env.local", ".git", "node_modules", "vendor", "dist", "build", ".next", "coverage", "target", ".venv"]
```

Built-in secret names are matched case-insensitively; configured include/exclude
names remain exact and case-sensitive.

Regardless of these lists, PackWrite **always** skips secret-looking paths (`.env*`,
`*.pem`, `*.key`, `id_rsa`, `id_ed25519`, names containing `secret`/`token`, etc.) and
never sends file contents beyond a single README summary line. See [SECURITY](../SECURITY.md).

Context lists use lexical ordering and include at most 100 top-level entries and
100 children for each of at most 12 directories. Omitted entries are counted in the
model-visible summary. Skip warnings are capped at 20 with an explicit notice.
Symlink entries are excluded. The README excerpt and detected stack also honor
include/exclude rules; a README over 64 KiB is omitted with a notice before reading.
These are summary budgets, not limits on files the generated pack may describe.

### `[pack]`

| Key | Type | Default | Flag | Status | Effect |
| --- | --- | --- | --- | --- | --- |
| `min_phases` | int | `6` | — | active | Validation warns when the pack has fewer phases. |
| `max_phases` | int | `12` | — | active | Upper bound included in the model's instructions. |
| `include_deepseek_prompt` | bool | `true` | — | active | When `false`, `DEEPSEEK_START.md` is dropped from generation **and** validation. |
| `include_codex_review_prompt` | bool | `true` | — | active | When `false`, `CODEX_REVIEW_PROMPT.md` is dropped from generation and validation. |
| `include_review_checklist` | bool | `true` | — | active | When `false`, `REVIEW_CHECKLIST.md` is dropped from generation and validation. |

## CLI-only options

| Flag | Status | Effect |
| --- | --- | --- |
| `--dry-run` | active | Run the full pipeline but write nothing; print the planned files. |
| `--verbose` | active | Print extra diagnostics such as prompt size (to stdout — the runtime has no stderr); prompt content is never printed. |
| `--quiet` | active | Suppress successful `init` progress, generated-file listings, and the final summary. Errors remain visible. |
| `--json` | active for `validate`, `summary`, and `doctor` | Emit one machine-readable JSON object instead of human-formatted output. |
| `--debug` | active | Print sanitized provider/model/finish-reason/length diagnostics during `init`. |
| `--save-raw-response <file>` | active | Atomically save raw model response with owner-only permissions (warning: may contain sensitive data). Existing files and symlinks are refused. |
| `--config <file>` | active | Use a specific `packwrite.toml` instead of the one in the cwd. |
| `--run-name <name>` | **reserved** | Sets `run_name`, reserved for the deferred `compare` command. |

Wrong-but-parseable TOML types fail during configuration resolution. PackWrite does not
coerce strings such as `overwrite = "false"` into booleans or accept scalar values for
array keys.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `KUJO` | Path to the Kujo interpreter (used by `bin/packwrite`). |
| `PACKWRITE_API_KEY` | Preferred API key; checked first for every provider. |
| `DEEPSEEK_API_KEY` / `OPENAI_API_KEY` | Provider-specific fallback keys for their official HTTPS origins. |
| `PACKWRITE_FAKE_RESPONSE_FILE` | Test/offline seam: file whose contents are used as the model response. Takes precedence over the inline response; a missing/unreadable/non-file path fails without calling a provider. |
| `PACKWRITE_FAKE_RESPONSE` | Test/offline seam: inline string used as the model response. |
| `PACKWRITE_DEBUG` | If `1`/`true`/`yes`, enables `init` debug diagnostics without `--debug`. |

API keys are read from the environment **only** — never from flags or config files.

## Precedence example

```toml
# packwrite.toml
[model]
provider = "openai"
model = "gpt-5.5"
```

```bash
packwrite init MEGA_PROMPT.md --model gpt-5.5-mini
# provider = openai   (from packwrite.toml)
# model    = gpt-5.5-mini   (flag overrides packwrite.toml)
```

Known configuration sections must be TOML tables. An explicit `--config` path that
does not exist fails; absent default project/global configuration remains optional.
