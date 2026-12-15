# Changelog detail — 2.x releases

Index to the 2.x release notes, 2.24.1 down to 2.0.0 (67 releases). The exact
notes as originally published — wording, PR numbers, measurements, rationale —
are verbatim in the range files under `## Detail Files`; open one when you need
a specific 2.x change. The curated current state is `CHANGELOG.md`; nothing
here overrides it, and several 2.x defaults below were superseded after 2.x.

## What 2.x was

2.0.0 was a removals release, not a feature release: the `--crf` alias on
re-encoding tools that have `--quality` (`export.py` keeps its own `--crf`),
`json`/`progress` in MCP input schemas, and the withdrawn `result_v2` preview
all went; an existing output began to be refused without `--overwrite`
(`kind: input`, before ffmpeg runs, dry runs included); and `probe.hdr`
narrowed to PQ/HLG/Dolby Vision, with `bt2020_or_hdr` carrying the older
broader meaning the tools still route on.

The rest of 2.x mostly made results harder to fake and joins/cuts exact:
structured refusals and diagnostics, verification that states what it did and
did not measure, stream-loss and length checks, colour conversion instead of
relabelling, and guards on every path a caller or a file can name. The larger
feature steps were timeline export (2.1.0), `join.py --list` (2.2.0),
`check.py --content` (2.3.0), `loop.py --boomerang` (2.5.0), opt-in Apple
VideoToolbox `--hw` (2.6.0), Parakeet speech engines (2.7.0), exact-or-re-cut
segment joins (2.8.0), a render video layer (2.10.0), `overlay.py --place`
(2.13.0), and the 2.24.0 set: stream-copy join, `cut.py --remove`,
`export.py --max-mb`/`--repair`, `check.py --compare`, and output identity.

## Superseded since — do not read these as current

- **FFmpeg 5.x** was deprecated in 2.14.0 and **Python 3.9** in 2.10.9
  (the deprecation is dated 2.10.9, not 2.11.0 — 2.10.10). Both were removed
  in 3.0.0; the floors since are FFmpeg >= 6.1 and Python >= 3.10.
- **Cut defaults:** `--edit-list`, `--keep-hevc` and `--vfr-guard sampled`
  were opt-ins in 2.8.0 (2.x defaults: `make_zero`, x264 for SDR HEVC,
  `--vfr-guard average`). 3.0.0 made all three the defaults, with
  `--no-edit-list`/`--no-keep-hevc` restoring 2.x.
- **Join transition:** 2.x joins crossfaded by default; since 4.26.0
  `join.py` joins end to end (`--transition none`) unless `--transition fade`
  is passed. `render.py` projects still default to a 0.5 s fade.
- **Tool count:** 42 in 2.x (and the MCP core-12/full split in 2.21.0's
  "Why 42 tools?"); now 41 plus the `crop` alias.
- **Unnamed-language speech:** 2.7.0 could run Parakeet on English assumed,
  with a note; since 4.0.0 it is refused with guidance instead.
- **Within 2.x:** `silence.py --margin` went 0.15 s → **0.2 s** in 2.22.0
  (still the default); `render.py --intermediate-preset` went `veryfast`
  (2.15.0) → `superfast` (2.16.0); `overlay.py --text`'s multi-line warning
  on FFmpeg 8.0–8.1.0 (2.10.9) was replaced by per-line drawing in 2.10.11;
  and `check.py`'s BT.601 advice stopped offering `color.py --retag bt709`
  (relabel only) once re-encodes converted the matrix (2.10.1).
- `color.py --tonemap bt2390` never worked and was removed in 2.23.1; the
  choices are the CPU filter's own curves.

## Rules 2.x established that still hold

- **Nothing silently.** Refusals carry `error.reason` (a stable code) and
  `error.details` (2.11.0); runs carry `diagnostics: {warnings, fallbacks,
  skipped}` for every fallback, skip and former stderr-only warning
  (2.11.0–2.12.0), and `contract --json` lists the codes. A degraded or
  partial result is not reported as the asked-for one: `render.py`'s
  `verified` is the conjunction of its stages', a missing report section or
  unmeasured loudness fails its step, and batch rows carry the failing
  step's own error.
- **Verified means measured.** A verification step that measures a property
  states `property`,
  `expected`, `measured`, `delta`, `tolerance` and `provenance`; unmeasured
  properties are listed as `unverified`, and a failed step's
  `attribution: unresolved` is reported, not re-run (2.18.0). A cut, join or
  export that loses part of a stream is not `verified` (`streams`,
  `stream_lengths`, `decode` steps, 2.18.0–2.21.1); lengths are checked
  against a yardstick the tool did not make (2.20.0), and one verdict-
  threshold table in `references/scripts.md` is held to the code (2.21.0).
  Writing tools report `output_identity: {size, mtime_ns}` and
  `check.py --expect-identity` fails an `identity` row instead of grading a
  stale or replaced file (2.24.0; an empty value is refused, 2.24.1).
