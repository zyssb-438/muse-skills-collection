# Changelog detail — 1.x and earlier releases

Index to the full release notes for 1.26.0 down to 0.1.0, as originally published. The
verbatim notes live in the range files under Detail Files at the end; open the one covering
your version when you need a specific change's exact wording, PR number, measurement, or
rationale. The curated current state is in `CHANGELOG.md` — for what the tools do today,
read that, not this history. Defaults stated in these old notes were often superseded;
the ones that matter are listed next so an old entry is not mistaken for current behaviour.

## Superseded defaults — do not apply these today

- **1.0.0–1.0.2 were accidental majors**: routine CI dependency bumps a release-automation
  bug labelled `major`, with no user-facing or compatibility change over 0.16.15. Treat
  1.0.x as 0.16.x under another name; npm never lets a version number be reused.
- The 1.x stability guarantee (1.1.0) and the pinned tool surface that reached 42 tools
  (restated through 1.18.3) are gone: stability is now split by tool and the count is 41
  plus the `crop` alias (`CHANGELOG.md`, Compatibility).
- Everything deprecated in 1.10.0 was removed in 2.0.0: the `--crf` alias of `--quality`
  on re-encoding tools (`export.py` keeps its own `--crf`), `json`/`progress` in MCP input
  schemas, the `result_v2` preview and `FFMPEG_SKILL_RESULT_V2` (1.5.0), overwriting an
  existing output with only a warning (1.4.1 — now refused without `--overwrite`), and
  `probe.hdr` meaning "BT.2020 primaries or PQ/HLG" (narrowed to PQ/HLG/Dolby Vision;
  `hdr_signal` was pre-shipped beside it in 1.9.0).
- `escape_drawtext()` dropping `'` and `%` (0.16.1, recorded as a decision in 1.4.12) was
  reversed in 1.15.0: drawn text reaches drawtext as `textfile=…:expansion=none` and both
  characters render verbatim.
- FFmpeg 5.x support (CI on 5.1.1 from 1.1.1) and Python 3.9 were removed in 3.0.0;
  `contract_version` 1.0 (0.9.0) is now 2.0. Tool counts in old entries (21, 28, 29, 34,
  39, 42) are the count at that release, never the current one.
- Eval read-counts in 1.11.1 were corrected in 1.12.0 (agents read `gotchas.md` in 0 of 36
  runs, not 31; `doctor` before a job fell 23 of 36 → 0 and `--json-brief` rose 4 → 23
  after 1.11.1). The 1.15.0 "Known" P2 list is a snapshot of that release, not a current
  defect list. There are no entries for 0.16.6 or 0.16.8.

## Landmarks by era

### 1.17–1.26 — measured captions, beats, filler, MCP shape

1.17.0 is the throughput release: `caption.py --fit-size auto|on|off` fits the caption size
to the cue before splitting it (floor `--min-size`, default 4.5% of frame height; text is
never rewritten to fit), `scenes.py --beats` measures a beat grid and `cut.py --snap beats`
refuses below a confidence threshold rather than inventing cut points, `silence.py --filler`
removes only filler words a speech engine actually timed (built-in lists for en/ja/es/de/fr/
pt/it; `like`, `tipo`, `cioè` deliberately excluded), `batch.py --jobs`, and
`render.py --cache/--from`. 1.17.1 made fit-size reachable from templates and decoded all
child-process output as UTF-8 (#234: a cp932 locale made `probe.py` report an unmeasured
file as measured); 1.17.2 fixed caption ASS side margins taking the vertical safe zone
(TikTok left a 240 px text column on a 1080-wide frame). 1.18.0 added measured analysis and
multicam at scale and split `_common/text.py` by responsibility; 1.18.3 made MCP
`tools/list` default to the core 12 with opt-in for the full set. 1.19.0
`multicam.py --write-project`, 1.20.0 `look.py --ink`, 1.22.0 batch stream-copy-vs-hybrid
reporting, 1.24.0 MCP prompts capability (five workflow recipes), 1.24.1
`caption.py --karaoke-style word` (one ASS event per word), and 1.25.0/1.24.1 put
`-movflags +faststart` on the remaining MP4 stream-copy paths.

