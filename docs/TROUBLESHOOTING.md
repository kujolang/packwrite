# Troubleshooting

Every PackWrite error is actionable and sets a non-zero exit code (`1` operational,
`2` usage). The Kujo runtime has no stderr, so messages print to stdout with prefixes
(`error:`, `warning`, `! `, `note:`). Run `packwrite doctor` first when something is
off — it summarizes provider, endpoint, API key, and prompt/output state.

## Launcher

**`packwrite: cannot find the Kujo interpreter ('kujo').`** (exit 127)
The `bin/packwrite` wrapper can't find a Kujo binary. Set `KUJO` to its path:
```bash
export KUJO=kujo
```

## Mega prompt

**`Could not find MEGA_PROMPT.md. Pass a file path or set [prompt].file in packwrite.toml.`**
No prompt file was found. Pass one explicitly (`packwrite init path/to/prompt.md`) or set
`[prompt].file` in `packwrite.toml`.

**`Mega prompt path is a directory, not a file: ...`** — you pointed at a directory.

**`Mega prompt is empty: ...`** — the file exists but has no content.

## Repository context

**`Could not read repository context directory: …`** — check that the named directory
still exists and that your user can list it. `init` stops with exit 1 before generation,
including in quiet mode. Restore read/search permissions or explicitly exclude a
subtree that should not contribute context; unreadable included trees are not silently
omitted.

## Provider / model / endpoint

**`The selected provider/model was not available through the AI SDK (provider=…, model=…). No endpoint is configured for provider '…'.`**
The provider has no built-in preset. Use `deepseek`, `openai`, or `local`, or set
`--endpoint` / `[model].endpoint` to an OpenAI-compatible chat-completions URL.

**`… '…' is not supported natively. Set --endpoint … to an OpenAI-compatible gateway URL.`**
You selected a provider whose native API isn't OpenAI-compatible (e.g. `anthropic`).
The adapter only speaks the OpenAI chat protocol. Point `--endpoint` at a compatible
gateway. See the README's *Model / provider selection* section.

**`… The AI SDK request failed.` / `… The AI SDK call failed.` / `The AI SDK returned an empty response.`**
The request reached the adapter but failed. Check the endpoint URL, that
`PACKWRITE_API_KEY` (or a provider key) is exported, network access, and that the model
name is valid for that endpoint. `packwrite doctor` shows whether a key is detected.
Provider error bodies are not echoed because they are untrusted and may contain
sensitive or terminal-active data.

**`The configured endpoint must use http:// or https://.` / `…must not contain embedded credentials.`**
Use a plain OpenAI-compatible HTTP(S) endpoint. Keep credentials in the documented
environment variables, not in URL userinfo.

## Model response

**`The model response could not be parsed into files.`** (with a parenthetical reason)
The model didn't return the expected JSON manifest. Common causes and fixes:

| Reason | Meaning | Fix |
| --- | --- | --- |
| `(invalid JSON)` | Not parseable as JSON. | Lower `--temperature`; try another model; retry. |
| `(expected a JSON object)` | Top-level wasn't an object. | Same as above. |
| `(missing "files" array)` | No `files` key. | The model ignored the format; retry / different model. |
| `("files" must be a non-empty array)` | Empty `files`. | Retry; check the mega prompt isn't empty. |
| `(file entry N missing path/content)` | An entry lacked `path` or `content`. | Retry. |
| `(file entry N path/content not strings)` | Wrong types. | Retry. |

Responses larger than 16 MiB, manifests with more than 512 files, individual generated
files larger than 2 MiB, total generated content larger than 16 MiB, and paths longer
than 4096 bytes are rejected with explicit safety-limit errors.

PackWrite strips code fences and can extract one obvious top-level JSON object from
surrounding prose. If parsing still fails, the error now includes sanitized diagnostics:

- provider and model
- response length and emptiness
- first/last 500 characters (sanitized)
- `finish_reason` and a truncation hint when `finish_reason=length`

Use these to tell whether the response was truncated, wrapped, or not emitted in JSON mode.
For quick local diagnostics, run:

```bash
PACKWRITE_DEBUG=1 packwrite init MEGA_PROMPT.md --provider deepseek --model deepseek-v4-pro
```

To persist the raw response for offline debugging, use `--save-raw-response <file>`.
This is opt-in because raw content may contain sensitive data.

## Writing the pack

**`Refusing to overwrite existing agent directory. Use --overwrite to replace it.`**
An output dir already exists. Re-run with `--overwrite` (a clean replace that prunes
stale files) or set `[output].overwrite = true`. Use a different `--output` dir to keep
both.

**`Unsafe manifest path (absolute|traversal): …` / `Manifest path escapes output dir '…': …`**
The model proposed writing outside the output directory. PackWrite refuses and writes
nothing. This is a safety guard; retrying usually yields a clean manifest.

