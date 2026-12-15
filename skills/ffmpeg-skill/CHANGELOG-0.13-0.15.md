# Changelog detail — 0.15.3 down to 0.13.0

Verbatim release notes, as originally published, for filter-graph injection fixes, straighten/freeze/pad/speedramp/loop, cropdetect/deinterlace/denoise/redact/waveform, sphere. The curated index is `CHANGELOG-1.x-and-earlier.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 0.15.3 — fix a real filter-graph injection via --font fallback

Found by the same adversarial pass that produced 0.15.2, this time auditing
file-path/text escaping instead of colour flags. `overlay.py --font` and
`graphics.py`'s brand-font fallback both accept a fontconfig family NAME (not
a file path) and try to resolve it to a concrete file via `default_font_file()`
(`fc-match`) first -- but that resolution returns `None` whenever `fc-match`
isn't on `PATH` (true on some real systems, and always true on Windows, per
`default_font_file()`'s own docstring). When it returns `None`, both tools
fell back to `font='{args.font}'` with zero escaping, unlike the adjacent
`text='{escape_drawtext(args.text)}'` one line above it in `overlay.py`.
Since drawtext options are comma/colon-delimited, a font value like
`X',drawtext=text=OWNED` doesn't just fail to resolve a font -- the comma
ends the option (and the whole filter) early and starts an entirely new
drawtext filter, which actually rendered. Confirmed this is a real, working
injection (not theoretical): forced the `fc-match`-missing fallback path,
ran `overlay.py --font "X',drawtext=text=OWNED:fontcolor=yellow..."`, and the
injected "OWNED" text was actually burnt into the output picture.

Fixed by wrapping both fallback values with the existing `escape_drawtext()`
helper, matching the already-safe `text=` pattern next to it:

- `overlay.py`'s `font='{args.font}'` fallback (line ~250)
- `graphics.py`'s `font_opts()` fallback (`font='{font or brand.get(...)}'`)

## 0.15.2 — fix a real filter-graph injection via colour flags

Found by adversarial testing: every flag that string-formats a colour straight
into an ffmpeg filter graph accepted the value verbatim, with no validation.
Since ffmpeg filter options are comma/colon-delimited, a value like
`black,drawtext=text=INJECTED` doesn't just set an odd colour -- the comma
ends the colour filter early and starts an entirely new one. Confirmed this is
a real, working injection, not a theoretical one: rendered a frame with
`pad.py --color 'black,drawtext=text=INJECTED:fontcolor=white'` and the
injected text was actually burnt into the output picture.

Added `validate_color()` to `_common.py` (refuses anything that isn't a named
colour, `0xRRGGBB[AA]`, or `#RRGGBB[AA]`, optionally with an `@alpha` suffix)
and applied it to every colour-like flag that reaches a filter graph
unescaped:

- `pad.py --color`, `straighten.py --fill-color`, `waveform.py --background`
  and `--color` (new tools, this release cycle)
- `background.py --color`/`--gradient`, `fit.py --pad-color`,
  `export.py --pad-color`, `join.py --pad-color`, `overlay.py --chromakey`/
  `--font-color`/`--border-color`/`--box-color` (pre-existing tools -- this
  gap predates the recent tool additions)

`caption.py`'s colour flags were already safe (routed through the existing
`color_hex()`/`ass_color()` strict RRGGBB validators) and needed no change.

This is the same "no filter graph accepted from the caller" invariant every
other typed flag in this codebase already holds to -- colour flags were the
one place a free-form string still reached a filter graph unescaped. New
regression test proves the exploit across all 9 fixed call sites and that
real colour values still work; full suite (183 tests) and the contract suite
(67 tests) both pass.

## 0.15.1 — bug-check pass on the 39-tool set

Found and fixed while auditing the tools added across 0.13.0-0.15.0:

