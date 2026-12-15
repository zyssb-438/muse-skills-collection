# Changelog

> `main` moves ahead of the last published npm/GitHub release; a dependent repo should pin a tagged version, not `main`. See README § Development, "Releasing".

This file states the current release, the compatibility rules, the defaults and removals that still affect callers, and what the tools can do. The full notes for every past release — exact wording, PR numbers, measurements, and rationale — are in the detail files listed at the end, split by major version. A change normally records itself as a fragment in `changelog.d/<slug>.md`, never as lines under `## Unreleased`; the release folds fragments into the new version's section above the previous one.

## Unreleased

(nothing yet)

## 4.40.16

Latest release. `color.py --lut-strength` without `--lut` is refused instead of ignored (#886); the check that finds an option one mode reads and another drops now tries a value inside each option's stated range. Recent fixes in the same line: a refusal names an option the way the caller typed it, aliases included (4.40.15, #884), and invalid, ignored, out-of-range, non-finite, or mode-inapplicable options are refused before ffmpeg runs rather than silently dropped.

## Compatibility and stability

- Current version **4.40.16**; `contract_version` **2.0** (since 3.0.0). The contract (`python3 scripts/_contract.py --json`, `docs/contract.md`) is authoritative for tool names, flags, dry-run semantics, and error kinds; README and SKILL.md restate it and are tested against it.
- **41 tools plus the `crop` alias.** `crop.py` folded into `fit.py --rect W:H:X:Y` (4.21.0); the alias keeps working but is outside the tool count, the SKILL.md table, and MCP `tools/list`.
- Stability is split by tool (4.0.0, the third deliberate break; migration table in `docs/contract.md`, "What 4.0 changed"). The 12 **stable** tools — `audio`, `caption`, `check`, `cut`, `export`, `fit`, `graphics`, `look`, `loudness`, `probe`, `render`, `silence` — do not break within 4.x. The other tools are **beta**: an argument or output key may change in a minor release after one minor in `deprecated`.
- Requirements: **FFmpeg/ffprobe >= 6.1** (5.x removed in 3.0.0), **Python >= 3.10**, standard library only; Node >= 16 for the `npx` installer only. **Python 3.10 is deprecated** since 4.38.0: it works through 4.x, `contract --json` lists it in `deprecated` with `removed_in: 5.0.0`, and `doctor` and the installer warn and name Python 3.11+. Python 3.9 was removed in 3.0.0.
- **1.0.0–1.0.2 were accidental majors**: routine CI dependency bumps a release-automation bug labelled `major`, with no user-facing or compatibility change over 0.16.15. Treat 1.0.x as 0.16.x under another name; npm never lets a version number be reused.
- MCP `tools/list` advertises the core 12 by default; `FFMPEG_SKILL_MCP_FULL=1` lists all 41, `FFMPEG_SKILL_MCP_TOOLS` selects a set, and every tool stays reachable by name through `tools/call`.

## Current defaults and removals

- `join.py` joins end to end by default (`--transition none`, 4.26.0); pass `--transition fade` for the old 0.5 s fade. `--duration` with no `--transition` is refused; with explicit `--transition none` it is accepted, `0` agreeing with no transition and a nonzero value ignored with a note (4.39.2). `render.py` projects still default to a 0.5 s fade.
- `export.py` platform presets meet platform loudness by default (4.0.0); `--no-normalize` restores measure-and-report. `check.py --platform` duration and file-size rows are guidance (WARN, not FAIL, 3.8.0); caller-stated `--max-duration`/`--max-mb` limits still FAIL.
- `cut.py` (3.0.0 defaults): MP4 edit list kept on single `.mp4`/`.mov` stream copies (`--no-edit-list` restores 2.x), SDR HEVC re-encodes as HEVC (`--no-keep-hevc` restores x264), `--vfr-guard` defaults to `sampled`. `silence.py --margin` defaults to 0.2 s (2.22.0).
- Removed, do not call: `--crf` on re-encoding tools that have `--quality` (`export.py` keeps its own `--crf`); `json`/`progress` in MCP input schemas (the transport sets them; a client still sending them is not refused); the `result_v2` preview and `FFMPEG_SKILL_RESULT_V2` (flat top-level keys are the shape; `--json-brief` is the short document); `overlay.py --emoji-assets/--emoji-scale/--emoji-max` (4.22.3, never had an effect there; `caption.py` and `graphics.py` keep theirs).
- An existing output is refused without `--overwrite` (`kind: input`, before ffmpeg runs, dry runs included), side files included. `probe.hdr` is true only for PQ/HLG/Dolby Vision; `bt2020_or_hdr` carries the older broader meaning and tools route on it, so BT.2020 SDR still re-encodes as HEVC Main10 with its own tags.
- Speech with no named or detectable language is refused with guidance (name the language, install Whisper, or use a multilingual Parakeet model) rather than transcribed as English by an English-only Parakeet model (4.0.0).

## Capabilities

The toolkit grew from 8 tools at 0.1.0 (probe, cut, caption, fit, sync, loudness, overlay, export) to the current 41 plus alias, all typed-flag wrappers: no raw ffmpeg, filter graph, or expression is ever accepted from the caller, and no tool detects a subject or makes a taste judgement. Notable surface, by area:

- **Edit and render:** `render.py` projects and delivery templates (`--template`, safe zones, social pack), `--preview`, `--compare-project`, `--cache`, `--export-timeline` to FCPXML/EDL/OTIO/XMEML, review page (`npx ffmpeg-skill review project.json --result run.json`); `cut.py --audition`, `--words --word-segments`, `--snap beats`; `silence.py --audition`, `--filler`; `scenes.py --find`, `--beats`; `speedramp.py --speed/--start/--end`; `fit.py --zoom`, `--crop-path`, `--rect`; `loop.py --boomerang`; `join.py --list`, `--on-silent`, `--allow-silent`; `batch.py --jobs`; `multicam.py --write-project`; `--plan FILE` on every tool, executed later by `render.py` with fingerprinted inputs.
- **Picture and text:** captions that wrap by measured width, fit their size before splitting (`--fit-size`), phrase-aware breaking, karaoke (energy, even, per-word `--karaoke-style word`), fonts resolved by writing system, colour emoji via PNG assets (never downloaded), complex-script shaping through libass; `graphics.py` templates (title, lower-third, hook, sticker, meme); delivery table shared by `check.py`, `export.py`, caption/graphics/overlay safe zones, and templates.
- **Audio:** `audio.py --track`, `--tempo`, `--length-samples`, `--sample-rate`, `--channel`, `--pan`, `--eq`, `--gain-envelope`, `--gain-point`, true-peak limiting, `--music-start`, `--effects-start`, `--mute`, voice strengths, duck parameters, stereo widen, effects stem; `loudness.py --measure-only --bands`, stereo-width and per-channel measurement, `--tp` held in the written file.
- **Export and check:** `export.py --preset png-sequence`, `--duration`, alpha masters, key/fill, DNxHR presets, `--preset copy`; `check.py --content`, `--expect-changed`, `--expect-audio-changed`, `--expect-removed`, `--change-grid`; `metadata.py` chapters/tags and `--auto-chapters` (titles are placeholders — naming chapters is the caller's job).
- **Encoding and environment:** `--codec h264|hevc|av1|prores` and `--quality` on re-encoding tools; `--hw` hardware encoding (VideoToolbox on macOS, NVENC off macOS when available), with CPU fallback only when the hardware encoder itself refuses; `FFMPEG_SKILL_ENCODE` house encoder settings, optionally locked; `setup --preview`; `doctor` per-tool `usable`, fonts per script, and the keg-only Homebrew `ffmpeg-full` preference on macOS.
- **Opt-in records and scoping:** local usage logging via `FFMPEG_SKILL_USAGE_LOG`, off by default, recording no option values, paths, filenames, or caller text; `FFMPEG_SKILL_ROOTS` path scoping and `-protocol_whitelist file` on ffmpeg/ffprobe inputs.

## Correctness and safety rules

These are the invariants the release history repeatedly establishes; many apparently odd behaviours are deliberate decisions recorded in `docs/design-decisions.md` and `docs/design-decisions.d/` with pinning tests — read them before reporting a defect.

- Refuse invalid, ignored, out-of-range, non-finite, or mode-inapplicable options before ffmpeg runs; name the option in the refusal as the caller typed it, aliases included. Check every input up front and name every problem in one refusal, not one per rerun.
- Never claim a measurement that was not made: report `not_measured`/`unverified` honestly, and a failed measurement is a WARN or refusal, never a silent PASS. Results say what was written first (`wrote`), what was verified, what was not, and what source material was lost (`source_carry`, `dropped_non_av_streams`).
- Verify written outputs against the requested span, streams, duration, loudness, colour, alpha, and placement. A stream-copy join is exact or it is re-cut and reported as such (`join_check`, `reencode_reason`).
- Preserve subtitle, data, attachment, chapter, and timecode material where the operation allows; where the timeline moves, drop it and report exactly what was dropped. Caller text, playlists, URLs, manifests, and concat directives are data to guard, never filter-graph or file-reference instructions; colour, font, and caption text are validated or escaped so they cannot break out into a new filter.
- Guard outputs and side files against overwriting inputs (same file under a different path included), existing files, planted links, concurrent writers (output lock), and files changed during a run. A failed run never costs the caller a pre-existing output and leaves no partial file.
- Keep picture and sound on the same clock: VFR, MPEG-TS/PS start offsets, late-starting streams, frame/sample-exact trims, chapters, and timecode. Convert colour with the matrix the output is tagged with; never merely relabel BT.601/RGB/HDR material as BT.709/BT.2020. HDR sources stay HDR (HEVC Main10, source tags) through re-encodes; `color.py --to-sdr` is the explicit way to SDR, and BT.2020 SDR gets a gamut conversion, not a tone map.
- Dry runs plan honestly and write no side files; analysis tools that measure under `--dry-run` say so in the contract. One time grammar everywhere (seconds, `mm:ss`, `hh:mm:ss.ms`, SMPTE `hh:mm:ss:ff@fps`), parsed as `kind: input` naming the flag when bad.

## Speech

Local engines only, never required: whisper.cpp, faster-whisper, openai-whisper, and Parakeet (`parakeet-mlx`, `parakeet.cpp`). `--engine`/`FFMPEG_SKILL_ASR_ENGINE` pick one; `auto` routes English to Parakeet and other languages to Whisper, detecting the language rather than assuming English. A named engine runs as asked; an engine that fails is reported by name with its own error, and the next engine is tried. Media is never uploaded. First use may download a model — faster-whisper inside the skill's own process, parakeet-mlx and openai-whisper in child processes, whisper.cpp and parakeet.cpp never — which `contract --json` states under `execution.model_downloads`; `execution.network: false` describes the skill's own code, not a first `--transcribe`. whisper.cpp transcripts decode with `-mc 0` (no previous-text context), which removed hallucination loops and lowered word-weighted WER on the measured sets.

## Release process

Releasing is automated end to end, version number included; a major is never chosen automatically and is a deliberate `package.json` bump. The release resolves the next version without depending on PR title wording, bumps `package.json`, plugin manifests, `docs/contract.md`, and the roadmap's released-version sentence, folds `changelog.d/` fragments (since 4.8.4, #678) and any legacy `## Unreleased` text into the new section, tags, publishes a GitHub Release with notes extracted from this file's matching section, and publishes to npm (trusted publishing), the plugin branch (a reduced install tree under `ffmpeg-skill/`), the MCP Registry, and GitHub Pages. It can recover a tagged version that never reached npm. Design decisions are one file per decision under `docs/design-decisions.d/` (since 4.28.0), as are defect-ledger entries; reported defects are swept for siblings, and recurring defect classes get guards.

## Landmarks

Full notes for every version are in the detail files. The headings below are the releases later rules depend on; 4.8.0 is kept whole because the fragment-folding test pins its section shape.

## 4.8.0

_Automated release: version and notes generated from pull requests merged since 4.7.1._

### Fixed

- Captions and titles keep text-default pictographs such as 🌡 and 🍽 in the drawn text.
  Adding the emoji presentation selector (U+FE0F) still sends them through emoji handling (#696).

- Keep the colours of BT.709 and untagged SDR clips when mixing them in either order with
  grid, join, broll or multicam (#696).

### Added

- **`color.py --source-alpha-mode straight|premultiplied`, for a premultiplied source graded with `--keep-alpha`** (#453).
  `premultiplied` divides the colour by the alpha in RGB before the grade and multiplies it again after, so an
  offset or a non-linear grade no longer lifts or darkens partly transparent edges; the alpha is untouched.
  `straight` (default) is today's command. The result and its `alpha` step name the mode (`source_alpha_mode`);
  without `--keep-alpha` the flag is refused (`source_alpha_mode_needs_keep_alpha`). The premultiplied write
  (`--alpha-mode premultiplied`, every tool that has it) now multiplies in 16-bit RGB instead of 8-bit.
- ci: the release reads main's own commits (--first-parent), not a merged branch's (#734)
- fix: preserve colors when mixing tagged BT.709 and untagged clips (#709)
- feat: add agents plugin marketplace and Codex plugin (#673)
- fix: evals/run.py fills a slot with a whole name, not a word that contains it ("execute" ran cut) (#718)
- feat: measure, apply and verify reference pacing (#733)
- Test decoding of MP4 sweep outputs (#720)
- docs: document plugin and extension lifecycle (#726)
- test: pin selected-channel stereo PCM level and document the upmix (#727)
- test: check Japanese broadcast audio levels after delivery (#728)
- fix: preserve text-default pictographs in captions and titles (#725)
- Merge pull request #715 from kajisho5/claude/ffmpeg-skill-repo-setup-cn8xm4

## 4.0.0

Third deliberate break: stability split by tool (12 stable, rest beta), `export.py` presets normalize loudness by default, unnamed-language speech refused instead of decoded as English. Migration: `docs/contract.md`, "What 4.0 changed".

## 3.0.0

FFmpeg 5.x and Python 3.9 support removed (floors FFmpeg >= 6.1, Python >= 3.10); `contract_version` 2.0; `cut.py` edit-list, keep-HEVC, and sampled VFR-guard defaults.

## 2.16.0

Later 2.x minor after the 2.14.0 FFmpeg-5.x deprecation; see the 2.x detail file.

## 2.15.0

Later 2.x minor after the 2.14.0 FFmpeg-5.x deprecation; see the 2.x detail file.

## 2.12.0

Later 2.x minor after the 2.10.9 Python-3.9 deprecation; see the 2.x detail file.

## 2.11.0

Later 2.x minor after the 2.10.9 Python-3.9 deprecation; see the 2.x detail file.

## 2.0.0

Removals announced in 1.10.0: `--crf` alias, MCP `json`/`progress`, `result_v2` withdrawn, overwrite refusal, `probe.hdr` narrowed to PQ/HLG/Dolby Vision. Tool count then 42.

## 1.12.0

Fonts by script, captions that wrap and fit, `--lang`; later 1.x minor after the 1.10.0 deprecations.

## 1.11.0

Two-tier SKILL.md, `--json-brief` on every tool, short `doctor` summary; later 1.x minor after the 1.10.0 deprecations.

## 1.0.0

Accidental major (see Compatibility): no user-facing change over 0.16.15; treat 1.0.x as 0.16.x.

## Detail Files

- `CHANGELOG-4.x.md` — full notes for every 4.x release (4.40.16 down to 4.0.0). Open with `muse.read` when you need a specific 4.x change's exact wording, PR number, or measurement.
- `CHANGELOG-3.x.md` — full notes for every 3.x release. Open with `muse.read` for a specific 3.x change, including the FFmpeg/Python floor and `cut.py` default changes in full.
- `CHANGELOG-2.x.md` — full notes for every 2.x release. Open with `muse.read` for a specific 2.x change, including the Parakeet, VideoToolbox, join, and timeline-export work in full.
- `CHANGELOG-1.x-and-earlier.md` — full notes for every 1.x and 0.x release, back to 0.1.0. Open with `muse.read` for early tool origins, the injection and stream-preservation fixes, delivery templates, emoji/shaping, and eval history.