- **Check everything first, name every problem.** Join, render, caption,
  audio, sequence and side-file writes validate all inputs/outputs up front
  and refuse in one `kind: input` document with `problems[]`, rather than
  one failure per rerun (2.2.0–2.2.4, 2.22.5). Caption sidecars and other
  side files are guarded like ffmpeg outputs: existing file, input, hard
  link to an input, missing directory, another file the same run writes.
- **Local files only, paths are not options.** Protocol-prefix inputs/outputs
  (`media_path_is_url`, 2.22.1), playlists and non-regular files
  (`media_path_is_playlist`/`media_path_not_a_file`, 2.22.5), and outputs
  starting with `-` (`output_looks_like_option`) are refused before ffmpeg
  runs. ffmpeg/ffprobe and helpers are found on PATH only (2.22.2). Text read
  from a file is data, never instructions (2.22.5). `.fcpxml` is read without
  XML entity expansion (2.23.1).
- **Streams are kept or reported.** `export.py` keeps subtitle and data
  streams on every preset but `gif` (copied or converted to the container's
  text track) and reports `non_av_streams: {kept, dropped}` read back from
  the written file (2.22.4); a stream-copy join reports
  `dropped_non_av_streams` (2.24.1). Silent inputs are measured and named
  (`--on-silent warn|fail`, plus `skip` on `join.py`; -50 dBFS threshold,
  2.3.0–2.4.0), generated silence is named
  (`audio_substituted`, 2.18.0), and no `--json` document contains
  `-Infinity`/`NaN` (2.3.0).
- **Colour is converted, not relabelled.** SDR re-encodes convert a BT.601
  matrix to the BT.709 they are tagged with (2.10.1); RGB pictures, JPEG
  stills and grid cells likewise (2.10.2); colours the skill draws (pads,
  text, boxes, backgrounds, ASS `YCbCr Matrix: None`) land in that BT.709
  (2.10.3); an untagged clip beside a converted one is labelled BT.709 so
  FFmpeg 7.1+ does not convert it as BT.601. `color.py --retag` rewrites the
  stream's own colour description via the codec bitstream filter and
  verifies both stream and decoded-frame tags, re-encoding only if needed
  (2.10.11). `color.py --to-sdr` gives BT.2020 SDR a gamut conversion, not a
  tone map, and says which path ran in `sdr_path` (2.2.3). `check.py`'s
  colour row reads the matrix tag (2.8.7).
- **Picture and sound share one clock.** Crossfaded and plain-cut joins give
  every clip one length for both streams and start its picture at 0, so no
  hole opens where sound outruns picture (2.2.3–2.10.4); `join.py` reports
  `inputs_duration`/`transition_shortening` beside `expected_duration`
  (2.20.0). Segment copy joins are exact or re-cut from the source, measured
  by `join_check`, with `reencode_reason` naming why anything re-encoded
  (2.8.0); re-encoded `--segments` joins fade sound 20 ms each side against
  clicks, stream-copy joins do not (2.17.2). `cut.py --accurate` starts the picture at 0 (2.10.5), seeks a
  second early past B-frame reorder (2.8.0), and refuses sub-frame segments.
  Rotated files are measured and composited at their displayed size (2.10.7).
- **Speech is local and named.** Parakeet (`parakeet-mlx`, `parakeet.cpp`)
  joined Whisper in 2.7.0; `--engine`/`FFMPEG_SKILL_ASR_ENGINE` pick one,
  `auto` routes English to Parakeet and other languages to Whisper, language
  is detected (`-l auto`) rather than assumed (unnamed and undetectable
  speech: see Superseded), and a failed engine is named
  with its own error before the next is tried. First use may download a
  model; `contract --json`'s `execution.model_downloads` says which engine,
  from where, in which process, and media is never uploaded.
  `FFMPEG_SKILL_ASR_MODEL` sets a per-machine model (2.9.0); whisper.cpp
  decodes with `-mc 0`, which removed hallucination loops (2.8.4). Filler
  lists cover hesitation sounds only (discourse markers stay out, reachable
  via `--filler-extra`), gained ko/zh/ru/nl/pl/tr in 2.19.0, and match
  multi-token Japanese fillers only with punctuation or a pause beside them.
  Traditional Chinese captions resolve a Traditional face (2.19.0).
- **Hardware encoding is opt-in and honest.** `--hw`/`--no-hw` (2.6.0, then
  VideoToolbox on Apple Silicon; NVENC off macOS came later) maps CRF to
  hardware quality by SSIM and notes the size cost and that the result is
  not CRF-equivalent; only a hardware-encoder refusal retries on CPU.
  A build without libx264/libx265 on Apple Silicon uses VideoToolbox by
  itself, and `doctor` reports it under `covered_by` (2.8.6). On macOS a
  keg-only Homebrew `ffmpeg-full` is preferred over a lean `ffmpeg` (2.8.3).
  `doctor` also warns, advice only, when FFmpeg predates a known CVE fix
  (2.10.9; the table is dated and hand-maintained).

