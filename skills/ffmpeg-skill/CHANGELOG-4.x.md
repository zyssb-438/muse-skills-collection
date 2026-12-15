# Changelog detail — 4.x releases

Index to the 4.x release notes, 4.40.16 down to 4.0.0 (109 releases). The
exact notes as originally published — wording, PR numbers, measurements,
rationale — are verbatim in the range files under `## Detail Files`; open one
when you need a specific 4.x change. The curated current state is
`CHANGELOG.md`; nothing here overrides it. Automated release notes often
restate a change twice (prose, then the PR-title line); this index states
each once, and a few releases repeat an earlier one — those are marked.

## What 4.x was

4.0.0 was the third deliberate break: the stability promise split by tool
(12 stable tools for the whole of 4.x, the other 30 then beta),
`export.py` platform presets began meeting platform loudness by default,
delivery templates included the applicable `check.py --content` rows, and
speech with no named or detectable language stopped being transcribed as
English by an English-only model. It also added the standalone review page
for a render project. Migration is `docs/contract.md`, "What 4.0 changed".

The rest of 4.x is two threads. First, agent first-try usability, measured
rather than assumed: a wrong call is answered with the corrected command
(4.3.0), options took the names people reach for as second spellings
(4.2.0), stumbles and edge values are probed, recorded and replayed
(4.1.1–4.1.3), and SKILL.md shrank to the rows whose command is not the
obvious one (4.26.1) with `--json-brief` for ordinary edits (4.25.0).
Second, the audit hardening of 3.x continued as shared mechanisms: one
numeric-range step, one unread-option refusal, guards that run every tool
for each defect class fixed three times (4.5.3), and MPEG-TS/PS files
counted from the file's start for picture and sound alike (4.21.1–4.28.1).
Feature steps sit inside that: measured placement (4.9.0), change-scope
checking in phases (4.11.0–4.22.0), word-timed cuts and word search
(4.12.0, 4.27.0), house encoder settings (4.19.0), path scoping and a
protocol allow-list (4.17.0), J/L-cuts (4.6.0), multitrack audio (4.7.0),
NVENC under `--hw` (4.31.0), and a run of typed audio controls — pan, EQ,
gain envelope, true-peak limiting, band measurement (4.32.0–4.37.0).

## Superseded within 4.x — do not read these as current

- **Join transition:** 4.26.0 made `join.py` join end to end by default
  (`--transition none`; `--transition fade` keeps the old 0.5 s fade, and
  `render.py` projects still default to that fade). `--duration` with
  explicit `--transition none` was refused then; since 4.39.2 it is
  accepted (`0` agrees, nonzero ignored with a note). `--duration` with no
  `--transition` is still refused.
- **AAC coder on FFmpeg 9.1+:** 4.3.1 named `-aac_coder twoloop` because
  9.1's new default never returned on some sound; since 4.26.2 it is
  `-aac_coder fast`, because `twoloop` hangs there too. Older builds are
  unchanged and a command naming a coder keeps it.
- **Overlay emoji options:** `overlay.py --emoji-assets/--emoji-scale/
  --emoji-max` never had an effect; warned as deprecated in 4.20.2,
  removed in 4.22.3. `caption.py` and `graphics.py` keep theirs.
- **Tool count:** 42 at 4.0.0; since 4.21.0 it is 41 plus the `crop` alias
  (`crop.py` folded into `fit.py --rect`; the alias keeps its commands and
  MCP name but leaves the count, SKILL.md's table and `tools/list`).
- **Python floor:** 3.10 runs through 4.x but is deprecated since 4.38.0
  (`removed_in: 5.0.0`); `doctor` and the installer warn and name 3.11+.
- **Repeated releases:** 4.21.1's TS/PS sound-decode fix is restated and
  extended in 4.22.1; 4.26.5's four TS/PS and fit/overlay fixes are
  restated in 4.28.1; 4.26.3's AVI/ASF refusal is restated in 4.26.4;
  4.6.1's startup fix is restated in 4.6.2; 4.1.1's three items are
  restated in 4.1.2. The later release is the one to cite.

## Rules 4.x established that still hold

- **Refuse before ffmpeg, in one shared step.** A number outside an
  option's stated range (4.1.3), a zero that means nothing (4.20.1,
  4.40.13), an option the chosen mode does not read (4.40.8, 4.40.16), an
  invalid language code (4.40.14), a composite time with a non-plain field
  or minutes/seconds of 60+ (4.40.5), and an output container that cannot
  hold the encode (`.mxf` re-encode, `.avi`/`.wmv`/`.asf`/`.flv` B-frame
  — an FLV copied into FLV is still written — and `.mpg` AAC; 4.8.4,
  4.26.3–4.26.4) are all refused `kind: input` before anything
  runs, dry runs included. A refusal names the option as the caller typed
  it, aliases included (4.40.15), and a usage error's `try:` line is a
  command the tool's own parser accepts (4.3.0, 4.20.2, 4.29.0).
