# Changelog detail — 0.16.7 down to 0.16.0

Verbatim release notes, as originally published, for grid origin, caption delimiter/font sanitising, escape_drawtext gaps, false-PASS and collision fixes. The curated index is `CHANGELOG-1.x-and-earlier.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 0.16.7 — fix a silently-dropped render.py fit height and a multicam.py drift-trim ordering bug

- `render.py`'s single-clip fit path only ever inherited `width`/`fps` from
  `project.frame` (never `height`), and the flag-forwarding list that turns
  `project.fit`'s own keys into `fit.py` argv had no entry for `height` at
  all. A `project.json` specifying `"fit": {"height": N}` alone built an
  empty `fit.py` argv and crashed with "nothing to do"; combined with
  another `fit` key (e.g. `duration`), `height` silently never reached
  `fit.py` and the output's height was left unchanged with no error. Fixed
  by adding the missing `frame.get("height")` inheritance and the
  `("height", "--height")` forwarding entry, matching the multi-clip `join`
  path, which already handled `height` correctly.
- `multicam.py --fix-drift` computed its audio trim start (`a_start`) in
  the source's own pre-correction time axis, but applied it via `atrim=
  start=` *after* the `asetrate`/`aresample` drift-correction filters had
  already rescaled that axis in the same filter chain -- so the trim
  landed on the wrong point once the timeline had been stretched or
  compressed by the drift ratio. `sync.py` already avoids this by seeking
  with `-ss` (an input-level operation) before its own drift filters;
  `multicam.py` now applies `atrim=start=`/`asetpts` before `asetrate`/
  `aresample` in the filter chain to match.

## 0.16.5 — fix silence.py breaking on audio-only WAV, unvalidated --fps, and a LUT-strength inversion in color.py

A deep line-by-line pass over the most-used editing tools:

- `silence.py` unconditionally appended `aac_args()` (`-c:a aac`) to its
  final ffmpeg command regardless of the output container. AAC cannot be
  muxed into a `.wav` file, so silence removal crashed outright on any
  audio-only WAV input or `-o out.wav` target -- a very ordinary case
  (podcasts, voice memos) the existing test suite happened to only cover
  with `.m4a` (where AAC is always valid, masking the bug). Fixed by
  picking the codec from the output extension via `audio_codec_for()`,
  the same helper every sibling script already uses, and by adding `-vn`
  when the output is audio-only but the input has video.
- `--fps` flowed straight into `cfr_args()` / a
  `fps or source_fps or 30.0` fallback in `crop.py`, `denoise.py`,
  `redact.py`, `sphere.py`, `straighten.py`, `join.py` and `multicam.py`
  without ever being validated. `0` is falsy in Python, so `--fps 0` was
  silently discarded and fell back to the source's own fps instead of
  erroring; a negative value passed straight through to ffmpeg's `-r`/
  `fps=` filter option, which rejects it with an unhelpful crash instead
  of a clear message naming `--fps`. Fixed by refusing `--fps <= 0` up
  front in all seven scripts, matching the guard `fit.py`/`proxy.py`/
  `background.py`/`grid.py`/`insert.py`/`sequence.py` already had.
- `color.py --lut-strength` (documented "blend LUT result with the
  original, 0..1") only branched into its blend logic for the *open*
  interval `(0, 1)` -- so `--lut-strength 0`, meant to mean "no LUT at
  all", instead fell into the "apply at full strength" fallback and
  silently graded the picture at 100%, the opposite of what was asked.
  Any out-of-range value (`2.5`, `-1`) did the same instead of being
  refused. Fixed by validating the range up front and handling `0`
  explicitly as "leave the picture untouched."
- `verify.py` built every file's output prefix from only its basename
  (`stem = outdir / f.stem`), so two files with the same name from
  different folders -- ordinary for real footage pulled from multiple
  cameras/SD cards -- resolved to the identical output prefix; with
  `--keep`, the file processed second silently overwrote the first one's
  finished output, with the report still showing PASS for both and no
  collision ever flagged. Same bug class as 0.16.4's `batch.py` fix.
  Fixed by disambiguating every colliding stem with a stable per-
  collision index before any file is processed.

## 0.16.4 — fix a silent false-PASS in check.py, an infinite loop in multicam.py, and a silent output collision in batch.py

Three unrelated bugs found in a wider audit past `caption.py`:

- `check.py`: `measure_loudness()` returns `{}` when ffmpeg's `loudnorm` JSON
  doesn't parse out of stderr (unexpected/garbled output). `main()` only
  appended the `loudness`/`true peak` rows when that measurement succeeded,
  so a failed measurement made those rows vanish entirely -- not FAIL, not
  WARN, just absent -- while `check.py` still reported an overall PASS for
  a platform with a loudness requirement it never actually verified. Fixed
  by reporting `WARN` (could not measure) instead of dropping the rows: a
  silent false PASS is worse than visible noise on a compliance tool.
- `multicam.py`: `--auto` alternates cameras with
  `while t < ref_dur: ... t += args.auto`, gated by `elif args.auto:` --
  which is only false for exactly `0`, so a negative value passed the
  check and entered the loop with `t` decreasing every iteration, hanging
  forever instead of erroring on invalid input. Fixed by refusing
  `--auto <= 0` up front.
- `batch.py`: a recipe's default output extension falls back to each
  source's own extension, so files that only differ by extension don't
  collide -- but a recipe with a fixed `"ext"` (e.g. converting a folder
  of mixed `.mp4`/`.mov` masters to one format) makes two sources with the
  same stem (`clip.mp4` and `clip.mov`) resolve to the identical final
  path (`clip_out.mp4`). `process()` had no collision detection, so the
  file processed later in sorted order silently overwrote the earlier
  one's finished output, with the cache still recording both entries as
  `"ok": true`. Fixed with a pre-flight collision check across the whole
  batch, refusing before any file is processed rather than after data is
  already lost.

## 0.16.3 — fix two more caption.py delimiter bugs: ASS override injection, SRT blank-line split

Following on from 0.16.2's `--font` fix, a closer look at `caption.py` found
two more places where user-controlled cue text (from `--text`, an SRT
file, or ASR transcription) flows raw into a delimited text format:

- ASS `Dialogue:` text treats a literal `{...}` as an override block --
  real style/animation commands (`\pos`, `\fscx`, `\t`, ...), not literal
  characters. Cue text containing braces was interpreted as those
  commands instead of read out, letting a caption reposition, rescale,
  or recolor itself or later text. Fixed by dropping `{`/`}` from cue
  text before writing the ASS `Dialogue:` line (also closes the same gap
  in the karaoke word-by-word path, which built its `{\kf..}` tags from
  the same unsanitised text).
- `write_srt()` wrote cue text raw. `parse_text_cues()` turns a bare `|`
  into a newline (the documented two-line-caption syntax), so two
  adjacent pipes (`a||b`) produced cue text containing a blank line --
  and a blank line is SRT's own block separator. Writing it raw split
  one cue into two malformed half-blocks, silently dropping the text
  after the fake boundary when re-parsed. Fixed by collapsing any run of
  blank lines within a cue's text to a single newline before writing.

## 0.16.2 — fix caption.py's --font not sanitised for ASS Style/force_style

An attack-surface audit of every call site that embeds user-controlled text
into a filter/subtitle construct found that `caption.py` was the one script
that never routed `--font` through a sanitiser before using it, unlike
`overlay.py`/`graphics.py`/`grid.py`/`look.py`, which all call
`escape_drawtext()` first. `caption.py` doesn't build a `drawtext=` filter,
though -- it embeds `--font` into two different ASS constructs
`escape_drawtext()` was never designed for: the comma-delimited
`[V4+ Styles]` `Style:` line, and the comma-separated `Key=Value` list
inside a `-vf subtitles=...:force_style='...'` option. A font name
containing a comma shifted every field after it in the `Style:` line
(size, colours, bold flag, alignment, margins); a comma or colon inside
`force_style`'s `FontName=` broke the option-list/`-vf` parsing the same
way.

Fixed with a new `ass_font_name()` helper in `caption.py` that drops
`, : \ '` and control characters from the font name outright -- the same
"no real font name needs this character, so don't chase a per-context
escape" call this codebase already made for `escape_drawtext()`'s `'`/`%`.

