# Changelog detail — 3.15.1 down to 3.9.2

Verbatim release notes, as originally published, for 3.15.1 down to 3.9.2: setup command, `.mka` audio, RTL/Chinese/Vietnamese captions, HDR RGB matrix, MCP tool selection and progress, crop_check, large-retime warning, refused-stream and audio-only-extension rules, multi-clip `fit` sizing, aif/caf/wma handling, VFR cut grid and hold/pad, cache re-keying. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.15.1

_Automated release: version and notes generated from pull requests merged since 3.15.0._

- ci: checks that stop fixes from fixing earlier fixes (#632) (#635)

## 3.15.0

_Automated release: version and notes generated from pull requests merged since 3.14.1._

- feat: add npx ffmpeg-skill setup, one command for a new machine (#634)

## 3.14.1

_Automated release: version and notes generated from pull requests merged since 3.14.0._

- fix: treat Matroska .mka output as audio (#595)

## 3.14.0

_Automated release: version and notes generated from pull requests merged since 3.13.2._

### Added

- Compare a requested source in-point with the cut's first frame using `look.py --compare-at` (#606).
- Keep common two-character words together in Chinese phrase wrapping (#569).
- Report measured picture placement after reframing in export and render results (#548).
- Treat `.mka` as audio-only. Audio encodes use FLAC, and compatible cuts can copy the original audio codec (#539).

### Changed

- Label platform-export loudness measurements with their correction status (#609).

### Changed

- Read drop-frame caption cues and warn when a cue rate disagrees with the video probe (#580).

### Fixed

- Preserve reading order and edge punctuation in generated right-to-left captions (#623).
- ci(release): the version no longer depends on a PR's title (#631)
- Preserve reading order in right-to-left captions (#625)
- Report measured picture geometry from export and render (#618)
- Keep common Chinese caption words together (#619)
- Compare a requested cut in-point with the output start (#614)

Closes: #548, #569, #606, #623
- Send live FFmpeg encode updates to MCP callers that request progress (#574).
- Check Vietnamese font coverage separately and use it for tone-marked captions (#608).
- Draw still waveforms around supplied cut points with `waveform.py --at` (#450).
- Crop checks report sampled review times for inspecting discarded motion or detail (#570).

## 3.13.2

_Automated release: version and notes generated from pull requests merged since 3.13.1._

- Document a full subtitled Reels edit from spoken footage (#616)
- Check Whisper engine startup in doctor (#592)
- Protect and bind resolved image sequence frames (#602)

Closes: #563, #577, #607

## 3.13.1

_Automated release: version and notes generated from pull requests merged since 3.13.0._

### Fixed

- **An HDR or BT.2020 RGB source is re-encoded with the matrix its output is tagged with (#544).**
  The 10-bit line that keeps such a source's colour (x265 Main10 by default, `--codec hevc`,
  `av1` and `prores`, `export.py --preset youtube-hdr` and `youtube-av1`) left the RGB-to-YUV
  conversion to FFmpeg. A source whose matrix tag is `gbr` (FFV1, PNG, qtrle and most RGB
  codecs) failed inside ffmpeg in every tool that re-encodes (`-colorspace gbr` is no encoder
  option); one with no matrix tag was written as BT.601 YUV tagged bt2020nc, so a player that
  follows the tag showed C03028 as C53525 (up to 15 of 255 off on FFmpeg 6.1.1). The conversion
  now names the matrix the line tags (bt2020nc), in the single-source tools, `join.py`,
  `multicam.py`, `broll.py` and `overlay.py --video`. YUV sources and SDR RGB sources are
  unchanged, and so are the 8-bit BT.709 lines given such a source (`export.py`'s fixed presets,
  `grid.py`) and the alpha lines. Measured on FFmpeg 6.1.1 only.
- fix: align HDR RGB conversion with its matrix tag (#560)

Closes: #544

## 3.13.0

_Automated release: version and notes generated from pull requests merged since 3.12.2._

- MCP can advertise a comma-separated selection via `FFMPEG_SKILL_MCP_TOOLS` (#573).
- fix(fit): report structured retime details (#597)
- docs: offer opt-in standalone edit review (#599)
- fix(join): accept tab-separated ffconcat directives (#598)
- feat(mcp): advertise a named selection of tools (#604)

Closes: #573

## 3.12.2

_Automated release: version and notes generated from pull requests merged since 3.12.1._

- fix: select WAV from the RIFF input header (#591)
- feat(doctor): report the FFmpeg build license (#603)
- fix: bind parsed side inputs in saved plans (#601)

Closes: #518, #564, #578

## 3.12.1

_Automated release: version and notes generated from pull requests merged since 3.12.0._

- test: retain diagnostics for open-GOP cut failures (#593)

## 3.12.0

_Automated release: version and notes generated from pull requests merged since 3.11.3._

### Added

- A completed `fit.py --fit crop` can report `crop_check`, an advisory measurement
  of discarded luma motion or detail with a suggested crop anchor (#570).
- feat(fit): report what a crop cuts away (#585)
- fix: refuse picture deliveries under audio-only filenames (#594)
- fix(render): apply crop to each clip before joining (#590)

Closes: #551, #552

## 3.11.3

_Automated release: version and notes generated from pull requests merged since 3.11.2._

- docs: explain execution guards up front (#586)
- fix(cut): verify the total duration of copied segments (#589)

Closes: #557, #571

## 3.11.2

_Automated release: version and notes generated from pull requests merged since 3.11.1._

- fix: require execution evidence for result claims (#588)

## 3.11.1

_Automated release: version and notes generated from pull requests merged since 3.11.0._

- test(export): seed the file size and loudness fixture (#587)

## 3.11.0

_Automated release: version and notes generated from pull requests merged since 3.10.2._

### Added

- `fit.py --duration` reports `large_speed_change` when the whole clip is retimed
  by a factor above 1.15 or below 1/1.15. Duration examples choose a trim or a
  speed change explicitly (#582).
- feat(fit): a large retime is never silent (large_speed_change warning) (#584)
- Build(deps): Bump sigstore/cosign-installer from 4.1.2 to 4.1.3 (#472)
- Build(deps): Bump github/codeql-action/upload-sarif (#471)

## 3.10.2

_Automated release: version and notes generated from pull requests merged since 3.10.1._

- fix(wrap): never break inside a reduplicated ideograph (看看, 试试) (#583)

## 3.10.1

_Automated release: version and notes generated from pull requests merged since 3.10.0._

### Fixed

- **A data stream the container refuses no longer costs the subtitle track beside it (#539).** The
  tools that keep a source's subtitle and data streams through one helper (`fit`, `color`, `crop`,
  `stabilize`, `graphics`, `overlay`, `audio`, `loudness`, `proxy`, `deinterlace`, `denoise`,
  `redact`, `sphere`, `straighten`, `pad --end`, `freeze` of the last frame) retried without all of
  them when one failed: an MP4 with a mov_text track and a start timecode lost the track when
  written to `.mkv`, and on FFmpeg 6.1.1 to `.mp4` too. The data stream is now retried away alone,
  as `export.py` does; the `non_av_streams_dropped` fallback carries `dropped`, the stream types
  left out, and for a source with a subtitle and a data stream `dropped_non_av_streams` is false
  when the MP4 muxer wrote the timecode track itself (a source with a data stream and no subtitle
  still reports true after its retry). `color.py --retag`'s re-encode fallback has its own copy step and is not changed.
- **`metadata.py` refuses a stream the output container cannot take as a copy, before ffmpeg runs
  (#539).** A SubRip MKV written to `.mp4` (a mov_text MP4 to `.mkv`, a timecode track to Matroska,
  an attachment outside Matroska) failed inside ffmpeg after a dry run that said completed; it is
  `kind: input` now, a dry run included, with a hint naming `export.py --preset copy`. An MP4 with
  a start timecode, which FFmpeg 6.1.1 would not copy even into `.mp4`, is written: the timecode
  track alone is left out of the copy and the muxer writes it again (`.m4v` too). `.m4a` is judged
  as the MPEG-4 family it is: sound with a SubRip track is refused there as well.
- **A tool that writes a picture refuses an audio-only output extension (#539).** `fit`, `pad`,
  `speedramp`, `reverse`, `loop` and the other picture tools completed with H.264 inside `-o x.m4a`
  and failed in the muxer for `-o x.wav`. Both are refused before ffmpeg runs (`kind: input`,
  reason `output_extension_audio_only`), dry runs included; `metadata.py` refuses it for a source
  with a picture, and `waveform.py`'s own refusal carries the same reason. A stream copy by
  `sync.py --replace-audio` is not covered.
- **An audio output of `audio.py` or `loudness.py` keeps a late sound in place (#539).** A source
  whose sound starts after its picture was written from the sound's first sample, so a `.wav`,
  `.flac` or `.m4a` extraction played that much early. The lead is written as silence, as
  `cut.py --accurate` writes it, for the track `--audio-stream` selects, and reaches the encoder in
  frames of 4096 samples (FFmpeg 9's FLAC encoder refused the one large frame the pad produced).
  Beside a copied picture nothing changes.
- **`graphics.py`'s 0.3 s fades and the lower third's slide fit a short window (#539).** In a
  `--start`/`--end` window under 0.3 s the text never faded out, and between 0.3 and 0.6 s its
  brightness jumped; the lower third's bar jumped back in a window under 0.7 s. Each fade is cut
  to half the window and the slide shares it 4:3, on drawtext and on the ASS route; the sticker's
  pop is cut with its fade on both routes, and a lower third whose slides fill the window draws no
  rest phase (its emoji showed for one frame).

Checked on FFmpeg 6.1.1 (Linux) only. Left open in #539 for a decision: `caption.py`'s burn and
`waveform.py` drop the source's subtitle track, and `cut.py -o x.mka` re-encodes a picture into the
`.mka`.
- fix: a refused stream costs only itself, and an output is what its name says (#554)

## 3.10.0

_Automated release: version and notes generated from pull requests merged since 3.9.3._

### Changed

- **A `render.py` project of several clips takes its picture size from the `fit` object, as a
  one-clip project does, in the render and in `--export-timeline` (#526).** fit.py gets the
  `fit` object's aspect, mode, width and height and the frame's only where the object has none,
  and the exported sequence (FCPXML, EDL, OTIO) is sized, and timed, from the same merge.
  Before, a multi-clip render fitted the object inside the joined picture and the export sized
  the sequence from `frame` alone, so the two disagreed. Over two 160x120 clips: frame 16:9 with
  `fit` 1:1 rendered 120x120 against a 160x90 sequence (now both 120x120); frame `{aspect 16:9,
  width 320}` with `fit {aspect 4:5, fit crop}` rendered 192x240 against 320x180 (now 320x400);
  frame 1:1 with `fit {width 200}` exported 120x120 (now 200x200, as rendered); frame
  `{width 320, height 180}` with `fit` 1:1 rendered 180x180 (now 320x180, as exported: two
  sides given are kept, as for one clip); frame 16:9 at 25 fps with `fit {fps 24}` exported a
  25 fps sequence (now 24, as rendered). A frame of one side now gives join.py the other side
  rounded as fit.py rounds it: `{width 100}` over 4:3 clips rendered 100x74 against a 100x76
  sequence (now 100x76). Where the `fit` object gives that side itself the join is sized from it
  (`{width 100}` with `fit {width 200}`: 200x150 both), and a key the `fit` object gives as `null` counts
  as not given, in the render as in the export. The clips are joined at the rate the render delivers, the
  `fit` object's where it gives one: joined at the frame's 25 fps and conformed to `fit {fps 24}`, two
  0.7 s clips rendered 35 frames against a 34-frame sequence. A multi-clip export now refuses a `fit.aspect` or `fit.fit` that fit.py
  refuses, as a one-clip export already did. One-clip projects render and export as before.
  Which multi-clip projects change is listed in `docs/design-decisions.md` ("After 3.9.3").
- feat: a render of several clips takes its size from fit, and its timeline says so (#553)

## 3.9.3

_Automated release: version and notes generated from pull requests merged since 3.9.2._
### Fixed

- **`.aif`, `.aiff` and `.caf` outputs are written; a `.wma` output the run would encode into is refused (#517).** The audio
  extensions the skill reads were wider than the ones it had a codec for, and the rest were taken
  for a video container: `cut.py` (except a stream copy of PCM), `audio.py`, `silence.py` and
  `loudness.py` given `-o x.aiff`
  (or `.aif`, `.caf`) failed inside ffmpeg (`kind: ffmpeg`) after a dry run had planned it, an
  audio `join.py` refused it as a video container and `render.py`'s podcast delivery as a copied
  `.mp4`. They are written as 16-bit PCM (`pcm_s16be`, the AIFF and CAF muxers' own codec; a
  stream copy keeps a PCM source's), lossless like `.wav`, so a bitrate is refused for them. (`cut.py --accurate` reports `precision: sample` for them, as for `.wav`.) `-o
  x.wma` completed, verified, with H.264 and AAC in an ASF file; a run that would encode into `.wma`
  is now refused as `kind: input` (reason `output_extension_unsupported`, a hint naming the
  extensions the tools write), dry runs included, whether the name came from `-o` or a `.wma`
  input's default, and before `loudness.py`'s and `silence.py`'s measuring pass. A stream copy of
  WMA sound into `.wma` (`cut.py` without `--accurate`, `--segments` too, and `metadata.py`) is
  kept, as it was; a copy that `cut.py`'s length check would re-encode is refused instead, the
  copy removed (`--tolerance -1` keeps it). A copy that fails leaves the file `--overwrite` named untouched. A `render.py` project is
  refused where it would write a `.wma`: a single uncut WMA clip no stage touches is delivered as it
  was, and a `--stop-after` preview is not refused for a delivery it does not write. Checked on FFmpeg 6.1.1 by probing the written files
  (wmav1 and wmav2 sources).
- **A still picture given to `export.py` or `join.py` is refused as an input, naming `insert.py`
  (#531).** `export.py STILL` wrote one frame (0.04 s) with `verified: true` in each preset tried
  (`youtube`, `reels`, `h265`, `prores`, `copy`, and `prores4444` from an RGBA still; `gif` failed
  in its muxer), and every preset is now refused; `join.py` joined one frame
  under `--transition none`, refused a transition as "too short" (and planned it in a dry run), and
  refused `--copy` as a stream mismatch. Each is now the refusal `cut.py` and the others give a still
  since 3.9.0, a dry run included; `insert.py STILL --duration T` makes the clip. A `render.py`
  project with a still clip meets it through its join or export stage.
- fix: aif, aiff and caf outputs are written, a .wma encode is refused; a still given to export or join is refused (#550)

## 3.9.2

_Automated release: version and notes generated from pull requests merged since 3.9.1._

### Fixed

- **A variable-frame-rate cut lays its frame grid from its start (#538).** `cut.py --start`
  (plain and `--accurate`) and `fit.py --method trim --from-center` conform a VFR picture and
  then drop their seek margin on the output side; the grid was laid from the first decoded frame,
  so the cut landed between two slots and the encoder's rate rounded the picture again. On a
  27 fps average clip `cut.py --start 0.45` showed every flash 24 ms after its beep, `--start 0.2`
  33 ms, and `fit.py --duration 3.1 --method trim --from-center` 24 ms; the grid is now laid
  from the cut (a frame takes the slot its time rounds to and stays until the next frame's
  slot, so a slot inside a gap keeps the frame before it), and the same runs measure -13, -4 and -13 ms
  (the 27 fps grid's own rounding). A constant-rate source and `fit.py --fps` are unchanged.
- **A variable-frame-rate hold or pad at the start keeps its last frame (#538).**
  `freeze.py --at 0` and `pad.py --start` without `--end` conformed after `tpad`'s start pad,
  which passes the clip's end on without the pad, so the conform ended at the last frame's start:
  134 frames of 135 for `--hold 1` / `--start 1` on a 27 fps average clip. A VFR picture is now
  conformed before `freeze.py --at 0` holds it and before `pad.py` pads it (with or without
  `--end`), and the hold or the padding ahead of the clip is whole frames of the delivered rate,
  with the sound delayed by the same frames (`--start 0.5` pads 14 frames, 0.519 s, as a
  constant-rate source pads whole frames of its own rate). Constant-rate sources are unchanged.
  Measured on FFmpeg 6.1.1; CI runs 7.1, 8 and 9.
- fix: a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#549)

