# Changelog detail — 3.8.8 down to 3.8.4

Verbatim release notes, as originally published, for 3.8.8 down to 3.8.4: cache keys and render work directory, container naming, caller-text injection guards, EDL limits, contract/docs accuracy, flag-range and mode-irrelevant refusals, karaoke sidecar timing, sample-exact fit/broll/sync sound. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.8.8

_Automated release: version and notes generated from pull requests merged since 3.8.7._

### Fixed

- **Cache keys see every file an output depends on** (#458 A80, A81, A100, A277). `batch.py`'s
  and `render.py --cache`'s file key read the modification time in whole seconds, so a same-size
  rewrite of a file's middle within one second was served the old output; it is nanoseconds now. A
  rewrite whose mtime is set back to the old value, or a filesystem that keeps whole seconds, still
  keeps the key (no full hash: `--force` re-runs). A project recipe's key now covers every file the
  project names (cues, music, brand and its logo and font, overlays, chapters, the other clips), and
  is computed on every `--watch` pass instead of once. `render.py --cache` serves the chapters
  stage of an inline chapters list when the delivery under it came from the cache; a delivery copied
  without an export stage is a new file and still misses. Every cache key changes once with this
  release, so the first run after it runs everything again.
- **render.py's work directory belongs to one run** (A77, A98, A99). The default directory is new
  for every run (`<output>_work_<pid>_<random>`), so a later run with the same PID no longer deletes
  an earlier run's kept preview. A re-run with the same `--work` replaces the stage files an earlier
  render wrote there and nobody changed since (recorded in `.ffskill-render-stages.json`) instead of
  refusing them; any other existing file there is still refused, with `--cache` too (a cache hit
  no longer replaces it: the stage runs and refuses it, `cache.miss_reasons` says
  `destination_not_owned`). A `--dry-run` writes nothing into
  `--work` and removes a `--work` directory it had to create.
- **An output is named for what is written into it** (A83, A84, A108). `batch.py` names a `.webm`
  source's output `.mp4` (unless the recipe sets `ext`), where every WebM item was refused
  `output_container_codecs`. `render.py` with no export stage refuses an output named for another
  container than the file it would copy (`.webm`, `.mkv` for an MP4 intermediate), `kind: input`,
  before the first stage when it can tell, at the copy otherwise; it used to complete and verify an
  MP4 named `.webm`. `.mov`, `.m4v`, `.m4a` and `.3gp` are accepted for an MP4. `sequence.py --dir .`
  without `-o` writes `<folder>_sequence.mp4` beside the folder instead of a traceback.
- **Caller text no longer adds lines to a file render.py writes** (A260, A261, A263, A264). An
  inline chapter title holding a line feed, carriage return or NUL is refused (`"Intro\n0:01 Evil"`
  was two chapters, verified), and metadata.py refuses a NUL in a `--chapters` file; other control
  characters are kept. An EDL replaces line breaks and control characters in every name with a
  space, and FCPXML the characters XML cannot hold. The social pack's table escapes `|` in a file
  name and `report.py --pack` reads it back (a `|` shifted every column and marked passing
  destinations failed). A JSON file with a lone surrogate escape (`"\ud83d"`) is refused as invalid
  in a project, recipe, brand, plan, `--words` or transcript file, instead of a `UnicodeEncodeError` traceback with nothing on stdout;
  surrogates in command-line arguments are not covered.
- **An EDL refuses what CMX 3600 cannot number** (A265, A266): more than 999 events, or a record
  past 24:00:00:00, is refused naming `.fcpxml`/`.otio`; a source timecode wraps at midnight
  (`23:59:59:00` plus 2 s is `00:00:01:00`, not `24:00:01:00`).
- **render.py and batch.py do what their flags say** (A82, A87, A90, A96, A102, A267).
  `--stop-after export` stops after the delivery (the chapters and check stages ran, and a non-object
  `"check"` was a traceback). An executed plan reports its output as an absolute path, not relative
  to the plan's own directory. `batch.py`'s glob matches names without regard to case on every
  platform (`*.mp4` found nothing of `GOPR0001.MP4` on Linux), letters inside a `[...]` class
  excepted, and a glob that matches nothing is a note. `--export-timeline` probes each file once.
  `--list-templates` and `--init` print a JSON document under `--json`. The audiogram template takes
  `--brand` and draws `--title` as a lower third. `references/scripts.md` now says that a pack is
  written into the directory of `-o`, lists the ten presets that turn `normalize` on, and no longer
  names a `--codec` render.py does not have; `examples/brand.json` lost a `loudness` block no tool
  reads. Measured on FFmpeg 6.1.1 only.
- fix: the remaining findings of the render.py, batch.py and sequence.py audit (#458, 25 items) (#508)

## 3.8.7

_Automated release: version and notes generated from pull requests merged since 3.8.6._

### Fixed

- **What the tools and the contract say, made to match what they do** (#466: A193, A194, A195,
  A198, A202; #467 A226; #464 A122; #463 A155). `graphics.py --dry-run` on an input an earlier
  step would write refused "--end must be after --start" (the probe stub's 0 s read as the
  clip's end); with no `--end` it now plans to a placeholder 10 s after `--start` and says so in
  `notes` (`silence`, `crop`, `freeze`, `loop`, `redact`, `speedramp` and `multicam` still refuse
  a dry run on such an input). `contract --json`: `probe` is `analysis_only` under `--dry-run`,
  since `--analyze` decodes with ffmpeg; `output_schema` gains the top-level keys these tools emit
  and it left out: cropdetect (`crop`, `confidence`, `file`, `source_width`, `source_height`,
  `motion_centre`), probe (`levels`, `audio_streams`, `stream_counts` and others), graphics, join,
  loudness, multicam, broll, grid, scenes, batch, render and report, and join's `mode` enum gains
  `copy` (a test runs those tools and fails on an emitted key the schema lacks); every tool `description` is the docstring's first sentence,
  where 16 ended mid-phrase on the first physical line; `error_kinds` names the encoders, the
  VP9 decoder and the speech engines under `missing_tool`, and loudness.py, join.py `--copy`
  and render.py's social pack under `verification`; color.py's `alpha_codec` description says a
  10- or 12-bit ProRes 4444 alpha keeps 8 bits of precision through `--correct`/`--lut`. An
  FFmpeg older than 6.1 is refused with a hint that names a newer build, not `sudo apt install
  ffmpeg`, which reinstalls the same version. `export.py --normalize`'s help lists the platform
  presets it takes from the table (10), not four.
- **Docs that disagreed with the code** (#466: A191, A192, A197, A199, A200, A201, A209, A210,
  and `references/flags.md`'s dry-run list; #467 A32; #463 A155). SKILL.md's slow-motion row
  (`fit.py --duration 2x`) and blank-clip row (`background.py` without `--width`/`--height`)
  failed on every input. `docs/contract.md`'s role and verification-policy tables cover all 42
  tools, and `requires_visual_verification` is stated as the tools whose row names `look`; a test
  compares both tables with the contract. `references/workflow.md` and `gotchas.md` no longer say
  `scenes` refuses audio, or prescribe `--lang` for `overlay.py`, which has none.
  `ci-platform-pitfalls.md`'s drawtext remedy names the flag each tool has. `flags.md` states
  `verify.py`'s 600 s per-step `--timeout`, the tools without `-o`, and the whole dry-run list.
  README: the fake-ffmpeg dry-run test now has a case for every tool whose dry run runs no ffmpeg
  (it had 19 cases over 18 tools), the Windows skips are described without a count, and a push
  with nothing to release still asks the MCP Registry (release.yml's comment says the same).
  `docs/design-decisions.md`: color.py's merged alpha is 8-bit, not "kept as decoded".
- fix: the contract, SKILL.md, references and README say what the code does (#466, 17 audit items) (#507)

## 3.8.6

_Automated release: version and notes generated from pull requests merged since 3.8.5._

### Fixed

- **A number outside a flag's range is refused before ffmpeg runs** (`kind: input`, naming the
  flag and the value; audit A21, A52, A72, A109, A124, A165, A176, A185, A190). Each of these
  completed with something other than what was asked, failed inside ffmpeg as `kind: ffmpeg`, or
  was a traceback: `caption.py --gap` below 0 (overlapping cues); `sequence.py` and `fit.py
  --width/--height` of 0 or less (0 was read as "not given"); `fit.py --aspect` with a negative
  side (`0:9` stays "no aspect", as decided; the same rule reaches a `render.py` project's
  `frame.aspect`); `color.py --peak` of 0 or less and `--desat` below 0; `graphics.py --from`
  below 0 (`--from -1` divided by zero) and `--scale` of 0 or less; `look.py --tiles` with a side
  below 1 (`0x2` divided by zero) and `--width` below 2; `loudness.py -I/--tp/--lra` outside
  loudnorm's -70..-5 / -9..0 / 1..50 (the ranges `--versions` already checked) and
  `--sample-rate` of 0 or less; `silence.py --min-silence` and `metadata.py --silence-min` below
  0; `overlay.py --font-size` below 1 (`-10` drew nothing and reported `verified: true`),
  `--scale` below 1, `--scale-percent` of 0 or less, `--fade` and `--border` below 0; `sync.py
  --max-offset` and `--analyze-seconds` of 0 or less (`--max-offset -1` reported an offset it
  never searched for); `verify.py --seconds` of 0 or less (every step failed and the tools were
  blamed); `audio.py --fade-in/--fade-out/--music-fade-out` below 0; `scenes.py --highlights`
  below 0 and, with `--highlights`, `--target`/`--max-scene` of 0 or less. `join.py --duration`
  below 0 (A52, A185) was already refused. Other numeric flags were not swept here and keep
  their behaviour (docs/design-decisions.md lists the ones looked at and left).
- **`--timeout` below 0 or above 500000 s is refused** (A188, A8). A negative value was read as 0
  without a word, which removed every limit; a value whose outer ceiling (4x plus 60 s) did not
  fit the millisecond wait of `poll()` (`1e8`, `1e300`) raised OverflowError after the child had
  started, so an MCP call reported a failure while the tool ran on and wrote its output.
  `FFMPEG_SKILL_TIMEOUT` above 500000 is read as 0 (no limit) with the `timeout_env_invalid`
  warning, as a negative one already was. Measured on Linux only.
- **`cropdetect.py --limit 1` is the top of its range** (A164). FFmpeg reads a limit of 1 or more
  as a pixel code, so the documented top of 0..1 was read as code 1, the opposite end from 0.999;
  it is now written as the top code of the source's bit depth (255 for 8-bit; the 10-bit value
  is computed the same way and was not run).
- **A flag the chosen mode does not read is refused instead of ignored** (A50, A74, A85, A141,
  A144, A145, A171): `caption.py --ass` with `--animate` or `--karaoke`; `audio.py`
  `--music-volume`, `--music-fade-out` or `--music-loop` without `--music`, `--effects-volume`
  without `--effects`, `--denoise-strength` without `--denoise` (a `render.py` project's
  `audio` block with these and no `music` is refused by its audio stage, not before the first
  stage); `waveform.py --style spectrum` with `--color` or `--waveform-mode`; `scenes.py --edl`,
  `--target` or `--max-scene` without `--highlights`; `cut.py --segments` with `--start`, `--end`
  or `--duration`; `overlay.py --video` with `--fade` (and a `render.py` video layer's `fade`, in a run that
  reaches the overlays: not a timeline export, not one stopped before them);
  a `render.py` template pack with `--stop-after`, `--cache`, `--from`, `--work`, `--keep` or
  `--export-timeline` (`--audit-log` is now handed to each destination). A flag recognised by
  comparing it with its default (`--music-volume`, `--music-fade-out`, `--effects-volume`,
  `--denoise-strength`, `--max-scene`, `--color`, `--waveform-mode`) is not refused when the
  default value itself is passed.
- **`audio.py --voice` with `--denoise` denoises at `--denoise-strength`** (A136). `--voice light
  --denoise` dropped the denoise, and the strength was not read under any `--voice`; `--voice
  medium --denoise` at the default strength writes the chain it wrote before.
- **`caption.py --mode mux --offset` shifts every `--srt` track, not only the first** (A61); an
  offset that would leave any track with no cue is refused before a file is written (the first
  track's empty copy used to fail inside ffmpeg and stay behind). `--max-lines` and
  `--min-duration` still lay out the first track only; a note now says so when they changed it.
  `--text` cues that `--offset` moves before 0, all of them, are refused the same way (an empty
  SRT, or an IndexError when the video's frame rate was known), and a dry run plans a track an
  earlier step has yet to write under its shifted copy's name.
- **A project or recipe value no stage reads as written is refused before the first stage** (A89,
  A92, A93, A94, A104): a clip's own `snap.to` other than `beats`/`none` on a clip the render
  cuts (it rendered unsnapped); `chapters` that is neither a file path nor a list (`false` and `0` stay "no chapters"); an `audiogram`
  with more than one clip in a render (not in `--export-timeline`; only the first clip was
  rendered); `render.py --template audiogram` without `--image`, unless `--write-project` (the
  dry run completed and the real run failed at the export); an unknown key in a `batch.py`
  recipe (a misspelled `output_dir`, `suffix` or `glob` ran with the default; the refusal names
  the nearest valid key when one is close, else lists them).
- fix: a flag value the tool cannot honour is refused before FFmpeg runs (26 audit items) (#504)

## 3.8.5

_Automated release: version and notes generated from pull requests merged since 3.8.4._

### Fixed

- `caption.py --karaoke` finds the caller's word-timing sidecar after layout rewrites
  the SRT, including minimum-duration extensions and offsets (#502). Both karaoke
  styles use the original absolute word timings when they cover the adjusted cue,
  and retain the existing fallback when coverage is incomplete. `--text` and
  `--transcribe` keep their own timing source when also passed `--srt`.
- fix: preserve karaoke timing through SRT layout (#503)

Closes: #502

## 3.8.4

_Automated release: version and notes generated from pull requests merged since 3.8.3._

### Fixed

- **`fit.py --method trim` ends its sound to the sample, and `broll.py` and
  `sync.py --replace-audio` start a delayed sound on the sample** (follow-ups of #470, the class
  of #493 and #499). `fit.py --method trim --duration 1.23425` ended its output with `-t 1.234`:
  59232 samples for 59244 at 48 kHz, 59280 for 59261 when the millisecond rounds up
  (`--duration 1.2346`), 54419 for 54433 at 44.1 kHz (`--duration 1.2343`). The `-t` is
  `length_output_t()` now, as in `overlay.py` and `loop.py`; `--method speed` takes it only when
  the change is too small to retime the sound (3 s to 2.9999 s wrote 144000 for 143995), because
  a track retimed by `atempo` ends before the target and its `-t` cuts nothing (13 to 62 ms
  before it in the cases measured, which this change does not address). With sound, the same
  `-t` no longer lets in the frame that starts on the target: 37 frames of a 30000/1001 source
  were written as 38 under `-t 1.235`; without sound the command is unchanged and still writes 38.
  `broll.py` delayed a cutaway's sound by `int(at * 1000)` ms: `--at 1.001` started it at sample
  48000 for 48048, `--at 1.2346` at 59232 for 59261; it is counted in samples of the 48 kHz mix
  (`silence_filter()`), and a whole millisecond is rounded, not cut. The cutaway's picture window
  keeps its millisecond text: a `--at`/`--from` on a 30000/1001 frame whose millisecond rounds up
  still starts the picture a frame late (measured, not fixed here). `sync.py --replace-audio`
  rounded the measured offset to the millisecond: with `--fine-ms 0.25` an offset of 0.2343 s
  became `adelay=234` (the sound started at sample 11232, now 11246); at the default
  `--fine-ms 1` and without `--fix-drift` offsets are whole milliseconds and the command is
  unchanged (`--fix-drift` moves the offset by the drift it measured, to a tenth of a millisecond,
  and such an offset is now a delay in samples too), and `--trim-second` still rounds. A length, a delay or an offset in whole milliseconds, an input without sound and
  a dry run's pending input write the command they always did, except `broll.py --at` values
  that were cut by one millisecond. Measured and left alone, because the millisecond cannot
  change what they write: `join.py`'s silence for a part without sound, `insert.py`,
  `background.py`, `grid.py`'s picture and `export.py`'s platform maximum
  (docs/design-decisions.md, "After 3.8.3"). Measured on FFmpeg 6.1.1 only.
- fix: fit --method trim, broll's cutaway sound and sync --replace-audio's delay are written to the sample (#500)

