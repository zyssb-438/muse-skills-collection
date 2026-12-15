# Changelog detail — 2.2.2 down to 2.0.0

Verbatim release notes, as originally published, for 2.2.2–2.0.0: join dry-run pending inputs, timeline export frame/FCPXML fixes, join --list, --export-timeline, and the 2.0.0 removals. The curated index is `CHANGELOG-2.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 2.2.2

_Automated release: version and notes generated from pull requests merged since 2.2.1._

- `join.py --dry-run` no longer fails a plan because one of its inputs is not written yet. The
  pending file's placeholder probe always claimed a video stream, so a TTS list with one line
  still to come was refused as an audio/video mix ("tts_01.wav has no video stream while
  tts_03.wav has one"), a list of nothing but pending `.wav` lines planned a libx264 join into
  `voice.wav`, and a `render.py --dry-run` of an audio project with one trimmed and one untrimmed
  clip failed at the join. A pending input's extension now stands in for its streams: any
  audio extension the skill reads (`.wav`, `.m4a`, `.aiff`, `.caf`, ...) means no picture. A
  join's audio rate and layout come from the inputs that exist, and each pending input is
  named -- a stderr note, the new `pending` key and `notes` -- instead of being passed over in
  silence. A pending `.mp4` next to a measured `.wav` is still refused as the mix a real run
  refuses, now naming the `.wav` and the file expected to hold a picture. With either
  `--on-missing` a dry run plans on a pending input and never lists it under `skipped`; a real
  run still refuses or skips a file that is missing when it runs, and under `skip` the note
  says when skipping would leave fewer than two inputs, which a real run refuses.
  `expected_duration` is `null` while an input is pending: the placeholder's 0 s made it negative,
  or shorter than the one clip that exists. In a video join, `notes` also says when the planned
  frame and rate (a pending first input) or xfade offsets (after a pending input) are the
  placeholder's unmeasured values. Real runs are unchanged.
- `render.py --export-timeline` writes FCPXML that validates against Apple's FCPXML 1.10 DTD:
  the music bed now comes before the chapter markers inside the first clip (the DTD's order is
  `timeMap`, connected clips, markers). 2.1.0-2.2.1 wrote them the other way round, which does
  not validate -- and Final Cut validates what it imports against that DTD.
- `--export-timeline` reads clip `in`/`out` and chapter times the way the render does (`"0:05"`,
  `hh:mm:ss:ff` at the source's fps, `@fps`). Before, any string time was a Python traceback
  with nothing on stdout under `--json` -- including the `"in": "0:00"` of `render.py --init`'s
  own starter project. A time that does not parse is now a `kind: input` failure naming the
  field (`clips[0].in`). A clip with no picture has no fps of its own, and `frame.fps` does not
  stand in for one in either path: its `hh:mm:ss:ff` needs `@fps`, as `cut.py` asks.
- `render.py` refuses, as `kind: input` naming the key, a value that is not an object where
  the run reads it. 2.2.1 died there with a traceback and nothing on stdout under `--json`. In
  the render and `--export-timeline` alike, that covers a string `frame`, a clip written as a
  bare path, a clip with no `src`, a string `audio` and a string `transition` between two or
  more clips. In the render it also covers every stage section (`"export": "reels"`,
  `"captions": "subs.srt"`) and the `snap` of a clip it cuts, up to the `--stop-after`
  stage (a `--stop-after fit` preview never reads `captions`). Nothing a full run never reads is
  refused. A single clip's `"transition": "none"` and an uncut clip's `snap` still render and
  export. `--export-timeline` still writes a timeline for a stage section that is not an
  object and lists it in `not_exported`, as 2.2.1 did.
- The exported sequence is the frame the project asks for, sized by fit.py's own rule:
  `frame: {aspect: "16:9", width: 1920}` is 1920x1080 over any source (it was 1920x2160 over a
  4K one, the height taken from the source). An aspect-only frame takes the export preset's
  size when the preset has that aspect, as the render's does. fit.py now sizes its output with
  the same shared function (`frame_size()`) and reads `--aspect` with the same parser
  (`aspect_ratio()`), which reads each side with `int()` as fit.py did, so fit.py accepts and
  sizes every `--aspect` exactly as 2.2.1 did. The export now refuses a `frame.aspect` of `16/9`
  or `2.39:1` when the render would hand it to fit.py, which refuses it too. The render's own preset match
  (`frame_from_preset()`) keeps 2.2.1's looser reading, so a `16/9` frame replaced by the
  project's `fit.aspect` renders exactly as before, and the export writes its frame.
- A render of several clips delivers that frame too. When the frame gives an aspect and one
  side, and the project's `fit` object gives no width, height or other aspect, `render.py`
  now gives fit.py that side. Before, join.py sized the join at the first clip's aspect and
  fit.py fitted the new aspect inside it: `{aspect: "9:16", width: 1080}` (`render.py`'s own
  docstring frame) over 16:9 clips came out 342x608 -- the delivered size without an export
  preset, and the size captions were burned at with one. Every other multi-clip project renders
  at the size 2.2.1 rendered.
- FCPXML describes each video asset as its own source (size and frame rate) and the sequence
  as the frame; one shared format made a 320x180 file under a 9:16 frame claim to be
  1080x1920. A clip of another aspect states its spatial conform, `adjust-conform` `fill` for
  `frame.fit: crop` and `fit` for pad; the DTD reads a missing one as fit, so a crop project
  was exported as a fit. EDL and OTIO cannot state a conform, so there the reframe is listed in
  `not_exported` with the project's `frame.fit`, as is `blur`'s blurred background in all three.

- Known, carried into a minor release (`docs/design-decisions.md` records each one):
  - A multi-clip render with `frame.fit: crop` keeps bars on every clip of another aspect than
    the joined frame, even when all the clips share one aspect: join.py pads the clips into
    the frame before fit.py crops. The exported timeline states `fill`, the project's choice.
  - A project `fit` object with its own width, height or aspect is still fitted inside a
    multi-clip join's picture, as in 2.2.1 (`fit {aspect 4:5}` under `{aspect 9:16, width 72}`
    renders 32x40 against a 72x128 sequence). Which of `frame` and `fit` wins waits for that
    release.
  - For a value that is not an object in a section a path never reads, the export and the
    render can still disagree, as in 2.2.1. Refusing it in both paths would refuse projects
    2.2.1 rendered or exported.
  - `batch.py` names every intermediate of a `.ogg`, `.opus`, `.aac`, `.aif`/`.aiff`, `.caf`
    or `.wma` source `.mp4`, so a `--dry-run` of a join step over those sources is refused as
    an audio/video mix that the real batch completes (as in 2.2.1).
- fix: join dry-run plans pending inputs; --export-timeline times, frame and FCPXML order (#290)
- ci: the auto-bump moves the roadmap's released-version sentence (#289)
- docs: roadmap names 2.2.1 as the released version (#288)

## 2.2.1

_Automated release: version and notes generated from pull requests merged since 2.2.0._

- The same check-everything-first rule as `join.py --list`, where one bad input used to cost a
  whole run: `render.py` checks every clip source before cutting the first one and names every
  missing, empty or directory source in one refusal (`problems[]`) -- before, a missing clip 7
  surfaced after clips 0-6 were cut, one missing source per rerun. `caption.py --mode mux`
  names every missing extra `--srt` track at once, before any work. `sequence.py` warns when
  frames exist past a gap in the numbering instead of silently stopping at the gap.
- fix: render/caption/sequence name every bad input before any work (#287)

## 2.2.0

### Added

- `join.py --list parts.txt` joins the segments a TTS or render step wrote, one path per line
  (relative to the list; `#` comments and ffmpeg's `file 'x.wav'` lines accepted). Every input
  is now checked before anything runs, and a missing, empty or unreadable one is named together
  with every other problem in a single refusal (`kind: input`, `problems[]`) instead of being
  found one rerun at a time; `--on-missing skip` joins the rest and lists what it left out under
  the new `skipped` key. An empty list is refused as such. Asked for by a user whose VPS short-video
  pipeline crashed when one TTS line failed and emptied its concat list.

