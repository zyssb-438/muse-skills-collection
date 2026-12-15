# Changelog detail — 3.9.1 down to 3.8.20

Verbatim release notes, as originally published, for 3.9.1 down to 3.8.20: measured picture placement, still refusals, stabilize RGB, caption font reporting, VFR reverse/atempo/freeze timing, render up-front refusal, batch `{out}` and side-file rules, digit-leading brand colours. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.9.1

_Automated release: version and notes generated from pull requests merged since 3.9.0._

### Fixed

- **Caches read in a dry run and stored after the inputs changed (#540).**
  - `batch.py --dry-run` serves an item a real run would serve from the cache, as before
    (`cached: true`), but its summary line no longer counts that row's `cut.py` calls as planned:
    they are what the run that stored them measured, and the row has no
    `cut_possible_reencode_reason`. The line now says the planned calls and the cached ones apart.
    `cut_stream_copy` counts both, as a real run's does. A cached row's `verified` under
    `--dry-run` is the stored run's, which the contract now says.
  - `render.py --cache` makes a stage's key again when the stage ends and stores the artifact only
    when it is unchanged. A `--brand` logo or font (or any input) changed while the stage ran was
    drawn, stored under the old file's key, and served once the old file was put back. A stage
    whose key, made again when it ends, is not the key it started with now stores nothing and
    records a `cache_inputs_changed` skip; `batch.py` has done the same since #537. A change that
    is undone before the stage ends, the file's fingerprint restored, is not seen.
- fix: a batch dry run says a cached row's cuts apart from its plans, and render stores a stage only under the key its inputs still have (#546)

## 3.9.0

_Automated release: version and notes generated from pull requests merged since 3.8.23._

### Added

- **`fit.py` says where the picture sits in the frame it wrote (#519).** After a reframe
  (`--aspect`, `--width` or `--height`) the result carries `picture`: the picture's rectangle
  `{x, y, width, height}` in the written frame, `frame_share` (its share of the frame's area),
  `scale` (its width over the source's) and the source pixels `--fit crop` cut on each side
  (`cropped`). It is measured, not judged: ffmpeg runs the frame's own filters on a white and a
  black frame of the source's size and pixel format, and the picture is where the two differ, so
  `--aspect 9:16 --width 360` on a 640x360 clip reports 360x202 at y 218 in a 360x640 frame, as
  the written file has it (no frame of the source is decoded). A picture scaled down with no `--width`/`--height`
  asked gets a note. `subject_framing` stays in `unverified`.

### Fixed

- **A still picture given where a clip with a length is needed is refused as an input (#531).**
  `cut.py` wrote 0.04 s with `verified: true` from `--start 0` and failed as `kind: output` past
  the one frame; `fit.py --duration` refused a speed of 0.00x or wrote one frame as verified
  (`--method trim`); `freeze.py`, `speedramp.py` and `loop.py` quoted a length of 0.000;
  `metadata.py --chapters` failed inside ffmpeg. Each is now `kind: input`, naming the still and
  `insert.py`, which makes a clip of one. `freeze.py --at 0` still holds a still's one frame.
- **`look.py --at` past a still's one frame, and `--compare` past either clip's end, is refused
  (#531).** Both were `kind: output` ("not written"), where a plain clip with a time past its end
  got a `kind: input` refusal; `--compare` checked neither picture's length. `--at 0` on a TGA
  still (which image2 gives a length of one frame) wrote nothing and now shows it.
- **`stabilize.py` takes an RGB source (#531).** vid.stab aborts on RGB (a PNG still, a qtrle
  or RGB `.mov`: `kind: ffmpeg`); both passes now stabilize a YUV 4:4:4 copy, converted to BT.709
  as every SDR RGB re-encode is (an HDR or BT.2020 one by FFmpeg's own conversion, as on every
  other line), and a note says so. The output's pixel format is the encoder line's,
  as before (`probe.video.pix_fmt`).
- **`caption.py --fonts-dir DIR --font NAME` reports the font libass drew with (#531).** With no
  face named NAME in DIR, libass asks fontconfig, and the result said
  `font_used.substituted: false` whatever it got. DIR is now read for the face (`fc-scan`); without
  one, the font is reported as a run without `--fonts-dir` reports it: `substituted: true`, with a
  `font_substituted` fallback, only when fontconfig gives another family. A face counts as found
  only as libass 0.17 matches one: the folder's own files (not subfolders), by family name, or by
  full name for TrueType and PostScript name for CFF. A file is named only for a face in exactly
  the asked style (upright, regular or `--bold`) or one asked by its full or PostScript name; a
  folder holding the family in other styles only gets `file: null` and a note, since libass then
  chooses among those and the installed faces. `font_used` names one face: libass draws a glyph
  it lacks from another face, not recorded.
- feat: fit reports where the picture sits; a still where a clip is expected is refused, stabilize takes RGB input (#543)

## 3.8.23

_Automated release: version and notes generated from pull requests merged since 3.8.22._

### Fixed

- **`cut.py` says when a copied audio extraction leaves out a late sound's lead (#515).** A
  stream copy to an audio file (`-o x.m4a` without `--accurate`) starts at the sound's first
  packet, so for a source whose sound starts after `--start` the silence before it was left out
  and the extraction was early against its picture; the result only said the file was short. An
  `audio_lead_dropped` warning (`{seconds, segments}`) and a note now say how much went and that
  `--accurate` keeps it, in a dry run too (which says, for a lead of `--tolerance` or more, that a
  run re-encodes and pads instead when the copy comes out `--tolerance` or more short). The
  copy itself is unchanged.
- **`crop.py` and `stabilize.py` keep the source's subtitle track (#520).** They left it to
  FFmpeg's default stream selection, which on FFmpeg 6.1 drops an MP4's mov_text track; they now
  keep it as `fit.py` and `color.py` do, and report `dropped_non_av_streams`. Every tool that keeps
  subtitles this way (`fit`, `color`, `crop`, `stabilize`, `graphics`, `overlay`, `audio`,
  `loudness`, `proxy`, `deinterlace`, `denoise`, `redact`, `sphere`, `straighten`, `pad --end`,
  `freeze` of the last frame) now converts a text track to the output container's own format
  (mov_text in MP4/MOV, SubRip in Matroska) instead of dropping it when the container changes. A
  data stream the container refuses beside it (a timecode track into Matroska) still makes the
  retry drop both, reported as before.
- **`overlay.py --fade` fades the layer out when `--end` comes before the fade would finish
  (#517).** With `--end` at or before `--fade` an image layer faded in and vanished at full
  strength; the fade-out is now cut to the layer's window, for image and text layers alike.
- fix: a late-starting sound in a copied extraction is reported, subtitle tracks kept by crop and stabilize, an overlay's fade-out cut to its window (#542)

## 3.8.22

_Automated release: version and notes generated from pull requests merged since 3.8.21._

### Fixed

- **`reverse.py` keeps a variable-rate picture with its sound (#523).** `reverse` gives the
  reversed frames the forward timestamps in order, so a VFR source's gaps stayed where they were
  in forward time and every flash of a 27 fps average clip came 0.19 s after its reversed beep
  (0.23 s late with `--no-audio`, whose picture also ran 74 ms long). The picture is now put on
  the delivered grid before the reversal, each slot taking the last frame that starts before the
  slot ends, so the reversed clip still opens on the source's last frame; the flashes land within
  half a frame of where they belong, with and without sound (FFmpeg 6.1.1). A constant-rate source
  is reversed as before.
- **`speedramp.py`, `fit.py --method speed` and `audio.py --tempo` keep each sound where the
  retiming puts it (#523).** `atempo` lays its first window down without retiming it and sets
  everything after it about half a window early (1024 samples at 44.1 and 48 kHz): 21 ms at 1x
  and 40 ms at 0.5x in `speedramp.py`, 17-25 ms in `fit.py --method speed`, 10-31 ms in `audio.py
  --tempo` and about 100 ms through a chain of two stages (0.3). Each chain is now led by a
  window and a half of silence and a window is cut off after it, so through one stage (0.5x to
  3x) the beeps of a test clip land within 5 ms of their place on average; through a chain below
  0.5x, where a short sound is laid down as several grains, each lands within one atempo window
  (43 ms at 48 kHz) of its place instead of 70-155 ms early. A short sound at the very start
  keeps its level (a first try with half a window faded a 10 ms tone there by 7 dB, or lost it). A 1x
  `speedramp.py` segment is no longer put through `atempo` at all. The `timing.atempo` stages
  `audio.py` reports are unchanged.
- **`freeze.py --at` inside a gap of a variable-rate source keeps what follows with its sound
  (#523).** The picture after the hold came 56 ms (`--at 0.15`) and 93 ms (`--at 2.2`) early
  against its sound on a clip with gaps from 0.1 s and 2.1 s, and the picture ran short. A hold
  inside the clip now conforms the picture as it is decoded and cuts, holds and counts on the
  delivered grid, so every frame of it is there and each flash stays within half a frame of its
  beep. A hold of one frame (`--hold 0.04` at 30 fps, any source) no longer loses that frame and
  runs the rest of the picture a frame before its sound.
- Not changed: in a `render.py` project of several clips, `--export-timeline` still sizes the
  sequence from `frame` while the render reframes the join with `fit` (#526); which of the two
  wins is a decision for a minor release, with the options in `docs/design-decisions.md`.
- fix: variable-frame-rate sources in reverse and freeze, and atempo's early sound in speedramp, fit and audio (#541)

## 3.8.21

_Automated release: version and notes generated from pull requests merged since 3.8.20._

### Fixed

- **The decided items of #510.**
  - A real `render.py` run is refused before its first stage when its `--dry-run` finds that a
    stage needs a filter or an encoder this ffmpeg build lacks, with the document the dry run gives
    (kind, message, `reason: filter_missing` or `encoder_missing`, `details`, hint, `stage`). It cut and fit the
    footage first and failed at the stage that needed the filter (`--template reels --title T` on a
    build without drawtext ran `fit.py` before `graphics.py` was refused). A real run now runs its
    own dry run first, about a second for a template render. `waveform.py` with `--title`,
    `--srt` or `--text` does the same: it encoded the visualisation before its title stage was
    refused.
  - `cut.py --dry-run` says that a planned stream copy may still be re-encoded: the new
    `possible_reencode_reason` lists the `reencode_reason` values a real run may add to a plan of
    `mode: copy` (`tolerance` where the copy is judged by its written length, since the dry run
    does not know where a single copy lands; `copy_failed`, `stream_lost`, and `concat_fallback`
    for a `--segments` copy join) or `smart` (`smart_fallback`), and a `notes` line says the same.
    It is `[]` in a real run. The dry run still reads no packets for a single segment.
    `batch.py --dry-run`'s summary line says its stream copies are planned, not that they stayed
    lossless.
  - `look.py` on an HDR source in a build without zscale stays a refusal (`filter_missing`, dry and
    real); a test now pins it.
- **The four #429 items of #510, as decided.**
  - `batch.py`: a step that names no `{out}` (and no `-o` of its own) but writes its default output
    is refused (`kind: input`, `reason: step_writes_without_out`, naming the file) and the batch
    stops at that item; the later rows are `skipped: "recipe_refused"`. `metadata.py {in}` as a first
    step wrote `<stem>_meta.mp4` beside the source, the next step read the untagged source, the run
    completed verified, and the next run took the new file for an item. A dry run says so with
    nothing written; a real run has written that one file and says where. A step that only reads
    (its `output` is null: `check.py`, `probe.py`) is unchanged.
  - `render.py` delivers the SRT its captions stage generates from a `captions.text` cue file as
    `<output>.srt` (`caption_srt`), guarded with the output before the first stage; it was removed
    with the work directory. It is not delivered, with a `caption_srt_not_delivered` skip, when the
    stage came from `--cache` or the export trimmed the delivery (its cue times would be wrong).
    `batch.py` names a side file a step before the last wrote beside its intermediate (a
    `batch_side_file_not_delivered` skip) instead of losing it without a word.
  - `batch.py`'s cache keys a side input a step builds from the first step's `{in}`
    (`--image {in}.png`) by its content, per item: an edited file was served its old output. One
    built from a later step's `{in}` (an intermediate) cannot be keyed, so that item always runs
    (`cache_miss.reason: side_input_unresolved`). `render.py --cache` also keys the logo and font file
    a stage's `--brand` file names: a font replaced under the same name was served from the cache.
  - An interrupted render says what it kept: Ctrl-C during the export's `--normalize` loudness pass
    reported "nothing was written" with the export's file at the output path; the file is now named
    as kept, unverified (`output`), while a file that was there before and that the stage did not
    change is not claimed. The work directory's files are no longer listed as "still on disk" when
    the directory is removed at exit. A `batch.py` row stopped in its last step names such a file
    as `kept`.
  - A second signal during the stop (Ctrl-C reaches the whole process group, and the parent then
    sends SIGTERM) is ignored instead of raising from inside the cleanup the first one started; it
    left the output lock and its `.takeover` file beside the output.
  - From the review of #537: the up-front check of a render (and `waveform.py`) ran when the input
    came after `--` (its `--dry-run --json` were appended after it and refused, and the check was
    skipped); `batch.py` steps, an executed plan and the MCP server's raw `argv` put the flags they
    add before a `--` too, where a batch step with `--` was refused. `--srt FILE:LANG` in a batch step
    is keyed by FILE (the whole token was hashed as a path that does not exist). A batch cache entry
    stored before the `{out}` check, for a recipe with a step that names no `{out}`, is not served
    once (`cache_miss.reason: entry_predates_output_check`), so such a recipe meets the refusal. A
    stopped `project` recipe item names a delivery its render kept (`kept`). A second signal to
    `batch.py` keeps the first one's exit code and report. A render whose `--work` holds the output
    watches the export too. `cut.py --dry-run` names `tolerance` for an audio-only copy as well.
  - From the second review of #537: a batch step's `--brand` file (literal or built from `{in}`) is
    keyed with the logo and font file it names, as a render stage's and a project recipe's are. An
    item whose source or a side input changed while it ran is not cached
    (`batch_cache_inputs_changed`): it was stored under the key made before, and restoring the old
    file served an output made from the changed one. A stop after a render delivered its SRT reports
    the video as `output` (the SRT is still named as kept). `batch.py --dry-run` rows carry
    `cut_possible_reencode_reason`, which the summary line points at.
- fix: the decided items of #510 (render's up-front filter check, cut --dry-run's copy note, batch and render leftovers of #429) (#537)

## 3.8.20

_Automated release: version and notes generated from pull requests merged since 3.8.19._

### Fixed

- **`waveform.py --brand` reads a brand colour that starts with a digit, `examples/brand.json`'s
  included (#535).** It copied the brand's colours into `--color` and `--background` as
  written, and the colour check took bare hex only when it started with a letter, so the example
  brand's background `0B1D2A` and the default `101418` were refused (`kind: input`), and
  `render.py`'s audiogram stage with a brand failed with it. waveform.py now reads a brand colour as `caption.py` and
  `graphics.py` do (six hex digits, with or without `#` or `0x`); a brand colour that is a name
  or eight digits is refused there, as those tools refuse it.
- **A colour flag takes six or eight bare hex digits whatever the first one is (#535).** The
  flags `validate_color()` checks (`--pad-color`, `--background`, `--font-color`, ...) refused
  `0B1D2A`, `0B1D2AFF` or `0B1D2A@0.5` although FFmpeg reads them; `FF6A00` passed. Seven digits
  after `0x` or `#` passed the check and failed inside ffmpeg after a dry run that completed;
  they are now refused, `kind: input`, like any other value that is not a plain colour.
- fix: a brand colour that starts with a digit is read by waveform.py and by the colour check (#536)