- **Say what was written and what was not measured.** `wrote` is the first
  result line, naming where the output misses what was asked (4.5.0).
  Placement of drawn text is a measured box with `touches_edge` (4.9.0);
  a mostly-bars pad and a mostly-cropped picture warn with the fraction
  kept (4.3.4, 4.5.2); a deeper-than-8-bit source written as 8-bit is
  noted (4.8.2); `font_used.substituted` is `null` where no face was
  established (4.4.2). A stream copy is verified against its
  keyframe-snapped span and warns `copy_drift_large` past 0.25 s (4.10.0);
  a copy join whose AAC drift would pass 50 ms is refused (4.0.0).
- **Picture and sound share the file's clock.** On MPEG-TS/PS, seeks decode
  from a keyframe and picture-alone and sound-only reads count from the
  file's start, so `look.py --at` and `cut.py --start` pick the same frame
  (4.21.1–4.28.1). A millisecond position is its frame — the nearest frame
  within half a millisecond — in cut, freeze, broll and speedramp
  (4.3.6, 4.4.1); a half frame rounds up in timelines (4.2.1); `--fps`
  takes a rational and is written exactly (4.40.3); chapters move with a
  change of time, or the result warns `chapters_not_retimed` (4.5.2–4.5.3);
  a forced frame rate relabels the start timecode (4.5.1).
- **Colour is converted with the matrix the output is tagged with.**
  HDR/BT.2020 RGB sources convert in bt2020nc and 10-bit lines keep HDR
  tags (4.6.3); a BT.709 line over HDR agrees in stream and container tags
  on FFmpeg 9, in every tool including the mixing tools (4.6.4–4.6.5);
  BT.709 and untagged SDR clips keep their colours when mixed (4.8.0);
  premultiplied alpha is un-multiplied before a grade and multiplied back
  in 16-bit (4.8.0), and a BT.709-tagged ProRes 4444 master is read with
  BT.709, not BT.601 (4.16.1). Text-default pictographs stay text unless
  U+FE0F asks for emoji (4.8.0); complex scripts burn through ASS with
  `shaping=complex` so tone marks survive (4.40.12).
- **Outputs and side files are guarded alike.** A side file a tool writes
  itself is rechecked under its output lock and refused if another process
  created or edited it during the run, unless `--overwrite` (4.40.7). A
  signal during lock handling still removes the lock and stops the child
  (4.29.1). Output names ffmpeg would split into files of its own naming
  are refused (4.2.2); `render.py --cache DIR --dry-run` leaves the disk
  alone (4.2.1). Caller paths are data: `%` in a still's name is literal, a
  colon in a relative subtitle path works, dash-leading names are files
  (4.0.0).
- **Scope and records are opt-in.** Every ffmpeg/ffprobe input carries
  `-protocol_whitelist file`; `FFMPEG_SKILL_ROOTS` confines inputs and
  outputs to named directories (4.17.0). `FFMPEG_SKILL_ENCODE` holds house
  encoder settings, optionally locked (4.19.0). Usage logging is off by
  default and records no values, paths, filenames or text (4.28.0). An
  untested FFmpeg warns `ffmpeg_version_untested` and is never refused
  (4.15.0).

## Landmarks by release

Facts not already stated above, in release order:

- **4.0.1–4.1.3** — release after a hand-bumped major publishes again
  without an `## Unreleased` heading; showcase and gallery rebuilt on real
  footage; guessed option names answered with the nearest option, the
  options whose help uses the word, and the tools that take the flag;
  `docs/stumbles.jsonl` recorded and replayed; one name per meaning
  decided and tested; shortened shared options (`--over`, `--dry`) refused
  spelled in full; edge-value probe (`tests/edge_values.py`).
- **4.2.0–4.4.0** — second spellings people reach for (`--angle`,
  `--duration`, `--font-size`, `--strength`, `--pad-color`, eight more
  measured), old spellings and MCP names unchanged; `join.py --copy` tail;
  corrected-command `try:` lines,
  `proxy.py --height`, `redact.py --rect`, `metadata.py --chapter`;
  `look.py --at` never enlarges; MCP on Windows answers while the client
  pipe stays open; twenty options gained help text; `audio.py --mute`,
  `fit.py --fade-in/--fade-out`, `export.py --duration`, small 9:16 frames
  said, enlargements are Lanczos.
- **4.4.1–4.6.0** — SKILL.md: one ordinary edit is one call; picture-first
  stream order, broll keeps 5.1; guards for every defect class fixed three
  times, gated by `revert_proof.py`; J-cut and L-cut
  (`join.py --audio-lead/--audio-lag`, whole frames, shortened expected
  duration, refusals named).
- **4.6.1–4.8.4** — faster startup (lazy xml import, `cut.py --help`
  119→83 ms median); `audio.py --duck` deterministic; `audio.py --track`
  named, language-tagged multitrack in `.mov`/`.mkv`/`.mp4` with
  `track_tags` verification and named refusals; 4.8.0's section shape is
  pinned by the fragment-folding test, so `CHANGELOG.md` keeps it whole;
  changelog fragments in `changelog.d/` replace editing `## Unreleased`
  (4.8.4).