## Landmarks by release

Facts not already stated above, in release order:

- **2.1.0–2.2.2** — `render.py --export-timeline` writes FCPXML 1.10, CMX
  3600 EDL or OTIO with `not_exported` naming everything not carried
  (editors themselves were not verified then); 2.2.2 fixed its DTD order,
  time grammar, frame sizing and per-asset format, and recorded the known
  frame/`fit` disagreements in `docs/design-decisions.md` rather than
  refusing projects that rendered before.
- **2.3.0** — valid-but-empty content caught: invisible captions and
  whitespace-only text refused, `check.py --content` black/frozen/silence
  rows, silent-track audio row.
- **2.5.0** — `loop.py --boomerang` shows each turnaround frame once and
  drops the audio, with a note.
- **2.8.0** — the cut release also added `segment_precision`/
  `least_exact_precision` and per-stream `start_time`; built by @rymalia
  in #306, taken over in #313.
- **2.10.0–2.10.11** — render `overlays[]` video layer with chromakey;
  `redact.py --mode delogo` (box at least 1 px inside the frame, HDR/10-bit
  refused); FFmpeg 8.0/8.0.1 workarounds (`pad.py` hang, broken `aselect`,
  drawtext newline box) so tools behave alike across 5.1.1–8.1.3.
- **2.12.0** — `font_used` on the text-drawing tools.
- **2.17.0** — `check.py --content` dropouts row: digital-silence gaps of
  20 ms–1 s, WARN only.
- **2.20.0–2.21.1** — `loudness.py` no longer lengthens sound and
  `export.py` measures its preset's length; MPEG-TS copy cuts that wrote
  no video re-encode (`reencode_reason: stream_lost`); printed commands
  run as printed in a POSIX shell.
- **2.22.0** — `silence.py --timemap` (source-to-output map, JSON/CSV),
  `cut_points` levels and `cut_near_sound` warnings.
- **2.23.0** — `check.py --content` gains single-frame `flashes` and a flat
  `first frame` row, WARN only (a strobe or fade can be the edit).
- **2.24.0–2.24.1** — `export.py --max-mb` is a two-pass encode and refuses
  under 100 kb/s; `check.py --compare` warns under mean SSIM 0.98 and
  compares common frames only; 2.24.1 fixed the false claims found
  reviewing 2.24.0.

## Detail Files

Verbatim notes for each range; open the one covering the version you need
with `muse.read` for exact wording, PR numbers, measurements, or rationale.

- `CHANGELOG-2.21.1-2.24.1.md` — 2.24.1 down to 2.21.1: output identity and
  compare, stream-copy join, `cut.py --remove`, `export.py --max-mb`/`--repair`,
  content flashes, playlist and side-file guards, subtitle/data preservation,
  silence timemap and cut levels, stream-loss verification.
- `CHANGELOG-2.13.0-2.21.0.md` — 2.21.0 down to 2.13.0: verdict thresholds,
  join/silence reporting, Traditional Chinese fonts and new filler languages,
  measured/unverified verification, declick joins, dropouts, intermediate
  presets, FFmpeg 5.x deprecation, `overlay.py --place`.
- `CHANGELOG-2.10.9-2.12.1.md` — 2.12.1 down to 2.10.9: diagnostics and
  structured refusals, audit logs and output locks, colour retagging,
  `doctor` CVE advisory, Python 3.9 deprecation, FFmpeg 8.0.1 workarounds.
- `CHANGELOG-2.8.7-2.10.8.md` — 2.10.8 down to 2.8.7: MCP tool annotations,
  rotated frames, `redact.py --mode delogo`, accurate-cut start,
  BT.601/RGB/drawn-colour conversion to BT.709, render video layers,
  per-machine ASR model, check colour matrix.
- `CHANGELOG-2.8.1-2.8.6.md` — 2.8.6 down to 2.8.1: VideoToolbox auto-fallback
  and `doctor` `covered_by`, whisper.cpp `-mc 0`, macOS `ffmpeg-full`,
  line-break, speech-language and fallback-reporting fixes.
- `CHANGELOG-2.6.0-2.8.0.md` — 2.8.0 down to 2.6.0: exact-or-re-cut segment
  joins, `--edit-list`/`--keep-hevc`/`--vfr-guard` as opt-ins, Parakeet
  engines, opt-in VideoToolbox `--hw`.
- `CHANGELOG-2.2.3-2.5.1.md` — 2.5.1 down to 2.2.3: `loop.py --boomerang`,
  plain-cut join holes, silent-input handling, `check.py --content`, caption
  sidecar guards, BT.2020 SDR gamut conversion.
- `CHANGELOG-2.0.0-2.2.2.md` — 2.2.2 down to 2.0.0: join dry-run pending
  inputs, timeline-export frame/FCPXML fixes, `join.py --list`,
  `--export-timeline`, and the 2.0.0 removals.
