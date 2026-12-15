# ffmpeg-skill execution contract

`ffmpeg-skill contract --json` (or `python3 scripts/_contract.py --json`) prints the
machine-readable contract: tools, what each needs/takes/writes, verification,
dry-run, input preservation, repeatability. A planning agent consumes it instead
of `SKILL.md`. About 950 KB, almost all `tools`: 41 tools and one alias (`crop`).
`--tool NAME` (repeatable; `cut` or `cut.py`) keeps only the named tools, in order,
every other key as it is (55–85 KB for one tool); an unknown name is refused
(exit 2) with the list; `doctor` does not take the flag.

Derived from the code: tool list = `scripts/` files not starting with `_`; each
`input_schema` from its `argparse` parser; role/components/verification policy
from `scripts/_contract.py`, all checked by `tests/test_contract.py`. Entry
point; detail files at the end.

## Versions

| Field | Meaning | Changes when |
|---|---|---|
| `contract_version` | shape of this document (`2.0`) | a key is renamed, removed or changes meaning |
| `skill.version` | the npm / package.json version (`4.40.16`) | any release |

Adding a tool/flag keeps `contract_version`; a breaking ToolSpec change bumps it.
Pin on `contract_version` and on an npm version or git tag, not `main`.

## Stability guarantee (4.x)

1.0.0 was published 2026-09-11 by accident (kept, not burned); from 1.0.3 it is
the promise it implies. 2.0.0 (2026-09-22), 3.0.0 and 4.0.0 are the deliberate
breaks (below; full tables in `contract.detail-versions.md`).

By `stability`: **`stable`** = 12 core tools (`render`, `look`, `caption`,
`export`, `check`, `fit`, `cut`, `audio`, `loudness`, `graphics`, `silence`,
`probe`; MCP default list), promised for all of 4.x; **`beta`** = other 29 and
`crop`, except an argument/output key may change in a minor after one minor in
`deprecated`. Names are not removed in 4.x; beta→stable in a minor, stable
never→beta before 5.0.