- **4.9.0–4.14.0** — `check.py --expect-audio-changed`, `--expect-removed`,
  `--content` frame timing (gap WARN, repeated time FAIL);
  `cut.py --words --word-segments` with margins and `--onset-search`.
- **4.15.0–4.20.2** — `fit.py --zoom` timed push/pull with `zoom.check`;
  `silence.py --audition` join clips and `fit.py` crop window as data;
  `render.py --compare-project` derives the expected change from two
  projects and fails the render on a check FAIL.
- **4.20.3–4.26.5** — FCPXML formats state colour space, not a rateless
  name; change-grid tiles and the surveyed change floor (default 24
  stays); installer removes an interrupted upgrade's `.bak-<pid>`; caption
  cues end with the picture; non-ASCII-digit timing refused;
  `render.py --preview`, `cut.py --audition`, `placed` rectangles; fused
  one-pass template render (`render_path`); `--json-brief`; use-case pages
  and `README.ja.md`; SKILL.md rows cut to 35 with a size ceiling;
  packet-based lengths for NUT/FLV/TS.
- **4.27.0–4.32.0** — `scenes.py --find` word/phrase times from a words
  file; design decisions one file each;
  `speedramp.py --speed/--start/--end`; vertical safe zones raised to
  clear today's phone UI; caption-delivery harness; silence hint names
  the threshold that finds the pauses; with/without-skill benchmark and
  its page (figures of 2026-11-21, each with its source); `--hw` NVENC off
  macOS with CPU fallback reported; true-peak limiting at 4x.
- **4.33.0–4.40.16** — loudness band levels, stereo width and per-channel
  measurement; `fit.py --crop-path` moving crop window; `audio.py --pan`,
  `--eq`, `--gain-envelope/--gain-point`, `--music-start/--effects-start`,
  track labels without `--track`; `check.py --content` spans for
  black/frozen/silence; true-peak limiter keeps the 20 kHz octave and
  holds its ceiling or fails verification; `export.py --preset
  png-sequence` with manifest and alpha checks; placement check reads each
  render once; soft-mux ignores brand karaoke; `setup --preview`;
  `render.py --export-timeline` XMEML; timeline and speed validation;
  sync/multicam full overlap; Android VFR recording pinned in an optional
  release check.

## Detail Files

Verbatim notes for each range; open the one covering the version you need
with `muse.read` for exact wording, PR numbers, measurements, or rationale.

- `CHANGELOG-4.40.16-4.36.0.md` — 4.40.16 down to 4.36.0: unread-option and
  as-typed refusals, language codes, `--fps` rationals and zero, complex-
  script captions, timeline validation, side-file locks, XMEML export,
  composite times, track labels, `setup --preview`, bed start times,
  karaoke mux, join duration, placement speed, png-sequence, true-peak
  ceiling, Python 3.10 deprecation, band windows, gain envelope, EQ.
- `CHANGELOG-4.35.0-4.27.0.md` — 4.35.0 down to 4.27.0: pan, crop-path,
  loudness bands, true-peak limiting, NVENC, silence hint, benchmark,
  safe zones, speedramp `--speed`, TS/PS picture clock, usage log,
  `scenes.py --find`.
- `CHANGELOG-4.26.5-4.20.3.md` — 4.26.5 down to 4.20.3: TS/PS seeks,
  container refusals, AAC coder, SKILL.md shrink, join default,
  `--json-brief`, fused render, preview/audition, caption cue ends and
  digit rules, overlay emoji removal, change-grid, crop alias, FCPXML
  colour formats.
- `CHANGELOG-4.20.2-4.12.0.md` — 4.20.2 down to 4.12.0: overlay emoji
  deprecation, zero refusals, `--compare-project`, house encoder settings,
  silence audition, protocol allow-list and roots, premultiplied colour,
  zoom, untested FFmpeg, frame timing, expect-removed, word cuts.
- `CHANGELOG-4.11.0-4.6.0.md` — 4.11.0 down to 4.6.0: expect-audio-changed,
  copy-span verification, placement, `.mxf` refusal, changelog fragments,
  4.8.0 alpha/pictographs/mixing, multitrack audio, HDR tag agreement,
  startup speed, J/L-cuts.
- `CHANGELOG-4.5.3-4.1.3.md` — 4.5.3 down to 4.1.3: chapter retiming and
  guards, crop fraction, timecode relabel, `wrote`, font substitution,
  millisecond frames, mute/fade/duration, MCP Windows, look enlargement,
  mostly-bars warning, AAC hang, corrected commands, split-output refusal,
  half-frame rounding, alias spellings, edge values and range step.
- `CHANGELOG-4.1.2-4.0.0.md` — 4.1.2 down to 4.0.0: shortened-option
  refusal, guessed-name answers, stumbles, showcase, release recovery,
  and the 4.0.0 break (stability split, loudness default, unnamed-language
  refusal, review page, AAC join drift, path and input-name rules).