- `freeze.py`: `--at 0` (freeze on the very first frame -- the default when
  no `--mode`/`--at` is given at all combines with a source that starts
  right where you'd freeze it) crashed ffmpeg: the general insert-mode
  filter graph trims an empty "head" segment when `at == 0`, and filtering
  an empty stream fails. Added a dedicated `at == 0` branch that pads the
  front of the clip instead (`tpad` `start_mode=clone`), symmetric to
  `--mode extend`'s handling of the clip's end.
- `waveform.py`: `--audio-stream` was validated but never actually wired
  into the filter graph, which unconditionally read `[0:a]` -- every
  multi-track input visualized track 0 regardless of which track was
  requested, while the output's audio correctly followed `--audio-stream`.
  Now the filter reads `[0:a:{audio_stream}]`.
- `loop.py`: re-encoded with a hardcoded `libx264`/no `cfr_args`, unlike
  every other re-encoding tool -- an HDR source silently became SDR mislabelled
  BT.709, and VFR sources weren't conformed. Switched to `video_args(meta,
  ...)` and `cfr_args(meta)`, and added the `--crf`/`--preset` flags every
  other tool exposes (previously `--fast` silently had no effect).
- `_contract.py`: `cropdetect.py` always runs a real `cropdetect` measurement
  regardless of `--dry-run` (like `scenes.py`/`sync.py`/`multicam.py`/
  `report.py`), but wasn't declared in `DRY_RUN_ANALYSIS` -- the
  machine-readable contract falsely claimed `--dry-run` ran no ffmpeg for
  it. Registered alongside the other analysis-only tools.

Found via a fresh worktree off `main` post-merge, adversarial testing of
edge cases (zero/boundary values, multi-track inputs) rather than only the
happy paths the original PRs' tests covered. New regression tests for all
four; full suite (181 tests) and the contract suite (67 tests) both pass.

## 0.15.0 — 5 more tools: straighten, freeze, pad, speedramp, loop

Five more mechanical, typed-flag FFmpeg capabilities:

- `straighten.py` — rotates by an arbitrary angle for horizon correction
  (`rotate` filter), `--fit crop` (scale to fill, no visible gap) or `--fit
  pad` (keep the full picture, fill the corners). Distinct from `fit.py
  --rotate`'s exact 90-degree turns.
- `freeze.py` — holds a frame for N seconds (`tpad`/`concat`), `--mode
  insert` (pushes the rest of the clip later) or `--mode extend` (only at
  the clip's end, no push).
- `pad.py` — adds black/silent padding at the start and/or end of the
  timeline (`tpad`/`apad`). Distinct from `fit.py --fit pad`'s per-frame
  letterbox bars.
- `speedramp.py` — steps through different constant speeds across a clip
  via repeatable `--segment START-END:FACTOR` pieces (setpts/atempo per
  segment, concatenated). Distinct from `fit.py`'s single whole-clip speed
  factor.
- `loop.py` — repeats a clip `--times` N or to a target `--duration`
  (`-stream_loop`).

Same conventions as every other tool here: every numeric flag range-checked
before ffmpeg runs, no subject detection or judgement (straighten doesn't
measure the tilt, loop doesn't smooth the seam, freeze doesn't pick where
to hold -- the calling agent supplies all of that).

Registered in `_contract.py`'s `TOOL_META`/`REENCODE_META` (39 tools total,
up from 34); 19 new regression tests in `tests/test_all.py`, including a
pixel-level check that `straighten.py --fit crop` leaves no black corner.

## 0.14.0 — 5 new tools: cropdetect, deinterlace, denoise, redact, waveform

Five mechanical, typed-flag FFmpeg capabilities that had no wrapper yet:

- `cropdetect.py` — measures existing black letterbox/pillarbox bars (FFmpeg's
  `cropdetect` filter) and reports the `crop.py`-ready rectangle. Analysis only,
  writes no file. Distinct from `fit.py --fit crop`, which crops to a target
  aspect ratio it computes itself with no black-bar measurement involved.
- `deinterlace.py` — deinterlaces old interlaced source footage (`yadif`),
  `--mode frame` (keeps fps) or `--mode field` (doubles fps), `--parity`.
- `denoise.py` — video noise/grain reduction (`hqdn3d`), `--strength low/
  medium/high` or individual spatial/temporal luma/chroma overrides. Distinct
  from `audio.py --denoise`, which only touches audio.
- `redact.py` — blurs or pixelates an exact caller-given pixel rectangle for
  the whole clip (privacy/compliance redaction: faces, plates). Same
  rectangle convention as `crop.py`; does not locate anything itself.
- `waveform.py` — renders an audio track as a waveform or spectrum
  visualization video (`showwaves`/`showspectrum`), for audio-only inputs
  with no picture worth showing.

All five follow this skill's typed-flags-only convention: every numeric flag
is range-checked against FFmpeg's own real documented AVOptions before
ffmpeg runs, and none introduces any subject detection or judgement --
cropdetect measures existing bars, redact blurs the exact rectangle it's
given, neither decides what belongs in frame.

Registered in `_contract.py`'s `TOOL_META`/`REENCODE_META` (34 tools total,
up from 29); 22 new regression tests in `tests/test_all.py` cover the
functional path and validated ranges for each tool.

## 0.13.0 — add `sphere.py`: flat-viewport extraction from 360/spherical video

New tool wrapping FFmpeg's `v360` filter for the most common 360-video job: pointing a fixed,
typed camera (`--yaw`/`--pitch`/`--roll`, `--h-fov`/`--v-fov`) at an equirectangular (or
fisheye/cubemap/etc., via `--input-projection`) source and baking out an ordinary flat video.
Consistent with this skill's design boundary: it aims and extracts a viewport, it does not detect
or track a subject — that decision stays with the calling agent. Registered in `TOOL_META`/
`REENCODE_META`, 29 tools total.