The promise: tool ids/script names never removed or renamed; CLI arguments never
removed, renamed or made newly required (optional ones may be added); `--json`,
`contract --json` and `doctor --json` keys never removed or retyped (new keys may
be added); exit codes unchanged (0 success, 1 failure incl. ffmpeg, 2
unknown/undecidable in `doctor`, 124 timeout, 127 missing tool, 128+signal);
`contract_version` unchanged; MCP names/`inputSchema` properties derive from the
above; behaviour changes only to fix a defect or track FFmpeg, with a CHANGELOG
line. Owner-decided exception (2026-11-27, #681): `join.py` joins end to end with
no `--transition` (to 4.17.0 default was 0.5 s `fade`; `--transition fade`
reproduces it, `--duration` alone refused); `render.py` keeps its fade default.
Not covered: `--help`/stderr wording, `details`/`notes` free text, internals,
evals, `.claude/` skills. Enforced by the frozen MCP snapshot test.

## Deprecation policy

Three steps, never one: (1) deprecate in a minor — old form works, stderr warning
naming the replacement, CHANGELOG "deprecated", `--help` `(deprecated: use ...)`;
(2) keep at least two further minors or 90 days, whichever longer; (3) remove only
in the next major, under "Removed" with the deprecating version. A
behaviour-changing defect fix is a patch + CHANGELOG line, not a deprecation.

`deprecated`/`removed` list one entry per thing (`what`, `since`, `replacement`,
`removed_in`, `where`: `cli`/`json`/`mcp`/`behaviour`). Currently deprecated:
**running on Python 3.10** (since 4.38.0, `removed_in: 5.0.0`, #838; works through
4.x with a warning naming Python 3.11+). Floors since 3.0.0: Python 3.10+, FFmpeg
6.1+ — a readable older ffmpeg/ffprobe is refused (`kind: missing_tool`,
`error.reason: ffmpeg_unsupported`; unreadable git/vendor builds are not),
`doctor` reports `unsupported`/`ok: false`. A major beating step 2 fails tests
unless waived here:

**2.0.0 waived the 90-day half of step 2.** From 1.10.0 (2026-09-13); earliest
2026-12-12, decided 2026-09-22 not to wait; sixteen minors carried them, each with
a 1.x opt-in, and `result_v2` promotion was withdrawn instead.
**3.0.0 waived the 90-day half of step 2.** From 2.10.9 (2026-10-22) and 2.14.0
(2026-10-24); earliest 2027-01-22; ten minors carried both.

## What 2.0 changed

`removed` is this table's machine-readable form.

| What changed in 2.0.0 | Deprecated in | Behaviour; migrating from 1.x |
|---|---|---|
| `--crf` alias of `--quality` (`export.py` keeps `--crf`) | 1.10.0 | removed; pass `--quality` (defaults 18, `proxy.py` 30) |
| `json`/`progress` in MCP `inputSchema` | 1.10.0 | left out, transport sets them; sending them is not refused |
| `probe` `hdr` = BT.2020 *or* PQ/HLG | 1.10.0 | `hdr` only PQ/HLG/Dolby Vision; old meaning `bt2020_or_hdr` |
| overwriting output with only a warning | 1.10.0 | refused unless `--overwrite`; `FFMPEG_SKILL_NO_OVERWRITE` inert |
| `result_v2` key, `FFMPEG_SKILL_RESULT_V2` | 1.10.0 | removed; flat top-level keys stay, `--json-brief` for short form |

## What 3.0 changed

| What changed in 3.0.0 | Deprecated in | Behaviour; migrating from 2.x |
|---|---|---|
| running on FFmpeg 5.x | 2.14.0 | floor `>=6.1`, older readable versions refused; install 6.1+ |
| running on Python 3.9 | 2.10.9 | floor `>=3.10 (standard library only)` |
| `cut.py` defaults | decided in 2.x | edit list kept, SDR HEVC stays HEVC, `--vfr-guard sampled`; restore `--no-edit-list`/`--no-keep-hevc`/`--vfr-guard average` |
| `cut.py` `precision`/`keyframe_snapped` | decided in 2.x | `precision` = least exact segment's; `keyframe_snapped` = `start_snapped`; copy-end-to-end is `reencoded: false` |

## What 4.0 changed

Waited for a major (#632); none removes a tool, flag or output key.

| What changed in 4.0.0 | Behaviour; migrating from 3.x |
|---|---|
| promise split by tool | 12 core `stable`, 29 `beta`; pin a version for beta arguments |
| `export.py` video delivery missing a required property (#620) | exit 1 `kind: verification`, file kept; loudness miss still exit 0, `verified: false` |
| `fit.py --duration` factor >1.15 or <1/1.15 (#582) | refused `error.reason: fit_method_required`; pass `--method speed`/`trim` |
| delivery templates (#575) | template check runs `check.py --content`; opt out `"check": {"content": false}` |
| `export.py` preset missing platform loudness (#579) | corrected by default; `--no-normalize` to only report |
| `join.py --copy` AAC drift >50 ms (#610) | refused `error.reason: join_copy_mismatch`; drop `--copy` |
| `--transcribe`, auto, no language, only English-only Parakeet | refused `error.reason: english_only` (`engine_failed` if Whisper ran and failed); name language/install Whisper/multilingual Parakeet |
| empty/directory/non-media/unreadable input, unknown output extension (#558) | `kind: input`, `error.reason` `input_empty`, `input_is_directory`, `input_not_media`, `input_permission_denied` or `output_extension_unknown` |

## Skill

```json
{
  "contract_version": "2.0",
  "deprecated": [{"what": "running on Python 3.10 (the requirements.python floor)", "since": "4.38.0", "replacement": "Python 3.11 or later…", "removed_in": "5.0.0", "where": "behaviour"}],
  "removed": [{"what": "...", "since": "1.10.0", "replacement": "...", "removed_in": "2.0.0", "where": "cli | json | mcp | behaviour"},
              {"what": "running on FFmpeg 5.x (the requirements.ffmpeg floor)", "since": "2.14.0", "replacement": "FFmpeg 6.1 or later; ...", "removed_in": "3.0.0", "where": "behaviour"}],
  "skill": {"id": "ffmpeg-skill", "version": "4.40.16", "execution_mode": "local", "kind": "execution",
            "entrypoints": {"cli": "...", "mcp": "...", "contract": "...", "doctor": "..."},
            "not_provided": ["AI reasoning", "decisions", "production plans", "project IR", "approvals", "network access", "transcription engine"]},
  "requirements": {"python": ">=3.10 (standard library only)", "ffmpeg": ">=6.1", "ffprobe": ">=6.1"},
  "execution": {"shell": false, "arbitrary_executables": false, "network": false,
                "model_downloads": {"when": "...", "in_process": {"faster-whisper": "..."},
                                    "child_process": {"parakeet-mlx": "...", "openai-whisper": "..."},
                                    "none": ["whisper.cpp", "parakeet.cpp"], "offline": "..."},
                "input_mutation": false}
}
```

Execution skill only: no reasoning, planning, decisions or project model.

## ToolSpec

Per tool under `tools`, sorted by id: `examples`,
`role`, `capabilities`, `inputs`/`outputs`, `input_schema`, `output_schema`,
`supports_dry_run`/`dry_run`, `supports_json`, `supports_json_brief`,
`mutates_input` (always `false`), `stability`, `produces_artifact`,
`verification`, `requires_visual_verification`, `unverified_properties`,
`reencodes_video`/`reencodes_audio`, `audio_only`, `video_required`,
`deterministic_inputs`, `idempotency_hint`, `mcp`, `alias_of`. Meanings,
`provides`, `capability_map`: [contract.detail-tool-spec.md](../contract.detail-tool-spec.md).

### Aliases

A folded tool keeps script/CLI/MCP name/schema (`alias_of`), excluded from count
and `tools/list`; `tools/call` still runs it. The alias: `crop.py --x X --y Y
--width W --height H` = `fit.py --rect W:H:X:Y`; centred box without `--x/--y`.

### Roles

Exactly one row per tool (test-checked against `contract --json`).

| Role | Tools |
|---|---|
| `analysis` (measures, writes no media) | cropdetect, probe, scenes (`--sheet` draws a contact sheet PNG, `--edl` writes a text list) |
| `analysis_and_execution` (measures by default or with a flag, can also write) | loudness (`--measure-only`), silence (`--list`), sync (offset JSON without `-o`) |
| `execution` (writes a new artifact) | audio, background, batch, broll, caption, color, crop, cut, deinterlace, denoise, export, fit, freeze, graphics, grid, insert, join, loop, metadata, multicam, overlay, pad, proxy, redact, render, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform |
| `verification` (checks or shows an artifact) | check, look, report, verify |

### Verification policy

"Probe first, verify last", per tool:

| Tool | After it wrote an artifact, run |
|---|---|
| audio, batch, cut, metadata, silence, sync | probe |
| export, loudness | probe, check |
| background, broll, caption, color, crop, deinterlace, denoise, fit, freeze, graphics, grid, insert, join, loop, multicam, overlay, pad, proxy, redact, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform | probe, look |
| render | probe, check, look |
| check, cropdetect, look, probe, report, scenes, verify | nothing (they measure or are the verification) |

`requires_visual_verification` is `true` exactly for the tools whose row above names `look`
(per tool, not per run). `check` rows/`--content`/`--compare`/`--levels` and
`batch` artifact rules: tool-spec detail.

### Dry run

Under `--dry-run` a tool prints the command lines it would run, reports `dry_run: true`, writes no artifact and never reports an output probe, with these exceptions: `probe` and `check` are read-only (ffprobe still runs; `probe` decodes only with `--analyze`), and `sync`, `multicam`, `scenes`, `cropdetect`, `report`, `silence`, `loudness`, `stabilize`, `overlay`, `metadata`, `cut`, `render` and `batch` still run their ffmpeg/ffprobe measurements where the analysis is the job or a stage/step is itself a dry run (only the artifact, including side files, is skipped), while `verify` does not support dry-run at all (its steps run, and its document says `dry_run: false`); the per-tool `dry_run` field is the authority, and a usage-record line under `FFMPEG_SKILL_USAGE_LOG` is the one file a dry run may append. Semantics, `--codec`/`--quality`/colour, `--hw`, `FFMPEG_SKILL_ENCODE`, `--plan`: [contract.detail-dry-run.md](../contract.detail-dry-run.md).

### Repeatability

No state or randomness; `deterministic_inputs` false only for `verify`/`cropdetect`.
`idempotency_hint`: `bit_exact` probe/check/scenes/look/metadata/background;
`content_equivalent` encoding tools, cut, sync, report; `cached` batch (render
only with `--cache DIR`, hint unchanged); `environment_dependent` verify/cropdetect.
Under `--hw`/`FFMPEG_SKILL_HW=1` treat results as `content_equivalent` at best.

## Delivery table and templates

`scripts/_platforms.py` is the one delivery table (`tiktok`, `reels`, `shorts`,
`youtube`/`-hdr`/`-av1`, `x`, `linkedin`, `facebook`, `podcast`,
`broadcast`/`custom`): frame, fps, spec, safe zones, captions, preset, check
platform, one alias map (`yt`, `ig`, `twitter`, `fb`). Templates set
`check.content: true`; content FAIL keeps the file, `kind: verification`.
Detail: [contract.detail-delivery.md](../contract.detail-delivery.md).

## Capabilities

`doctor --json`: capabilities (`ffmpeg`, `ffprobe`, `encoder:`/`decoder:`/`filter:`/
`bsf:`, `external:whisper`/`parakeet`), detection
(`available`/`missing`/`unknown`, unknown folds into neither), per-tool `usable`,
`unsupported`, `covered_by`, binary paths, `ffmpeg_license`, `ffmpeg_tested`,
`gpu_encoders`, `hw`, `fonts` (incl. `fonts.scripts.vi`, emoji probe). Exit 0 all
required available, 1 missing/below floor, 2 only unknown; `ok` only for 0. No
environment values beyond lists/versions/paths — read a pasted `doctor` first.

`ffmpeg_security` compares versions with hand-maintained high-severity CVEs from
<https://ffmpeg.org/security.html>, checked 2026-10-22 (`source`/`checked`;
nothing fetched): CVE-2026-8461 ("PixelSmash", CVSS 8.8; fixed 8.0.3/8.1.2/9.0).
Older versions warn (a distro may have backported); never affects `ok`/`usable`/exit.

Whisper/Parakeet are optional for `--transcribe`, never a dependency; audio is
never uploaded and the skill's own code opens no network connection, but engines
may fetch model weights first use — parakeet-mlx/openai-whisper in child processes,
and faster-whisper is a Python library the skill runs inside its own process, so
its download comes from the skill's process (`HF_HUB_OFFLINE=1` for cache);
`execution.model_downloads` states this per engine. Detail:
[contract.detail-capabilities.md](../contract.detail-capabilities.md).

## Invocation

Structured arguments are canonical: positionals in `input_schema.positional`
order, `key` → `--key` (`_` → `-`), booleans bare, arrays repeated, `output` → `-o`,
`loudness.lufs` → `-I`, `--json` appended except `probe`/`look`. Values starting
with `-` go as `--long-flag=value`; dash positionals follow `--`. MCP raw
`{"argv": [...]}` is `canonical: false`, bound to the named script. No shell, no
string evaluation; only the named script, `ffmpeg`, `ffprobe`, inputs with
`-protocol_whitelist file`. `FFMPEG_SKILL_ROOTS` confines inputs/outputs
(`path_outside_roots`, dry runs included; temp/`templates/` allowed, fonts unchecked).

## JSON output

Success: `output_schema` document, `status: "completed"`, `output`, `dry_run`,
`commands`, output `probe` when written; `wrote` gives length/frame/rate/
picture/sound. `verified` requires probe + every step passing; `lossless` only
traced stream-copy, no re-encode. Dry runs: both false, measurements null.
Non-finite numbers become `"-inf"`/`"inf"`/`null`. `verify_output` decides:
exists, non-empty, probes with a stream, else `kind: output`.

Failure (non-zero; 127 missing ffmpeg/ffprobe), stderr plus `--json` stdout:

```json
{"status": "failed", "exit_code": 1,
 "error": {"kind": "input | ffmpeg | output | missing_tool | timeout | verification | interrupted", "message": "...",
           "code": "INPUT_INVALID | DEPENDENCY_MISSING | FFMPEG_EXECUTION_FAILED | OUTPUT_INVALID | TIMEOUT | VERIFICATION_FAILED | INTERRUPTED | INTERNAL_ERROR",
           "retryable": false,
           "hint": "optional: what to change", "reason": "optional, on a refusal: a code from error_reasons",
           "details": {"path": "optional, with reason: the facts the message is written from"}},
 "commands": ["ffmpeg ..."]}
```

`code` relabels `kind`; `retryable` always `false` today. Refusals carry
`error.reason`/`error.details` (no prose parsing); child reasons are forwarded.
`diagnostics` records a run's own decisions. Unmeasurable steps fail with a
`reason`, never absent; `unverified` must travel with any passed-on verdict.
XMEML carries the cut, constant speed, video dissolves, linked clip audio, music
and markers, and its `notes` says when sound on only one side of a dissolve is cut.
Keys, refusals, diagnostics, audit/usage: detail files below.

## MCP relationship

`mcp/server.py` is a transport: argparse → input_schema → contract → `tools/list`;
a changed script changes the surface with no `mcp/` edit. Progress, translation,
annotations (`readOnlyHint` probe/check/cropdetect; `destructiveHint` otherwise):
[contract.detail-mcp-pacing.md](../contract.detail-mcp-pacing.md).

### Default `tools/list` surface: core 12, opt-in for all 41

Default is the core dozen (`render`, `look`, `caption`, `export`, `check`, `fit`,
`cut`, `audio`, `loudness`, `graphics`, `silence`, `probe`), not all 41. Every
tool and `crop` stays callable via `tools/call`; the contract describes all 41
and the alias. `FFMPEG_SKILL_MCP_FULL=1` lists all 41 (no alias);
`FFMPEG_SKILL_MCP_TOOLS=probe,cut,…` a named subset in contract order (unknown:
`tools/list` error; full wins). `prompts/list`/`get`: five recipes (`reel`,
`podcast`, `multicam`, `delivery_check`, `hdr`); bad argument/prompt/JSON line
are JSON-RPC errors.

## Consuming the contract from an agent

1. Run `contract --json` once; register skill `skill.id`, tools by `id`.
2. Resolve `capabilities.required` against `available`.
3. Pick by `role`, `inputs`/`outputs`, `video_required`, `audio_only`.
4. Build from `input_schema`/mapping; plan `--dry-run`.
5. Run, parse `output_schema`, run `verification.tools` (+ `look` when
   `requires_visual_verification` and video present).

Measurement documents are this skill's shapes; convert in the adapter. Where
things live: `scripts/_platforms.py`, `templates/*.json`, `scripts/_contract.py`
(generator), `bin/install.js`, `tests/test_contract.py`, `evals/contract/`.

### Pacing profiles and the independent master gate

`silence.py --extract-profile` writes `pacing-profile@1` (presets `sns-short`/
`youtube-talk`/`podcast-natural`: 90/180, 240/400, 500/950 ms target/maximum
pauses); `--profile` + `--protect-ranges` applies it; `verify.py` recomputes from
source and apply gates on a staged master before publishing — failure exits
nonzero, destination untouched. Detail: MCP/pacing detail file.

## Detail Files

Open with `muse.read` only for the named question.

- [contract.detail-versions.md](../contract.detail-versions.md) — stability, deprecation, major-change tables in full.
- [contract.detail-tool-spec.md](../contract.detail-tool-spec.md) — ToolSpec fields, `batch`, `check` rows, `provides`, `capability_map`.
- [contract.detail-dry-run.md](../contract.detail-dry-run.md) — dry-run, codec/colour/hw, encode policy, plans.
- [contract.detail-delivery.md](../contract.detail-delivery.md) — platform table, presets, templates.
- [contract.detail-capabilities.md](../contract.detail-capabilities.md) — `doctor`, fonts/emoji, ASR routing/downloads.
- [contract.detail-json-keys-1.md](../contract.detail-json-keys-1.md) — result keys 1.13–1.17.
- [contract.detail-json-keys-2.md](../contract.detail-json-keys-2.md) — result keys 1.17.1–1.18.
- [contract.detail-json-keys-3.md](../contract.detail-json-keys-3.md) — result keys after 2.2.2.
- [contract.detail-json-keys-4.md](../contract.detail-json-keys-4.md) — result keys 2.18–2.22.1, `unverified`.
- [contract.detail-json-keys-5.md](../contract.detail-json-keys-5.md) — result keys after 3.1.8, alpha path.
- [contract.detail-json-results-1.md](../contract.detail-json-results-1.md) — refusals, success/failure, error reasons.
- [contract.detail-json-results-2.md](../contract.detail-json-results-2.md) — `source_carry`, `diagnostics`, audit/usage.
- [contract.detail-mcp-pacing.md](../contract.detail-mcp-pacing.md) — MCP translation/annotations/prompts; pacing in full.
