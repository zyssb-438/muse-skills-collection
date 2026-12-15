# ffmpeg-skill contract detail: stability, deprecation, what each major changed

Detail for `docs/contract.md`; part of the same contract.

## Stability guarantee (4.x)

1.0.0 was published on 2026-09-11 (by accident: see CHANGELOG.md's 1.0.0 entry; the number
is kept rather than burned). From 1.0.3 on, the number is treated as the promise it implies;
2.0.0 (2026-09-22) is the first deliberate break, listed under "What 2.0 changed" below,
3.0.0 the second ("What 3.0 changed") and 4.0.0 the third ("What 4.0 changed").

4.x splits the promise by tool. Each tool's `stability` in `contract --json` says which half it is
under:

- **`stable`**: the 12 core tools (`render`, `look`, `caption`, `export`, `check`, `fit`, `cut`,
  `audio`, `loudness`, `graphics`, `silence`, `probe`; the MCP server's default `tools/list`). The
  table below holds for them for the whole of 4.x, as it held for every tool in 3.x.
- **`beta`**: the other 29 (and the `crop` alias). The same table holds, except that an argument or an output key may be
  removed, renamed or made required in a minor release after it has been listed in `deprecated`
  for one minor release (not the three steps below). Tool names and script names are not
  removed in 4.x.

A beta tool becomes stable in a minor release, with a CHANGELOG line; a stable tool does not
become beta before 5.0.

| Surface | Promise |
|---|---|
| Tool ids (`ffmpeg-skill/<name>`) and script names | never removed or renamed |
| CLI arguments (`argparse` dests, flags, positionals) | never removed, renamed, or made newly required; new optional arguments may be added |
| `--json` output keys, and the keys of `contract --json` / `doctor --json` | never removed or given a different type; new keys may be added |
| Exit codes (0 success, 1 failure incl. ffmpeg failures, 2 unknown/undecidable in `doctor`, 124 timeout, 127 missing tool, 128+signal interrupted) | unchanged |
| `contract_version` (`2.0`) | unchanged; a ToolSpec shape change is a major |
| MCP `tools/list` names and `inputSchema` property names | derived from the above, so covered by the same promise |
| Behaviour of a tool for the same input and arguments | may change only to fix a defect or to track an FFmpeg change, and every such change gets a CHANGELOG line |

One behaviour change in 4.x is the owner's decision rather than a defect fix (2026-11-27, #681):
`join.py` (a `beta` tool) joins end to end when no `--transition` is given, the clips' summed
length; up to 4.17.0 its default was a 0.5 s `fade`. `--transition fade` writes what the old default
wrote, and `--duration` without a transition is refused (`kind: input`) instead of ignored.
`render.py` projects keep their 0.5 s fade default and render as before.

Not covered: the exact wording of `--help` text, descriptions, stderr messages, and the
`details`/`notes` free-text fields of JSON output; the internals under `scripts/_*.py`;
the evals harness; the development skills under `.claude/`.

The promise is enforced, not remembered: `tests/test_contract.py`'s
`test_mcp_tool_surface_matches_the_frozen_1x_snapshot` pins every tool's argument names and
which are required against `tests/fixtures/mcp_tools.json`. A removal, rename or newly
required argument fails CI; an addition fails until the snapshot is regenerated
(`UPDATE_MCP_SNAPSHOT=1 python3 tests/test_contract.py`), so the diff of the fixture shows a
reviewer exactly what grew.

## Deprecation policy

Something that has to go (an argument superseded by a better one, an output key that turned
out to be misleading) is retired in three steps, never in one:

1. **Deprecate** in a minor release: the old form keeps working unchanged, a one-line warning
   naming the replacement is printed to stderr when it is used, the CHANGELOG entry says
   "deprecated", and `--help` marks it `(deprecated: use ...)`.
2. **Keep** it for at least two further minor releases or 90 days, whichever is longer.
3. **Remove** it only in the next major, listed in that release's CHANGELOG under
   "Removed", together with the version that first deprecated it.

A defect fix that changes behaviour is not a deprecation: it ships in a patch with a
CHANGELOG line, and if the old behaviour was something a caller could reasonably have relied
on, the line says so.

`contract --json` carries a top-level `deprecated` list, next to `contract_version`: one entry per
thing the next major removes (or, for a beta tool's argument, the next minor), `{"what", "since", "replacement", "removed_in", "where"}` with `where`
naming the surface (`cli`, `json`, `mcp`, `behaviour`). It was empty in 2.0.0, and it is empty again
in 3.0.0: its two 2.x entries, **running on Python 3.9** (`since: 2.10.9`) and **running on
FFmpeg 5.x** (`since: 2.14.0`), were settled by 3.0.0 and moved to `removed`
(`removed_in: 3.0.0`). The 2.x warning lines are gone with them. From 4.20.2 to 4.22.0 it listed `overlay.py --emoji-assets`,
`--emoji-scale` and `--emoji-max` (the beta rule): overlay draws text with drawtext and never read them, so
each parsed, did nothing and said so with the warning `deprecated_option` (#749); 4.22.3 removes them, and
overlay.py now refuses them as unknown options. Since 4.38.0 it lists **running on Python 3.10**
(`removed_in: 5.0.0`, #838): a 3.10 interpreter keeps working through 4.x, and `doctor` and the `npx`
installer print one warning line naming Python 3.11+. 3.0.0 requires Python 3.10+ and
FFmpeg 6.1+: every tool refuses an `ffmpeg`/`ffprobe` whose version it can read as older than 6.1
(`kind: missing_tool`, `error.reason: ffmpeg_unsupported`; a git or vendor build whose version is
unreadable is not refused), `doctor` names an unsupported Python or FFmpeg in `unsupported` and
reports `ok: false`, and the `npx` installer skips a Python older than 3.10 and prints the same
"not supported" line for an older FFmpeg.
`tests/test_contract.py` refuses a package.json major bump that still lists an entry that major should remove, or that
comes before step 2's window has passed -- unless the waiver is written here, as 2.0.0's and 3.0.0's are.

**2.0.0 waived the 90-day half of step 2.** Its deprecations date from 1.10.0 (2026-09-13), so
the policy's earliest 2.0.0 was 2026-12-12; on 2026-09-22 the maintainer decided not to wait.
The other half held with room to spare: sixteen minor releases (1.11-1.26) carried every one
of them, each already had a 1.x opt-in to the 2.0 behaviour (`--quality`,
`FFMPEG_SKILL_MCP_LEAN=1`, `hdr_signal`, `FFMPEG_SKILL_NO_OVERWRITE=1`), and the one change a
caller could not have prepared for mechanically -- promoting `result_v2` -- was withdrawn
rather than shipped early (below).

**3.0.0 waived the 90-day half of step 2.**

Its deprecations date from 2.10.9 (2026-10-22, Python 3.9) and 2.14.0 (2026-10-24, FFmpeg 5.x), so
the policy's earliest 3.0.0 was 2027-01-22; the maintainer decided not to wait. The other half held:
ten minor releases (2.15-2.24) carried both deprecations, and each had a way to prepare -- run
Python 3.10+ and FFmpeg 6.1+. The `cut.py` defaults that changed in 3.0 were not deprecations but
decisions recorded in 2.x (`docs/design-decisions.md`), and each already had an opt-in flag in 2.x
(`--edit-list`, `--keep-hevc`, `--vfr-guard sampled`).

## What 2.0 changed

`contract --json`'s `removed` list is the machine-readable form of this table, one entry per
change with the version that deprecated it.

| What changed in 2.0.0 | Deprecated in | 2.0 behaviour | Migrating from 1.x |
|---|---|---|---|
| `--crf` as an alias of `--quality` on every re-encoding tool that takes `--quality` (`export.py` keeps `--crf`: its preset chooses the encoder) | 1.10.0 | removed; `--quality N` defaults to what `--crf` did (18, `proxy.py` 30) | Pass `--quality` where you passed `--crf`; `--crf` is now an unknown argument |
| `json` and `progress` in the MCP `inputSchema` | 1.10.0 | left out of every schema (as `FFMPEG_SKILL_MCP_LEAN=1` did); the transport sets them itself | Nothing: a client that still sends them is not refused |
| `hdr` in `probe` meaning "BT.2020 primaries *or* a PQ/HLG transfer" | 1.10.0 | `hdr` is true only for PQ / HLG / Dolby Vision, equal to `hdr_signal` (kept); `bt2020_or_hdr` carries the 1.x meaning, and every editing tool still routes on it | Key on `bt2020_or_hdr` where you meant the old `hdr` (e.g. "needs the 10-bit path"); `hdr_format` still names `BT.2020 SDR` |
| Overwriting an existing output with only a warning | 1.10.0 | refused (`kind: input`, before anything runs, dry runs included) unless `--overwrite` | Pass `--overwrite` where a replacement is intended; `FFMPEG_SKILL_NO_OVERWRITE` no longer does anything |
| The `result_v2` preview key and `FFMPEG_SKILL_RESULT_V2` | 1.10.0 (the v1 keys it was to replace) | removed; the top-level keys are the 2.0 shape, unchanged | Read the top-level keys; `--json-brief` for a short document |

The v1 success keys were deprecated in 1.10.0 in favour of `result_v2`. 2.0 withdrew that
deprecation instead: `result_v2` decided whether a key landed in `metrics` or in `details` by its
value (a number went to `metrics`, the same key holding `null` went to `details`), so a caller
could not know where to look without knowing the value first, and every consumer of every tool's
JSON would have been rewritten for that. The flat keys, typed per tool in `output_schema`, stay.

## What 3.0 changed

`contract --json`'s `removed` list carries the two floor changes (`removed_in: 3.0.0`); the
`cut.py` rows were decided in 2.x and recorded in `docs/design-decisions.md` ("Decided for 3.0").

| What changed in 3.0.0 | Deprecated in | 3.0 behaviour | Migrating from 2.x |
|---|---|---|---|
| Running on FFmpeg 5.x (`requirements.ffmpeg` `>=5.0`) | 2.14.0 | `requirements.ffmpeg`/`ffprobe` are `>=6.1`. Every tool refuses an `ffmpeg`/`ffprobe` whose version it can read as older than 6.1 (`kind: missing_tool`, exit 127, `error.reason: ffmpeg_unsupported`, `details: {version, required}`); a git/vendor build whose version is unreadable is not refused. `doctor` lists it in `unsupported` with `ok: false`; the `npx` installer prints the same "not supported" line. CI dropped its 5.1.1 job | Install FFmpeg 6.1 or later (Ubuntu 24.04's apt package is 6.1) |
| Running on Python 3.9 (`requirements.python` `>=3.9`) | 2.10.9 | `requirements.python` is `>=3.10 (standard library only)`. The `npx` installer skips an older interpreter (and warns when none is found); `doctor` lists it in `unsupported` with `ok: false`. CI's floor is 3.10 | Run the scripts with Python 3.10 or later |
| `cut.py` defaults: `-avoid_negative_ts make_zero` on a single `.mp4`/`.mov` stream copy; x264 for an SDR HEVC source's re-encode; `--vfr-guard average` | decided in 2.x (`docs/design-decisions.md`) | the edit list is kept by default (`edit_list: true`, the picture starts at `--start`); an SDR HEVC source's re-encode stays HEVC; `--vfr-guard` defaults to `sampled`. `--edit-list` and `--keep-hevc` are still accepted | `--no-edit-list`, `--no-keep-hevc` and `--vfr-guard average` restore the 2.x behaviour |
| `cut.py`'s `precision` and `keyframe_snapped` | decided in 2.x (`docs/design-decisions.md`) | `precision` is the least exact segment's, equal to `least_exact_precision` (which stays); `keyframe_snapped` equals `start_snapped`: a copied start really moved (boolean, or `null` under `--dry-run`). `contract_version` is `2.0` | Read `start_snapped`/`keyframe_snapped` for "did the start move"; a 2.x "stream copy end to end" test is `reencoded: false` |

## What 4.0 changed

Each row was a 3.x behaviour a caller could have relied on, so it waited for a major (#632). None
removes a tool, a flag or an output key.

| What changed in 4.0.0 | 3.x behaviour | 4.0 behaviour | Migrating from 3.x |
|---|---|---|---|
| The promise is split by tool (`stability`) | every tool under the same promise | the 12 core ones `stable`, the other 29 `beta` (see "Stability guarantee (4.x)") | Read `stability` in `contract --json`; pin a version if you depend on a beta tool's arguments |
| `export.py`, a single-file video delivery (not GIF) that misses a required property: a missing picture or sound stream, the wrong video codec (for an editing master also its profile and pixel format), preset size or fixed frame rate, or a duration or `--max-mb` limit (#620) | exit 0 with `verified: false` | exit 1, `kind: verification`, the failed steps listed and the file kept. A failed loudness step still only sets `verified: false` | Read the exit status (or `status`) for a delivery that misses a required property, and keep reading `verified`: a loudness miss is still exit 0 with `verified: false` |
| `fit.py --duration` whose implicit speed factor is above 1.15 or below 1/1.15 (#582) | retimed, with `large_speed_change` among the warnings | refused before ffmpeg runs, `error.reason: fit_method_required` (`details: {factor, threshold, source_duration, target_duration}`), dry runs with a known length included | Pass `--method speed` to retime or `--method trim` to trim; `--smooth blend` or `--smooth interpolate` also chooses a retime |
| Delivery templates (`render.py --template`) (#575) | platform checks only | the template's `check` also runs `check.py --content` (black frames, freezes, flashes, silence, dropouts); a failed row fails the render and keeps the file | Fill the template with `--write-project` and set `"check": {"platform": "...", "content": false}` |
| `export.py` with a platform preset (`reels`, `youtube`, `x`, ...) on a source that misses the platform's loudness (#579) | delivered as it was, with `loudness.ok: false` and a warning; `--normalize` corrected it | corrected by default (`loudness.normalized: true`) | Pass `--no-normalize` to keep the sound as it is and only report |
| `join.py --copy` of AAC clips whose sound a copy join would put more than 50 ms behind or ahead of the picture at some clip (#610) | joined, `verified: true`, the sound 32 ms later at every join on the clips measured (10.7 ms earlier per join when each clip's sound is shorter than its picture) | refused before anything is written, `error.reason: join_copy_mismatch` with `details.aac_drift_ms` and each clip's priming and predicted delay | Drop `--copy` (each clip's sound is decoded and trimmed to its picture), or join fewer clips per copy |
| `caption.py --transcribe` and `silence.py --transcribe` under `--engine auto`, with no language named, none detectable, and only an English-only Parakeet model able to run (no Whisper engine, or every one failed) | transcribed as English, `verified: true`, with a top-level `notes` line and the warning `asr_language_assumed` saying the transcript is wrong if the speech is not English | refused before anything is transcribed or written, `kind: input`, `error.reason: english_only` (`engine_failed` when a Whisper engine ran and failed), `engines[].detail` naming the flag. `asr_language_assumed` and `silence.py`'s `notes` are gone | Name the language (`--language en`, `--filler-lang en`), install a Whisper engine, or give Parakeet a multilingual (v3) model |
| An input that is empty, a directory, not media, or unreadable by this user; an output extension the build has no muxer for (#558) | ffprobe's raw lines (`kind: input`, no reason), "input not found" for a permission error, and `kind: ffmpeg` after a completed dry run for `out.xyz` | `kind: input` with `error.reason` `input_empty`, `input_is_directory`, `input_not_media`, `input_permission_denied` or `output_extension_unknown`, dry runs included | Match on `error.reason`, not on the message |