### 1.15–1.16 — text people can see, long-form delivery

1.15.0: colour emoji as a PNG overlay, never a font and never downloaded
(`--emoji-assets` names a directory of code-point PNGs; an invisible `\fsp` placeholder
reserves the box in the ASS), `doctor`'s `fonts.emoji` from a render probe rather than a
font listing, and `graphics.py --text-render ass` routing shaping scripts
(`hi bn ta te kn ml gu pa si th lo km my`) through libass because drawtext cannot reorder
or re-cluster them on any build. 1.15.1 split the 3072-line `_common.py` into a package
with a 184-name facade and proved no behaviour change byte-for-byte. 1.16.0: audiogram
(`waveform.py --image`, deliberately no new tool), `metadata.py --auto-chapters` with
placeholder `Chapter N` titles (naming chapters is the caller's job), several
language-tagged subtitle tracks in one `caption.py --mode mux` (never translated, ISO-639-2
in MPEG-4, `.mkv` recommended past two tracks), and phrase-aware caption wrapping by
default (`--wrap measured` restores 1.15.1 splits). 1.16.1: captions never break inside a
Thai run or a katakana word.

### 1.11–1.14 — delivery table, audio bed, fonts, token diet

1.11.0 made SKILL.md two-tier (362 → 198 lines, prose moved to `references/gotchas.md`),
added `--json-brief` to every tool and a short `doctor` summary; 1.11.1 stopped sending
agents to the reference files and `doctor` on every job. 1.12.0 resolved fonts by writing
system (a missing script font fails the job with install hints; no fontconfig at all is
`unknown`, not `missing`), wrapped every cue to the safe area by measured width, and added
`--max-lines`, `--min-duration`, and `--offset`. 1.13.0 is the audio bed: `--voice
light|medium|strong` (bare `--voice` is `medium`, byte-for-byte the old chain), sayable
duck parameters, `--stereo-widen` with its mono refusal, an effects stem that is never
ducked, and `render.py` stems/chapters keys; it also records two decisions not to build —
`loudness.py --dialogue` (moved results ≤0.6 LU, inside check tolerance) and
`audio.py --chapters` (`metadata.py` already does it with streams copied). 1.14.0 put every
destination in one delivery table (`scripts/_platforms.py`) so `check.py`, `export.py`,
caption/graphics/overlay safe zones, and `render.py --template` share frame, fps, loudness,
and UI-cover numbers by construction, and added delivery templates, the social pack,
`fit.py --fit blur`, and graphics sticker/hook/meme templates.

### 1.7–1.10 — codec/quality, verified, deprecations

1.7.0 made every writing tool report `verified`/`verification` — true only when the artifact
was written, probed, and every self-check met its target. 1.8.0 added
`--codec h264|hevc|av1|prores` and `--quality` to every re-encoding tool through one
resolver (`export.py` keeps its presets and refuses `--codec`; h264 refuses HDR). 1.9.0
unified the time grammar, including `hh:mm:ss:ff@fps` timecode. 1.10.0 announced the 2.0
deprecations listed above; 1.10.1 made `render.py` refuse unknown project keys instead of
silently ignoring a typo.

### 1.4–1.6 — plans, honesty policies, hardening reviews

1.4.0–1.4.15 is mostly review-driven hardening whose rules still hold: a failed run never
costs the caller a pre-existing output (1.4.3, temp file replaced only on success);
`--timeout` on every tool (1.4.1); `loudness.py` holds its `--tp` ceiling in the written
file, re-encoding rather than trusting loudnorm's float output (1.4.10); SIGINT/SIGTERM stop
ffmpeg cleanly with no partial file; an output lock refuses a second concurrent writer and
odd source dimensions retry with an even-dimension scale (1.4.14 boundary sweep, 561 runs);
ffmpeg failure always exits 1 with `ffmpeg_returncode` in the JSON, and subtitle/data tracks
are kept where the timeline does not move and reported in `dropped_non_av_streams` where it
does (1.4.15). 1.5.0 previewed `result_v2` (withdrawn in 2.0). 1.6.0 added `--plan FILE`
to every tool: the dry run written as a fingerprinted plan that `render.py` executes later,
refusing if an input changed — "plan → user confirms → execute" in one round trip.

### 0.16–1.3 — origins and the security fixes

`fit.py --pad-fill blur` (1.2.0) and `metadata.py` (1.3.0) are the tool origins in this
range (`broll.py` followed in 1.4.0); 1.1.0 stated the 1.x stability guarantee and 1.0.4
stopped the release automation ever auto-bumping the major. 0.16.0 added `grid.py`, the
40th tool. The rest of 0.16.x is security and correctness, continuing the filter-graph
injection fixes of 0.15.2–0.15.3 below: `caption.py --font` sanitised for ASS constructs
(0.16.2) and ASS override injection from cue braces closed (0.16.3); `batch.py` recipe
steps could name any Python file on disk and have it executed — now validated against the
real scripts in `scripts/` (0.16.10); a failed
loudness measurement in `check.py` reports WARN instead of vanishing into a silent PASS
(0.16.4); batch/verify output collisions are refused before processing; the MCP server no
longer dies on a non-object JSON-RPC line (0.16.9); and the installer swaps a scratch copy
into place so an interrupted upgrade never destroys a working install (0.16.11, 1.4.8).

### 0.11–0.15 — tool growth, stream preservation, fail loudly

0.13.0 `sphere.py`, 0.14.0 cropdetect/deinterlace/denoise/redact/waveform, and 0.15.0
straighten/freeze/pad/speedramp/loop took the set from 28 to 39 tools, all typed-flag
wrappers with no subject detection or judgement. 0.15.2–0.15.3 fixed real filter-graph
injection through colour flags and the `--font` fallback by validating/escaping every
caller string that reaches a filter graph. 0.12.5 fixed the Windows
`drawtext` fontconfig crash by resolving a concrete `fontfile=` and making `doctor` render
one frame through drawtext instead of trusting the `-filters` listing. 0.12.1 audited
stream preservation: picture-only edits keep subtitle/data streams, with
`dropped_non_av_streams` reporting the fallback honestly; 0.12.2 made `caption.py --mode
mux` keep existing subtitle tracks. 0.12.0 (2026-09-07) is the hardening pass — same-file
overwrite guard by `realpath`, partial-output cleanup, `error.code`/`retryable`,
`--audio-stream` consistency, soft-subtitle mux, SMPTE cue timing, `doctor` fonts and
build-presence-only `gpu_encoders`. 0.11.0 (2026-09-07) added crop, insert/Ken Burns,
rotate/flip, PiP/chromakey, reverse, stabilize, sequence, background, and proxy, plus
`capability_map` and the fail-loudly rule: `verify_output()` is the single success criterion
for every writing tool.

### 0.1–0.10 — contract, validation, first tools

0.1.0 shipped eight tools (probe, cut, caption, fit, sync, loudness, overlay, export).
0.2.0–0.6.0 added color, audio, look, silence, join, verify, multicam, render, scenes,
check, graphics/brand, and report; 0.4.1 established that HDR sources stay HDR (HEVC
Main10, source tags) through every re-encode. 0.7.0 added the MCP server, `batch.py`, and
optional local `--transcribe`. 0.8.0 measured instead of assuming: real-device corpus,
sync/scene benchmarks with the numbers in the detail file. 0.9.0 introduced the
machine-readable contract and `doctor`; 0.9.1 made capability detection survive FFmpeg 8's
listing format with `unknown` distinct from `missing`; 0.10.0 (2026-09-06) added per-tool
`usable` in `doctor`, `reencodes_video`/`reencodes_audio` in the contract, cut
requested-vs-actual provenance, `export.py --preset copy`, and the explicit rule against
falling back to raw ffmpeg.

## Detail Files

Each file holds the verbatim notes for its range, newest first, and opens whole. Open one
with `muse.read` when you need that range's exact wording, PR number, or rationale.

- `CHANGELOG-1.17-1.26.md` — 1.26.0–1.17.0: caption fit-size, beats and beat-snapped cuts, filler removal, batch jobs, render cache, caption margin fix, MCP core-12 and prompts, faststart, per-word karaoke.
- `CHANGELOG-1.16.md` — 1.16.1–1.16.0: audiogram, auto-chapters, multi-language mux tracks, phrase-aware wrap, Thai/katakana breaking.
- `CHANGELOG-1.15.md` — 1.15.1–1.15.0: emoji PNG route, complex-script shaping, `'` and `%` kept, `_common` package split, the 1.15.0 Known list.
- `CHANGELOG-1.13-1.14.md` — 1.14.0–1.13.0: one delivery table, templates, social pack, safe zones, audio voice/duck/effects, project stems and chapters, two not-built decisions.
- `CHANGELOG-1.11-1.12.md` — 1.12.0–1.11.0: fonts by script, measured caption wrap, two-tier SKILL.md, `--json-brief`, the eval-count correction.
- `CHANGELOG-1.7-1.10.md` — 1.10.1–1.7.0: 2.0 deprecations announced, one time grammar, `--codec`/`--quality`, verified reporting, unknown project keys refused.
- `CHANGELOG-1.4.8-1.6.md` — 1.6.0–1.4.8: `--plan`, `result_v2` preview, exit-code and subtitle-track policies, boundary sweep, loudness true-peak, dry-run honesty.
- `CHANGELOG-1.0-1.4.7.md` — 1.4.7–1.0.0: dry-run measurements, design-decisions record, timeout/overwrite, broll/metadata/pad-fill origins, accidental 1.0 majors.
- `CHANGELOG-0.16.9-0.16.15.md` — 0.16.15–0.16.9: release automation, batch/render/installer reliability, batch arbitrary-script security fix, MCP non-object crash.
- `CHANGELOG-0.16.0-0.16.7.md` — 0.16.7–0.16.0: grid origin, caption delimiter and font sanitising, escape_drawtext gaps, false-PASS and collision fixes.
- `CHANGELOG-0.13-0.15.md` — 0.15.3–0.13.0: filter-graph injection fixes, straighten/freeze/pad/speedramp/loop, cropdetect/deinterlace/denoise/redact/waveform, sphere.
- `CHANGELOG-0.12.1-0.12.6.md` — 0.12.6–0.12.1: stream-preservation audit, mux keeps existing subtitles, color `--correct` extensions, stabilize tripod/crop, Windows drawtext crash.
- `CHANGELOG-0.12.0.md` — 0.12.0 alone (2026-09-07 hardening pass): overwrite and partial-output safety, error codes, `--audio-stream`, caption mux and SMPTE cues, doctor fonts/gpu_encoders.
- `CHANGELOG-0.11.0.md` — 0.11.0 alone: crop/insert/Ken Burns/PiP/chromakey/reverse/stabilize/sequence/background/proxy origins, capability_map, fail-loudly `verify_output()`.
- `CHANGELOG-0.9-0.10.md` — 0.10.0–0.9.0: doctor per-tool usable, `reencodes_*`, cut provenance, export copy, typed colour correction, contract 1.0.
- `CHANGELOG-0.1-0.8.md` — 0.8.5–0.1.0: initial eight tools through MCP/batch/transcribe, graphics/brand/report, render/scenes/check, HDR-stays-HDR, validation benchmarks, audio-only.