**`Unsafe output dir …`**
The configured `[output].dir` / `--output` value is absolute, empty, traversing, or
ambiguous, contains unsupported control/separator characters, or crosses an existing
symlink component. Use a relative project path such as `agent` or `build/agent`.

**`error: refusing to overwrite or follow a symlink for raw response file: …`**
Choose a new path for `--save-raw-response`. Raw-response capture deliberately never
overwrites an existing file and creates successful saves with mode `0600`.

**`Manifest validation failed: secret-looking path is not allowed: …`**
The model tried to generate a file path that looks like a secret (`.env`, key material,
or names containing `secret`/`token`). PackWrite rejects it before dry-run or write
success is reported.

**`Could not read existing pack directory: …` / `Could not read output parent directory: …`**
The writer cannot enumerate files needed for overwrite accounting or stale-workdir
cleanup. Restore read/search permissions and retry. The command returns exit 1;
when overwrite accounting fails, the owned stage is removed and the old pack is
preserved.

If PackWrite reports that it wrote the pack but could not release the output
lock, validate the written pack and inspect the lock before retrying. The lock
can still block later writes even though the pack is complete.

## Validation

`packwrite validate` (and the validation step of `init`) reports **errors** (the pack is
unusable) and **warnings** (quality concerns). Errors fail the command; warnings don't.

**`Output pack directory not found: …`** — no pack at the resolved `--output` dir. Run
`init` first, or point `--output` at the right directory.

**`Could not read pack directory: …`** — a pack directory could not be enumerated.
Check that it still exists and that your user has read/search permission. Validation
and summary return exit 1; `--json` retains the normal error envelope. An unreadable
`phases` directory reports a phase count of 0 alongside the validation errors.

**`Missing required file: agent/X`** — a required file is absent. Note that the
`[pack].include_*` toggles control which prompt files are required.

**`Validation failed: TODO.md references missing phase file agent/phases/X`** — the
`TODO.md` links a phase file that doesn't exist. Re-run `init`, or add/rename the file.

**`Phase X missing section: ## …` / `Phase X has no acceptance criteria checkboxes`** — a
phase file is missing a required heading or any `- [ ]` items. Re-`init` or edit the file.

**`HANDOFF.md missing expected section: …` / `DECISIONS.md missing expected section: …`**
A structured file is missing an expected section. Re-`init` or edit.

**Common warnings** (safe to ship, worth a look): phase count below
`[pack].min_phases`; thin acceptance criteria; a phase missing a recommended section
(`Read before starting`, `Implementation notes`, `Suggested checks`, `Handoff
requirements`); `DEEPSEEK_START.md` lacking an autonomy cue; `CODEX_REVIEW_PROMPT.md`
lacking score/repair cues; potential placeholder text.

## Commands

**`error: '<cmd>' is planned for a future version and is not implemented yet.`** (exit 2)
`compare` and `repair-pack` are recognized but not implemented yet.

Use `packwrite summary` for a read-only status report. `packwrite summary --json`,
`packwrite validate --json`, and `packwrite doctor --json` emit one JSON object for
automation; `doctor --strict --json` preserves strict non-zero exit behavior.

**`error: unknown command '<cmd>'`** (exit 2) — typo or unsupported command. Run
`packwrite help`.

**`error: unknown prompt target '<x>'. Valid targets: deepseek, codex-review`** — only
`deepseek` and `codex-review` are valid for `packwrite prompt`.

## Config

**`Could not parse TOML config at <path>` / `Config at <path> did not parse to a table`**
Your `packwrite.toml` (or global config) is malformed. Validate the TOML syntax. Use
`packwrite config` to see which sources were loaded.

**`Invalid configuration: …`**
The TOML parsed, but a known key has the wrong type or range. Booleans must be TOML
booleans, include/exclude values must be string arrays, numeric model fields must be in
range, and phase bounds must be positive integers with `min_phases <= max_phases`.

**`Invalid --temperature value '<x>': expected a number …` / `… must be between 0.0 and 2.0.`**
`--temperature` must be a number in `0.0`–`2.0` (e.g. `0.1`).

**`Invalid --timeout value '<x>': expected a positive number …` / `… must be greater than 0 seconds.`**
`--timeout` must be a positive integer number of seconds (e.g. `120`).

## CI / health checks

**`doctor: <n> blocking issue(s) found (strict mode):`** (exit 1) — `packwrite doctor
--strict` exits non-zero when a blocker would stop `init`: no resolvable endpoint, no
API key in the environment, or a missing, empty, unreadable, or non-file mega prompt.
JSON output uses `prompt_status: "invalid"` for a present but unusable prompt.
Plain `packwrite doctor` reports these blockers with exit `0`; use `--strict` in CI
gates. Configuration and unsafe-output errors remain operational failures.

## Still stuck?

Run with `--verbose` for extra diagnostics, confirm `kujo check` passes on a dev build,
and see [CONTRIBUTING.md](../CONTRIBUTING.md) for the runtime quirks. For a suspected
security issue, follow [SECURITY.md](../SECURITY.md) instead of opening a public issue.