## 2.1.0

### Added

- `render.py project.json --export-timeline edit.fcpxml|edit.edl|edit.otio` writes the project's
  cut as an editor timeline instead of rendering it -- FCPXML 1.10 (Final Cut Pro, DaVinci
  Resolve), CMX 3600 EDL (Premiere, Resolve, Avid) or OpenTimelineIO JSON. Clips keep their
  in/out and speed, `transition` becomes a cross dissolve centred on each cut (trimmed so the
  timeline is exactly `join.py`'s rendered length), `audio.music` is its own track and inline
  `chapters` are markers. Nothing is encoded. Everything else the project asks for (captions,
  graphics, overlays, the silence cut, fit, audio processing, loudness, export) is listed in the
  new `timeline` result block's `not_exported` and on stderr, never dropped silently; a file that
  exists is refused without `--overwrite`, like every output. Verified: the three formats read
  back at the right length through the reference `opentimelineio` library and its FCPXML and
  CMX 3600 adapters. Not verified here: Final Cut, Resolve or Premiere opening them (#143).

### Fixed

- `export.py`'s colour warning called a BT.2020 SDR source "HDR (BT.2020 SDR)" -- 1.x wording
  that 2.0's `hdr` contradicts. It now says "wide-gamut SDR, not HDR" for that case, and still
  points at `color.py --to-sdr` (found by eval 24 h1).
- `docs/demos.md` still printed `proxy.py --crf 34`, a flag 2.0 removed; the gallery is
  regenerated.

## 2.0.0

What 1.10.0 announced for 2.0 (`contract --json`'s `deprecated` list): four changes made, one
withdrawn (`result_v2`, below). No new feature; tool count still 42. `docs/contract.md` "What 2.0 changed" is the migration table, and
`contract --json` now lists the same under `removed`, with the version that deprecated each.

### Removed

- `--crf` on every re-encoding tool that has `--quality` (deprecated in 1.10.0): it was an alias
  of `--quality`, and argparse now refuses it. `--quality`'s default is what `--crf`'s was (18;
  `proxy.py` 30). `export.py` keeps its own `--crf` -- its preset chooses the encoder, so it is not
  an alias. A `render.py` project's `export.crf` still reaches `export.py --crf`.
- `json` and `progress` from every MCP `inputSchema` (deprecated in 1.10.0): they are transport
  flags the server sets itself, as `FFMPEG_SKILL_MCP_LEAN=1` showed since 1.10.0; that variable
  no longer does anything. A client that still sends them is not refused. The frozen MCP snapshot
  is regenerated.
- The `result_v2` preview key and `FFMPEG_SKILL_RESULT_V2` (1.10.0 deprecated the flat keys in its
  favour). It was withdrawn rather than promoted: it put a key in `metrics` or `details` by its
  value (a number in one, the same key holding `null` in the other), so a caller could not know
  where to look without the value. The flat top-level keys, typed per tool in `output_schema`, are
  the 2.0 shape -- unchanged from 1.x.

### Changed

- An existing output is refused without `--overwrite` (1.x warned; deprecated in 1.10.0):
  `kind: input`, before any ffmpeg runs, dry runs included, with a hint naming the flag.
  `FFMPEG_SKILL_NO_OVERWRITE` no longer does anything.
- `probe`'s `hdr` is true only for a PQ / HLG transfer or Dolby Vision (deprecated in 1.10.0),
  equal to `hdr_signal`, which stays. The new `bt2020_or_hdr` carries the 1.x meaning (BT.2020
  primaries count), and every editing tool routes on it, so a BT.2020 SDR source still re-encodes
  as HEVC Main10 with its own tags: tool behaviour is unchanged. `hdr_format` still names
  `BT.2020 SDR`.
- `docs/contract.md`: "Stability guarantee (2.x)"; the deprecation policy records that 2.0.0
  waived the 90-day half of its window (the deprecations date from 1.10.0, 2026-09-13; sixteen
  minor releases carried them), and `tests/test_contract.py` requires such a waiver to be stated
  there. `ctx` on `run()`/`emit()`/`die()` stays optional (docs/design-decisions.md says why).
- `render.py` refuses an existing project output before its first stage runs, not at the final
  copy after every stage had.
- `demos/build.py` clears a demo's own outputs before rebuilding it, since a tool now refuses to
  replace them.

### Also in this release

- Fix: `docs/contract.md`'s historical versions no longer move with every release. The auto-bump in `release.yml` replaced every occurrence of the outgoing version in that file, so each "Since" in "What 2.0 changes" (all 1.10.0), "Per-tool keys added in 1.17.1 / 1.18.0", `broken_inside_word` (1.18.4), "every version before 1.18.3", `examples[]` (1.21.0) and `supports_json_brief` (1.11.0) had been rewritten to 1.26.0. They are restored from git history, and the bump now lives in `.github/scripts/bump_contract_md.py`, which moves only the `skill.version` row and the example's `version`, each required exactly once.
- Tests: the 2.0 table's Since column is pinned to `_contract.DEPRECATED`, and a package.json major bump fails before the policy's window has passed (two further minors and 90 days after 1.10.0: 2026-12-12) or while a deprecated entry is still listed.
