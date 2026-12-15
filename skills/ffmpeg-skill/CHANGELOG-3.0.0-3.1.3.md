# Changelog detail — 3.1.3 down to 3.0.0

Verbatim release notes, as originally published, for 3.1.3 down to 3.0.0: message escaping, dropped audio tracks, lean-build fallbacks, filler priming, Pages landing page, failure reasons, and the 3.0.0 break (floors, contract 2.0, cut defaults). The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.1.3

_Automated release: version and notes generated from pull requests merged since 3.1.2._

### Fixed

- A command-line argument carrying a line break or a control character (a crafted file name) reached
  `error.message`, `error.hint` and the diagnostics verbatim, where a newline could open what reads
  as a new line of instructions for the calling agent. Such an argument is now written escaped
  (`\n`, `\x1b`, `\u202e`) wherever a message prints it, as given, resolved or as a file name, and
  any C0/C1 control, line separator or bidi mark left in a message is escaped too. Ordinary paths,
  Windows backslashes included, and the line breaks a tool writes itself (an ffmpeg stderr tail)
  read as before (#400).
- Every writing tool, not only `cut.py`, kept one audio track of a source with several without
  saying so (fit, color, loudness, audio, overlay, ...: the shape of #397). `emit()` now compares
  the first input's audio tracks with the written file's and records an `audio_tracks_dropped`
  warning and a notes line when the output kept sound but fewer tracks; a run told to drop the sound
  (`--no-audio`, a picture-only output) reports nothing.
- `grid.py` (labels, the default) and `scenes.py --sheet` (timecode stamps) failed on a build
  without `drawtext`, as `look.py` did in #394. Both draw the picture without the text and record
  the fallback (`grid_no_drawtext`, `scenes_sheet_no_drawtext`) and a notes line.
- Escape control characters from arguments in messages; report dropped audio tracks from every tool; grid/scenes without drawtext (#405)

## 3.1.2

_Automated release: version and notes generated from pull requests merged since 3.1.1._

### Fixed

- A build without libass (Homebrew's plain `ffmpeg`) failed `caption.py` with an unclassified
  parse error ("No option name near ...") after a `--dry-run` that passed, and `render.py`'s
  caption stage the same way. `caption.py` (and `graphics.py`'s libass route) asks the build for
  the filter first, dry run included, and refuses with `kind: ffmpeg`, `reason: filter_missing`
  and the fuller-build line; the subtitle path is passed as `subtitles=filename=` / `ass=filename=`,
  so a run that still reaches ffmpeg gets "No such filter" (#393).
- `look.py` on a build without `drawtext` failed its default sheet while `doctor` called `look`
  usable. The sheet is drawn without timecode stamps, recorded as fallback `look_no_drawtext` and
  a notes line (#394).
- Emoji that libass drew as empty `.notdef` boxes (Apple Color Emoji on macOS) were reported as
  `emoji_monochrome` with `verified: true`. `doctor`'s `fonts.emoji` gains `libass_glyph`, from a
  render compared with a code point no font has (a `--fonts-dir` is searched too); when it is
  false and no emoji assets resolve the mode is `none` (`png` with assets): `caption.py --emoji auto` leaves the emoji out of the drawn text with an
  `emoji_not_drawn` warning, as on a machine with no emoji face, and `--emoji mono` refuses (#395).
- An SRT given to `caption.py --text` (or `render.py --cues`) was burned in line by line, cue
  numbers and timing lines included, as `verified: true`. A bare `A --> B` timing line marks the
  file as an SRT and is refused with a pointer to `--srt` (`kind: input`) (#396).
- `cut.py` kept one audio track of a source with several, silently, on a stream copy too. The
  result says so: `dropped_audio_streams`, an `audio_tracks_dropped` warning and a notes line (#397).

### Changed

- docs: SKILL.md restructured, no behavior change. Quick start, Workflow 0-8, ask/assume, the
  does-not-decide line, the report template and the request table stay; the long forms moved
  unchanged to new `references/flags.md`, `workflow.md`, `report.md`, `requests.md` and
  `timestamps.md` (shipped in the npm package). The description is three sentences.
- Fix #393-#397: lean builds, tofu emoji, SRT as --text, dropped audio tracks (#399)
- docs: SKILL.md restructured, no behavior change (#392)

## 3.1.1

_Automated release: version and notes generated from pull requests merged since 3.1.0._

### Changed

- The GitHub Pages site opens on a landing page (`site/index.html`, one static HTML file in the
  Velisa design, English and Japanese) instead of a copy of the README. The README moved to
  `readme.html`; the other pages are unchanged. `build_pages.py` copies `site/` to the site root
  and fails on a relative link in it that points nowhere, as it already did for the Markdown.
- Two demos from AI-generated footage: `reframe_talk` (a speaker kept in a 9:16 crop with
  `--crop-x`) and `filler_en` (two hesitations cut from English speech). The README and the demo
  gallery show GIFs; the landing page plays both as MP4 with sound (`site/media/`), built by
  `demos/pages_videos.py` with the skill's own grid.py, graphics.py, join.py and look.py.

### Fixed

- `silence.py --filler --transcribe` found no filler words on clean speech with a Whisper engine:
  Whisper writes tidy text and leaves "uh"/"um" out unless its context shows them. The filler list
  of the language asked for (English under auto) is now passed as the initial prompt (whisper.cpp
  `--prompt`, faster-whisper `initial_prompt`, openai-whisper `--initial_prompt`). On the new demo
  clip, faster-whisper base found neither hesitation without it and both with it.
- Prime Whisper with the filler list; two demos from AI-generated footage (#391)
- Pages: open on a landing page instead of a copy of the README (#390)

## 3.1.0

_Automated release: version and notes generated from pull requests merged since 3.0.0._

### Changed

- An ffmpeg failure names its cause when ffmpeg's message does: `error.reason` `disk_full`,
  `encoder_missing`, `filter_missing` (`details.name`), `input_incomplete` (no moov atom) or
  `input_unreadable`, with a hint. Kind and exit code are unchanged.
- "No local speech-to-text engine found" is `kind: missing_tool`, `reason: asr_engine_missing`
  (was `kind: input`).
- CI spreads the suite over three machines per platform (`tests/run_parallel.py --part I/N`, which
  deals the shards out by their measured cost and includes `test_contract`), so a run takes about
  a third of the 26 minutes it took on one 4-core machine. The tests themselves are unchanged.

### Fixed

- A tool killed with SIGKILL (an agent's time limit) left ffmpeg running, writing the output under
  its final name after the caller had been told the run failed. On Linux the kernel now stops
  ffmpeg with its parent (`PR_SET_PDEATHSIG`).
- The in-place re-encoding tools (fit, denoise, color, audio, deinterlace, ...) ran the whole encode
  a second time after any failure and blamed subtitle streams the source did not have; they
  retry only when the source has subtitle or data streams and the failure is not one of the
  causes above.
- `render.py` templates with a loudness stage (reels, shorts, ...) failed on a video with no audio
  after the picture stages had run, while the dry run said they would work. The stage is skipped
  and recorded (`loudness_no_audio`).
- Failures say why: ffmpeg error reasons, no orphan ffmpeg, no blind re-encode, silent templates (#389)
- ci: spread the suite over three machines per platform (#388)

## 3.0.0

What 2.x announced for 3.0: the two deprecations in `contract --json`'s `deprecated` list
(Python 3.9 since 2.10.9, FFmpeg 5.x since 2.14.0), and the `cut.py` defaults and key meanings
recorded under "Decided for 3.0" in `docs/design-decisions.md`. No new tool; tool count still 42.
`docs/contract.md` "What 3.0 changed" is the migration table; `contract --json` lists the removals
under `removed` with the version that deprecated each, and `deprecated` is empty again.
`contract_version` is 2.0. 3.0.0 ships before the 90-day half of the deprecation window passed;
the waiver is written in `docs/contract.md`.

### Added

- `probe` reports the source's start timecode: `timecode: {value, drop_frame, source}`, from the
  video stream's `timecode` tag, then a `tmcd` data stream, then the container (`null`s when none
  carries one). Additive; requested by nle-bridge-skill for OTIO/EDL/FCP7 source timecodes.

### Removed

- Running on FFmpeg 5.x (deprecated in 2.14.0). `requirements.ffmpeg` and `ffprobe` are `>=6.1`.
  Every tool refuses an ffmpeg/ffprobe whose version it reads as older than 6.1 (`kind:
  missing_tool`, `error.reason: ffmpeg_unsupported`, with install steps), instead of failing later
  on an option the build lacks; a git or vendor build whose version cannot be read is not refused.
  `doctor` lists it in a new `unsupported` key and reports `ok: false`; the npx installer prints the
  same line. The 5.x-only spellings (`drawtext`'s single-value `boxborderw`, no `text_align`) and
  CI's FFmpeg 5.1.1 static job are gone.
- Running on Python 3.9 (deprecated in 2.10.9). `requirements.python` is `>=3.10`. The npx
  installer skips an older interpreter (and warns when it finds no 3.10+); `doctor` reports an older
  one as unsupported (`ok: false`). CI's floor job is 3.10.

### Changed

- `cut.py` keeps the MP4 edit list on a single `.mp4`/`.mov` stream copy by default, so the
  picture and the sound start at `--start` (2.x shifted the timestamps with `-avoid_negative_ts
  make_zero` and showed the keyframe's pre-roll). `--no-edit-list` restores 2.x; `--edit-list` is
  still accepted.
- `cut.py` re-encodes an SDR HEVC source as HEVC by default (2.x: x264). `--no-keep-hevc` restores
  2.x; `--keep-hevc` is still accepted; `--codec` still overrides both.
- `cut.py --vfr-guard` defaults to `sampled`: a stream copy is refused on measured packet timing,
  not on the whole-file average rate (2.x's `average`, still available).
- `cut.py`'s `precision` is the least exact segment's (it equals `least_exact_precision`, which
  stays); 2.x reported the whole run's formula, which differed only for an audio-only `--segments`
  join of copied and re-encoded parts. `keyframe_snapped` equals `start_snapped`: true only when a
  copied start really moved, `null` under `--dry-run` (2.x: true for every stream copy end to end).

### Fixed

- `cut.py --vfr-guard sampled` (now the default) measured a constant-frame-rate MPEG-TS as
  variable and re-encoded it: a seek into TS lands mid-GOP, and the frame stored before the
  landing point read as a dropped frame. A seeked window is judged from its first keyframe on.

