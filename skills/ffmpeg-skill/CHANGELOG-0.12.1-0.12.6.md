# Changelog detail — 0.12.6 down to 0.12.1

Verbatim release notes, as originally published, for stream-preservation audit, mux keeps existing subtitles, color --correct extensions, stabilize tripod/crop, Windows drawtext crash. The curated index is `CHANGELOG-1.x-and-earlier.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 0.12.6 — stop shipping `__pycache__` in the npm tarball

`package.json`'s `files` array scopes the tarball to `bin/`, `scripts/`, `mcp/`, `references/`,
`SKILL.md`, `README.md` and `LICENSE`, but a `files`-scoped pack does not automatically respect
`.gitignore` the way a plain `git`-tracked-files pack would — the 0.12.5 tarball on npm shipped
every `scripts/__pycache__/*.pyc` a local interpreter had produced (interpreter-version-specific,
harmless at runtime since Python regenerates them, but ~45% of the package's unpacked size for
nothing). Added an explicit `.npmignore` for `__pycache__/`, `*.pyc`, `*.pyo`, which npm honors
even when `files` is set. Unpacked size drops from 913.7 kB / 64 files to 496.8 kB / 40 files.

## 0.12.5 — fix Windows `drawtext` crash (#100), and 4 smaller review findings

`look.py`, `scenes.py --sheet`, `overlay.py --text` and `graphics.py` could crash on real Windows
FFmpeg builds (confirmed on winget's gyan.dev 9.x): `drawtext`'s own fontconfig resolution dies
with an access violation whenever it has to resolve a font by family name, with or without a
valid `fonts.conf` — and `doctor` reported `missing required: none`, since `-filters` correctly
lists `drawtext` as present; the crash only ever surfaced as a runtime failure, the exact thing
the step-0 capability check exists to prevent.

- All four tools now resolve a concrete font file by default (`default_font_file()` in
  `_common.py`: a well-known system font path on Windows, `fc-match` on Linux/macOS) and emit
  `fontfile=` instead of `font=` whenever one can be found — `fontfile=` skips fontconfig
  entirely, the one form confirmed not to crash. `font=` remains the fallback when nothing can be
  resolved, unchanged from before.
- `doctor` now actually renders one frame through `drawtext` instead of trusting the `-filters`
  listing alone. A confirmed crash (killed by signal on POSIX, an access-violation-style exit on
  Windows) downgrades `filter:drawtext` from "listed" to `missing`, with the crash detail in
  `errors[]`; an ordinary nonzero exit proves nothing either way and leaves the listing-based
  result standing (same "unknown is not missing" principle used everywhere else in capability
  detection).
- `scenes.py --sheet` gained `--no-timecode`, matching `look.py`, as a way out if drawtext is
  ever genuinely unusable on a machine.
- Fixed a `SyntaxWarning: invalid escape sequence '\;'` in `_common.py`'s `shell_quote()` (a stray
  backslash before an already-unescaped character; harmless today, an error in a future Python).
- README's Quick Start script examples now note that Windows/Git Bash needs `python`, not
  `python3` (`bin/install.js` and `doctor`/`contract` already handled this; the raw examples
  didn't say so).
- SKILL.md's Gotchas section documents the crash and the fixes above.

Thanks to [@willy92wins](https://github.com/willy92wins) for the detailed repro in #100.

## 0.12.4 — `stabilize.py` gains `--tripod` and `--crop` (#96)

A follow-on audit of the same class of gap 0.12.3 closed in `color.py --correct`: scripts that
wrap a real FFmpeg filter but only expose a subset of what that filter actually supports.
`stabilize.py` wrapped `vidstabdetect`/`vidstabtransform` with only `--shakiness`/`--smoothing`/
`--zoom`, leaving two genuinely useful, real options unreachable:

- `--tripod`: virtual tripod mode (`vidstabdetect`'s `tripod=1`, `vidstabtransform`'s own
  `tripod=1`, equivalent to `relative=0:smoothing=0`) locks every frame to one fixed reference
  frame instead of following the camera's intended motion — for a shot meant to be static but
  nudged, or one you want dead-locked rather than merely smoothed.
- `--crop {keep,black}`: what happens to whatever edge `--zoom` doesn't crop away.
  `vidstabtransform`'s `crop=0` (the previously hardcoded default, "keep") stretches border
  pixels; `crop=1` ("black") was unreachable — the only prior workaround was cropping in further
  with `--zoom`, at the cost of framing/resolution.

Both are typed flags (`--crop` restricted to the filter's own two real option names via
`choices`), verified against `ffmpeg -h filter=vidstabdetect`/`vidstabtransform`'s real AVOptions
before implementation, with new regression tests that actually run both flags end-to-end and
check the output's duration/resolution. (`silence.py`, `audio.py`, `loudness.py`, and `fit.py`'s
`minterpolate` usage were also checked against their real filters' full option sets and found
either not applicable — `silence.py` doesn't wrap `silenceremove` at all, it does its own
`silencedetect` + range-trim — or already adequately covered.)

## 0.12.3 — `color.py --correct` gains gamma, lift/gain, levels and curves

Closes a long-standing, documented gap: the downstream `color-grading-skill` has carried
`GAMMA`/`LIFT`/`GAIN`/`LEVELS`/`CURVES` in its own `UNSUPPORTED_OPERATIONS` because
"ffmpeg-skill exposes no typed X filter in its public contract". `--correct` gains five more
typed flags, all folded into the same fixed filter chain the existing `--exposure`/`--contrast`/
`--saturation`/`--temperature`/`--tint` already build — no new mode, no filter string ever
accepted from the caller:

- **`--gamma`** (0.1..10, default 1=unchanged): `eq`'s own `gamma` option, added to the same
  `eq=contrast=...:saturation=...` term contrast/saturation already use, not a second `eq` call.
- **`--lift` / `--gain`** (-1..1 each, default 0=unchanged): classic three-way colour correction,
  extending the same `colorbalance` call `--tint` already used for midtones — `--lift` sets the
  shadow channels (`rs=gs=bs`), `--gain` the highlight channels (`rh=gh=bh`), the same
  all-three-channels-together convention `--tint` uses for `rm/gm/bm`. Confirmed against
  `ffmpeg -h filter=colorbalance`: `rs/gs/bs`, `rm/gm/bm`, `rh/gh/bh`, each documented -1..1.
- **`--levels-in-black` / `--levels-in-white` / `--levels-out-black` / `--levels-out-white`**
  (0..255 each, defaults 0/255/0/255=unchanged; rejects `in_black >= in_white` or
  `out_black >= out_white` before ffmpeg runs): `colorlevels`, whose real parameters
  (`ffmpeg -h filter=colorlevels`) take fractional 0.0..1.0 input/output black/white points, not
  0..255 — this tool exposes the familiar 8-bit unit and divides by 255.0 when building the
  filter, the same "human unit in, filter's native unit out" convention `--temperature` already
  uses. The `colorlevels=` term is only added to the chain when at least one of the four flags is
  given; an all-default `--correct` call adds no `colorlevels` term, matching how every stage in
  this chain is either always present at its own no-op default or (for this new pair) omitted
  entirely when unused.
- **`--curves PRESET`** (argparse `choices`, default: none, no `curves=` term added): the `curves`
  filter's own built-in presets, read from `ffmpeg -h filter=curves` rather than assumed:
  `color_negative`, `cross_process`, `darker`, `increase_contrast`, `lighter`,
  `linear_contrast`, `medium_contrast`, `negative`, `strong_contrast`, `vintage` (the filter's own
  11th choice, `none`, is omitted from `--curves`'s choices since leaving the flag unset already
  gets that identity result without adding a filter term for it).
- Contract: `color`'s optional capabilities gain `filter:colorlevels` (`when: "--correct with any
  --levels-*"`) and `filter:curves` (`when: "--correct --curves"`). No change to any existing flag,
  contract field, MCP schema or tool semantics.
- Tests: 5 real-media tests in `tests/test_all.py` mirroring the existing `--correct` style —
  gamma/lift/gain run and measurably change signalstats luma, levels narrows the measured dynamic
  range, curves runs and preserves geometry/duration, and out-of-range or inverted values for
  every new flag (`--gamma`, `--lift`, `--gain`, `--levels-in-black`/`--levels-in-white` inverted,
  `--levels-out-black`/`--levels-out-white` inverted, an invalid `--curves` choice) are each
  refused before ffmpeg ever runs, with no partial output.

## 0.12.2 — `caption.py --mode mux` no longer drops the input's existing subtitle track(s)

Found while discussing a real use case (adding both an English and a Japanese soft subtitle
track to a foreign video) and reproduced directly: chaining `--mode mux` once per language —
the natural way to build a multi-language subtitle set — silently dropped every earlier
language but the last, because the mode's `-map` list never included the main input's own
existing subtitle stream(s), only the freshly-added one. Same class of bug fixed across
`fit.py`/`color.py`/`graphics.py`/`overlay.py` in 0.12.1/#91 (deliberately scoped out of that
pass since burn mode raises a real design question mux mode doesn't have: mux mode explicitly
promises "copies video/audio untouched, adds the SRT as a soft, toggleable subtitle stream", so
keeping what was already there has one obvious answer). Existing tracks are now mapped and
stream-copied (`-c:s:i copy` per existing index) ahead of the new one, whose own `-c:s`/
`-metadata:s:s:N` now target its real index instead of always `0`. Closes
[#93](https://github.com/kajisho5/ffmpeg-skill/issues/93).

## 0.12.1 — Stream-preservation audit: subtitle/data streams no longer silently dropped by picture-only edits

Prompted by an external review pushing back that "feature-complete" for this project now means
proving reliability, not adding tools. Audited all 28 tools against a real fixture carrying
video + audio + subtitle + chapters, by actually running each tool and `ffprobe`-ing its output
rather than reading the code and guessing (an ad hoc pass, not itself checked in as a test). The
checked-in regression test below covers the four tools this pass actually changed, against a
narrower existing fixture (video + audio + two subtitle tracks, no chapters).

- **`fit.py`, `color.py` (`--correct`/`--lut`/`--to-sdr`), `graphics.py`, `overlay.py`: kept the
  source's subtitle/data streams instead of silently dropping them.** Each of these builds an
  explicit `-map` list naming only the video and audio streams it re-encodes; a source with an
  embedded subtitle track (or a data stream) lost it with no signal to the caller, even though
  the operation never touched it. `chapters` already survived regardless (`-map_chapters`
  defaults independently of `-map`) — this was specifically about subtitle/data. Each of the four
  now tries `-map 0:s? -map 0:d? -c:s copy -c:d copy` alongside its existing maps first (a no-op
  via `?` when the source has none), falling back to the original video+audio-only command only
  if that combined attempt fails (e.g. a subtitle codec that can't be stream-copied into a
  changed output container) — the same fallback shape `color.py --retag` already used for this
  in 0.12.0. `--json` gains `dropped_non_av_streams` (`true` only when that fallback was actually
  needed), matching the field name `--retag` already introduced.
- **Deliberately left as-is, tracked in [#91](https://github.com/kajisho5/ffmpeg-skill/issues/91):**
  `caption.py`'s burn mode (whether a pre-existing embedded subtitle should coexist with a newly
  *burned-in* one is a real design question, not a clear-cut preservation fix); `audio.py` when
  its output is a video container; `join.py`/`multicam.py`/`sync.py`, which combine multiple
  separate input files or replace the audio track outright — "which input's subtitle survives"
  has no single correct answer the way a single-input picture/colour edit does, matching the
  existing "different problem shape" carve-out already used for the 0.12.0 `--audio-stream`
  extension. Attachments (`-map 0:t?`, e.g. embedded ASS fonts) are also not covered yet — no
  tool here currently reads/writes ASS-with-fonts end to end, so the risk is theoretical for now.
- Test: `test_picture_only_edits_keep_the_sources_subtitle_streams` runs all four fixed tools
  against `c_subbed.mkv` (two real embedded SRT tracks, already used by other tests) and asserts
  BOTH subtitle tracks survive and `dropped_non_av_streams` is `false`.
- **Two real regressions caught in code review before this shipped, both fixed and covered by a
  new test:** `overlay.py`'s `--image`/`--video` branches combined the pre-existing `-shortest`
  with the new subtitle map -- a subtitle ending before the main video could truncate the WHOLE
  output to the subtitle's length (reproduced: 6s video, 1s subtitle -> 1.04s output). `-shortest`
  is now used only when the source's duration is unknown; the existing `-t <duration>` (already
  there for FFmpeg 7+ precision) is used alone whenever it's known, since it only bounds the main
  input. Separately, `fit.py --method speed` retimes video/audio (`setpts`/`atempo`) but a
  stream-copied subtitle keeps its original timestamps, so it would silently desync from the
  now-faster/slower picture; `fit.py` now skips subtitle preservation specifically when changing
  speed and reports `dropped_non_av_streams: true` honestly instead. `probe()` gains an additive
  `data_streams` count (alongside the existing `subtitle_streams`) so that determination also
  catches a data-only stream with no subtitle track.

