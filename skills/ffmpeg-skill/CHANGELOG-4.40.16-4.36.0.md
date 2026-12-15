# Changelog detail — 4.40.16 to 4.36.0

Full release notes for 4.40.16 down to 4.36.0, as originally published. The index is `CHANGELOG-4.x.md` and the curated current state is `CHANGELOG.md`; open this file with `muse.read` when you need the exact wording, PR number, or rationale of a specific change in 4.40.16–4.36.0. Automated notes often restate a change twice (prose, then the PR-title line).

## 4.40.16

_Automated release: version and notes generated from pull requests merged since 4.40.15._

### Fixed

- `color.py --lut-strength` without `--lut` is refused instead of ignored. The check that finds an option one mode reads and another drops now tries a value inside each option's stated range, so it sees options like this one.
- Refuse color --lut-strength without --lut, and try ranged options inside their range (#886)

## 4.40.15

_Automated release: version and notes generated from pull requests merged since 4.40.14._

### Fixed

- A refusal names an option the way the caller typed it. `freeze.py --duration 0` used to say `--hold must be > 0`. `cropdetect.py`/`verify.py --duration` said `--seconds`, `straighten.py --angle` said `--degrees`, and `loop.py --count` said `--times`. The same holds for every option with two spellings, in every error message and hint.
- Name an option in a refusal the way the caller typed it (#884)

## 4.40.14

_Automated release: version and notes generated from pull requests merged since 4.40.13._

### Fixed

- A language code that is not one is refused wherever it is read. Before, it was checked only as a mux track's tag. `caption.py --language X` outside `--mode mux` and `graphics.py --lang 'XYZ!'` were taken, and silently meant "no hint" to the font pick and the line breaker. The locale form `ja_JP` stays accepted as a hint.
- Refuse a language code that is not one wherever it is read (#885)

## 4.40.13

_Automated release: version and notes generated from pull requests merged since 4.40.12._

### Fixed

- `--fps 0` (or below) is refused by every tool that takes it, through the one shared range step (`kind: input`). `caption.py` used to read 0 as "not given". `caption.py --auto-seconds 0` and `fit.py --max-speed 0` are refused up front instead of failing later at a cue or a speed factor.
- Refuse --fps 0 and a 0 that means nothing, in the shared range step (#883)

## 4.40.12

_Automated release: version and notes generated from pull requests merged since 4.40.11._

### Fixed

- `caption.py` draws Thai, Lao, Khmer, Myanmar and Indic cues through the generated ASS with
  `shaping=complex`: the `subtitles=` filter shapes simply and silently dropped Thai tone marks
  above upper vowels (`ที่` came out `ที`) (#877).
- fix(caption): burn Thai and other complex scripts with shaping=complex (#882)

## 4.40.11

_Automated release: version and notes generated from pull requests merged since 4.40.10._

### Fixed

- `_common/timeline.py` now refuses negative `transition.duration` values (which previously emitted inverted transition/source ranges across XMEML, FCPXML, EDL, and OTIO) and rejects non-positive `frame.fps`, `frame.width`, and `frame.height` (`0`, `0.5`, etc.) instead of falling back via truthiness checks.
- Both `_common/timeline.py` and `render.py` now validate `clips[i].speed` with `is not None` so empty-string `speed: ""` is refused while preserving `speed: 0` / `0.0` as "no speed change" per `docs/design-decisions.md`.
- ci: publish to npm with trusted publishing instead of NPM_TOKEN (#878)

## 4.40.10

_Automated release: version and notes generated from pull requests merged since 4.40.9._

### Fixed

- `sync.py` and `multicam.py` now compute the full overlap range in `refine()` when correlating unequal-length clips, instead of truncating both envelopes to `min(len(ref_e), len(oth_e))`.
- fix(sync): use full overlap range in refine() for unequal-length clips (#875)

## 4.40.9

_Automated release: version and notes generated from pull requests merged since 4.40.8._

### Added

- Pin the cached Android screen recording and check its decoded frame intervals in an optional offline release check. (#851)
- test: check a cached Android recording with variable frame intervals (#874)

## 4.40.8

_Automated release: version and notes generated from pull requests merged since 4.40.7._

### Fixed

- An option the call does not read is refused instead of dropped (#873): `fit.py --crop-x` without `--fit crop` or `--zoom`, `graphics.py --subtitle` on a template with no subtitle, `caption.py --karaoke-style` without `--karaoke`, `cut.py --snap-tolerance` without `--snap beats`, `metadata.py --scene-threshold` without `--auto-chapters`, and the other options of 16 tools that only one mode reads, each named with what makes a call read it. `silence.py --transcribe` beside `--words` and `redact.py --rect` beside `--x/--y/--width/--height` (or not four numbers) are refused for the same reason: one of the two was dropped.
- Refuse an option the call does not read, in one shared step (16 tools) (#873)

## 4.40.7

_Automated release: version and notes generated from pull requests merged since 4.40.6._

### Fixed

- A side file a tool writes itself (`scenes.py`/`multicam.py`/`silence.py --edl`, `multicam.py`/`render.py --write-project`, `metadata.py --chapters-out`/`--description-out`, `caption.py --write-srt`/`--write-ass` and its shifted ASS, `render.py --export-timeline`/`--pack`/`--init`, `verify.py --report`, `report.py`'s output) is checked again under its output lock before it is written, as an output is: a file another process created or edited at that path during the run is refused (`kind: input`, `reason: output_exists`) unless `--overwrite`, and left as it was. An existing side file is written in place, keeping its inode, permissions and links (a write that fails part way can leave it cut short); a new one is written beside it and put in place whole (#696; first done by pinewhite in #743).
- fix: a side file a tool writes itself is rechecked and written like an output (#872)
- chore(deps): bump sigstore/cosign-installer from 4.1.3 to 4.1.4 (#871)
- chore(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 (#870)

## 4.40.6

_Automated release: version and notes generated from pull requests merged since 4.40.5._

### Added

- `render.py project.json --export-timeline edit.xml` writes Final Cut Pro 7 XML (XMEML) for Premiere Pro and DaVinci Resolve (#849).
- feat(render): --export-timeline edit.xml writes Final Cut Pro 7 XML (XMEML) for Premiere Pro (#849) (#865)

## 4.40.5

_Automated release: version and notes generated from pull requests merged since 4.40.4._

### Fixed

- A time written as `mm:ss`, `hh:mm:ss` or `hh:mm:ss:ff` is refused, `kind: input`, when a field is not a plain number or its minutes or seconds are 60 or more. Before, `--start 1:-30` cut from 30 s, `1:90` was read as 150 s and `0:1e1` as 10 s. In a `caption.py --text` cue file such a time stops the run instead of the line being auto-timed. A time in seconds and the hours (or the minutes of `mm:ss`) are read as before, and an `.srt` file's own times are read as FFmpeg reads them (#846, by divya0795).
- fix: a composite time's fields are plain numbers, and minutes and seconds stay under 60 (#866)

## 4.40.4

_Automated release: version and notes generated from pull requests merged since 4.40.3._

- ci: run CodeQL on a PR only when shipped code changes (#869)

## 4.40.3

_Automated release: version and notes generated from pull requests merged since 4.40.2._

### Fixed

- `--fps` takes a rational such as `30000/1001` as well as a number, in every tool that has the option, and the rate is written exactly. Before, `--fps 29.97002997` was written as `29.97`, which reads back as `2997/100`: a `background.py` canvas, or a clip conformed by `fit`, `grid`, `insert` or any tool's constant-rate output, was off an NTSC programme's time grid (#840; first reported and fixed for `background.py` by dgtlchika in #843).
- fix: --fps takes a rational and every tool writes the rate exactly (#867)

## 4.40.2

_Automated release: version and notes generated from pull requests merged since 4.40.1._

### Fixed

- `audio.py`: `--track-name` / `--track-lang` without `--track` now label the input's own sound (track 0) through the track write path, instead of being refused as a switch that is off; a one-track delivery can carry its name and language without a dummy `--track`. Refusals that remain beside the labels alone (a flag that rebuilds the sound, a container that holds one stream) name the label flags rather than `--track` (#807).

### Changed

- Track provider upload-guidance sources and review dates per destination and field in repository metadata. The maintainer report flags stale or unknown evidence without changing media checks or delivery presets.
- Report documentation bytes separately for maintained guides, translations, generated copies, and history. The English and Japanese READMEs keep their quick starts and link to the full execution and MCP diagrams.
- audio.py: --track-name / --track-lang without --track label the input's own sound (#829)
- docs: pilot documentation size reporting (#859)
- docs: track source and review date for upload guidance (#864)

## 4.40.1

_Automated release: version and notes generated from pull requests merged since 4.40.0._

### Added

- `setup --preview` lists detected skill destinations and the FFmpeg install action without installing anything or running doctor (#854).
- feat(installer): preview setup without installing (#863)

## 4.40.0

_Automated release: version and notes generated from pull requests merged since 4.39.3._

### Added

- `audio.py --music-start` and `--effects-start` take 0..100000 seconds and place a bed on the output timeline; a non-zero start is sample-aligned when the mix rate is known (#816).
- feat: audio.py --music-start / --effects-start place a bed at a sample-accurate time (#816) (#823)

## 4.39.3

_Automated release: version and notes generated from pull requests merged since 4.39.2._

### Fixed

- Soft-subtitle muxing ignores the brand karaoke default, while explicit `--karaoke` still requires burn mode. (#848)
- fix(caption): ignore brand karaoke defaults when muxing (#858)

## 4.39.2

_Automated release: version and notes generated from pull requests merged since 4.39.1._

### Fixed

- `join.py` accepts `--duration` with `--transition none` again: `0` agrees with no transition, and a non-zero value is ignored with a note in the result naming it (negative and non-finite values are still refused), instead of the refusal 4.26.0 added. Callers that always pass both flags (an explicit "no transition" form) work again; a `--duration` with no `--transition` at all is still refused, as #681 decided (#812).
- fix: join.py accepts --duration with --transition none again, ignored with a note (#812) (#826)

## 4.39.1

_Automated release: version and notes generated from pull requests merged since 4.39.0._

### Fixed

- Correct stale tool counts in the Codex plugin description and current roadmap guidance (#850).
- The real-device corpus harness reports which selected samples are missing and fails when an expectation run measures no files or cannot probe a cached file (#851).
- The placement check that `caption.py`, `overlay.py` and `graphics.py` run after a burn read each sampled render 256 times instead of once; a 4-cue 1080x1920 caption burn took ~41 s, ~37 s of it here (#861, reported by tj537). The measured box is unchanged.
- fix(placement): read each render once for its background, not 256 times (#862)
- test: fail empty or unreadable real-device corpus expectation runs (#857)
- docs: keep host and roadmap tool counts aligned with the contract (#856)

## 4.39.0

_Automated release: version and notes generated from pull requests merged since 4.38.2._

### Added

- `export.py --preset png-sequence` (#841): every frame of an alpha source as numbered RGBA PNGs (16 bits a channel for a source deeper than 8) in a new folder, with `manifest.json` (frame count, rate, start timecode, sha256 per file). The frame count and each frame's alpha are checked against the source's; `--alpha-mode straight|premultiplied` as for the other alpha presets. A folder path with a `%` is refused (ffmpeg would read it as part of the frame-number pattern).
- feat(export): --preset png-sequence writes an alpha source as numbered RGBA PNGs and a manifest (#847)

## 4.38.2

_Automated release: version and notes generated from pull requests merged since 4.38.1._

### Fixed

- The true-peak limiter (`audio.py --limit-mode true-peak`) and `loudness.py` keep the 20 kHz third octave (#842): their 4x round trips, `audio.py --sample-rate` and the drift correction of `sync.py` and `multicam.py` resample with a longer filter (`filter_size=128:cutoff=0.995`) instead of swresample's default, which took 0.4 to 0.6 dB off it.
- A true-peak limiter driven hard holds its ceiling (#842): when the written true peak is over `--limit-ceiling`, the run is repeated with the 4x limit lowered by the excess (up to three runs), and a file still over then fails with `kind: verification` instead of reporting `completed`.
- fix(audio): rate changes keep the 20 kHz band, and a hard-driven true-peak limiter holds its ceiling (#844)

## 4.38.1

_Automated release: version and notes generated from pull requests merged since 4.38.0._

### Fixed

- `check.py --content`'s `black`, `frozen` and `silence` rows say where: up to five spans on the file's clock (`38% black: 0.00-1.50s, 3.00-3.80s`), as the `dropouts` and `flashes` rows already did, so the fix's `look.py --at` has a time to go to.
- fix(check): --content's black, frozen and silence rows say where (#845)

## 4.38.0

_Automated release: version and notes generated from pull requests merged since 4.37.3._

### Changed

- Python 3.10 is deprecated (#838): it keeps working through 4.x, `contract --json`'s `deprecated` lists it with `removed_in: 5.0.0`, and `doctor` and the `npx` installer print one warning line naming Python 3.11+.
- feat(doctor): Python 3.10 is deprecated for 5.0 (#839)

## 4.37.3

_Automated release: version and notes generated from pull requests merged since 4.37.2._

### Fixed

- Selecting channel 0 with a gain envelope no longer reports a false level mismatch against the full input mix.
- fix(audio): skip the whole-track gain check when channel zero is selected (#832)

## 4.37.2

_Automated release: version and notes generated from pull requests merged since 4.37.1._

### Fixed

- A first-try round on the options of 4.32.0 to 4.37.0 (12 requests an agent wrote blind from each tool's one line): `loudness.py`'s line now says it can only measure (loudness, the level per octave band, the stereo width) and `audio.py`'s says EQ, pan and level automation, so an agent asked for the level per band or the stereo width reaches for `loudness.py` and not `probe.py`. `loudness.py --duration 30` is answered with `--end` (a window end), `fit.py --track FILE` with `--crop-path` and `audio.py --level-automation` with `--gain-point`, where the answers named a tool that takes `--duration`, an audio track's `--audio-stream`, and nothing. Help strings only: no option was added, renamed or accepted under a new name.
- fix(help): the words a first-try round showed an agent reaches for (4.32.0 to 4.37.0 options) (#833)

## 4.37.1

_Automated release: version and notes generated from pull requests merged since 4.37.0._

### Fixed

- `loudness.py --measure-only --bands` with an `--end` past the end of the sound measured nothing (`--end 100000`: every band null) or failed in ffmpeg (`--end 1000000000`), because the measuring blocks were sized from the requested end. The window now ends with the sound, as `--end 1000` already did, and a `--start` at or after the end says so in `notes` instead of "the window is shorter than one block" (#805).
- fix(loudness): a --bands window that reaches past the sound ends with it (#831)

## 4.37.0

_Automated release: version and notes generated from pull requests merged since 4.36.0._

### Added

- `audio.py --gain-envelope FILE` / `--gain-point T=DB` ride the level over time, per sample: a list of (time, dB) points with `linear_db`, `linear_amplitude` or `step` between them (`--gain-interpolation`), applied to the main track or, with `--gain-envelope-target music|effects`, to a bed before it is mixed. Refusals before ffmpeg runs (`gain_envelope_invalid`, `_order`, `_range`, `_past_end`, `_conflict`); the result's `gain_envelope` and, where the envelope alone changes the level, a `gain_envelope` step measured in windows (#808).
- feat(audio): --gain-envelope and --gain-point apply a time-varying gain per sample (#825)

Closes: #808

## 4.36.0

_Automated release: version and notes generated from pull requests merged since 4.35.0._

### Added

- `audio.py --eq BAND`, `--eq-file FILE` and `--eq-max-gain DB`: a typed parametric EQ (peak, low and high shelf, high-pass and low-pass bands, each with a frequency, a gain of -24..+24 dB and a Q), or a curve on the octave or third-octave grid. Everything is range-checked before ffmpeg runs and a band over `--eq-max-gain` is refused, never clamped. The filters are IIR biquads, so the sound is not delayed and the length is kept. The result lists the bands applied (`eq`, `eq_curve`), and a boost that clips the written file fails the new `eq_peak` verification step (#804).
- feat(audio): --eq, --eq-file and --eq-max-gain apply a typed parametric EQ (#827)

Closes: #804