## 0.16.1 — fix two more escape_drawtext() gaps, and grid.py --pad's audio

Adversarial testing (deliberately hostile filenames -- very long, Unicode,
shell metacharacters, quotes, semicolons, `%` specifiers, literal filter-
graph syntax) found two more gaps in `escape_drawtext()`, the shared helper
every `drawtext=text=...` call site uses (`overlay.py --text`, the
`--font`/brand-font fallback, and 0.16.0's `grid.py` labels):

- An unescaped `;` split a filterchain exactly like an unescaped `,` does --
  minimal repro: `overlay.py clip.mp4 --text "a'b;c"` crashed real ffmpeg
  with `No such filter: 'c...'`. Fixed by adding `;` to the backslash-escape
  set.
- The quote character itself had no backslash escape that survives every
  call shape this codebase uses it in: both the existing `\'`-style escape
  and a POSIX-shell `'\''` close-insert-reopen escape parse fine in a
  simple `-vf` chain, but corrupt a `-filter_complex` chain with explicit
  `[label]` pads (grid.py's shape) -- confirmed by rendering the result:
  the text value doesn't end where the quote closes it, and trailing
  option text (`fontfile=...`, `fontsize=...`) leaks into the picture as
  literal burnt-in text. Fixed by dropping the quote character outright
  instead of escaping it -- losing one apostrophe from a label is a fair
  trade for the filter graph parsing correctly everywhere.
- `%` had the same problem the quote character did: the existing `\%`
  escape is not a real escape as far as drawtext's own text-expansion
  scanner (on by default, for `%{pts}`/`%{localtime}`/etc., a separate
  pass from the graph-level backslash escaping) is concerned -- a bare
  backslash-escaped `%` always logs "Stray % near ...", which is merely
  noisy on one ffmpeg build but a hard filtering failure that writes no
  output at all on another. No caller ever wants `%{...}` expansion, so
  `%` (and control characters, same underlying cause) are dropped outright
  instead of chasing a per-build-safe escape.

Also fixed a real bug CodeRabbit's review of 0.16.0 caught before it was
acted on: `grid.py --pad` held each shorter cell's video on its last frame
out to the longest clip, but a `--audio-from` track shorter than that was
mapped straight through with no padding at all -- the release note's "with
silence" claim wasn't true. Now `--pad` pads the selected audio track with
`apad`/`atrim` to match, and the docstring/help text describe what `--pad`
actually does (holds the last frame; does not add black video).

## 0.16.0 — add grid.py

New tool: composite `--cols`x`--rows` clips into one grid (e.g. a 4x2 wall
of takes or angles), each cell letterboxed (not stretched) to a common
`--cell-width`/`--cell-height` so mismatched aspect ratios and resolutions
line up cleanly. `--label auto` (default) burns each clip's own filename,
extension stripped, into its cell's bottom-right corner; `--label none`
turns that off. No audio unless `--audio-from` picks one input's track --
mixing every clip's audio together is rarely what a comparison grid needs,
so this tool never does it silently. Runs only as long as the shortest
clip by default; `--pad` instead holds each shorter clip's last frame (with
silence) out to the longest.

The per-cell label is filename-derived text reaching a `drawtext=text=...`
option, the same injection class fixed in 0.15.3 -- wrapped with the
existing `escape_drawtext()` helper from the start, with a regression test
that builds a clip literally named to look like a filter-graph breakout
payload and confirms it renders as inert literal text (not a new filter).

