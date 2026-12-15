# Changelog detail — 2.5.1 down to 2.2.3

Verbatim release notes, as originally published, for 2.5.1–2.2.3: loop --boomerang, plain-cut join holes, silent-input handling, check --content, caption sidecar guards, BT.2020 SDR gamut conversion. The curated index is `CHANGELOG-2.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 2.5.1

_Automated release: version and notes generated from pull requests merged since 2.5.0._

- fix(graphics): a wrapped title is drawn on its lines. `graphics.py` wrapped a title that did not fit and sized its card for two lines, but the drawtext text file had every control character stripped, newline included, so "WHO SHOWS UP?", wrapped as "WHO\nSHOWS UP?", lost its line break and rendered on one line as "WHOSHOWS UP?", off both edges of the frame. Newlines are kept (`\r\n` and `\r` become `\n`; a tab, vertical tab or form feed becomes a space; other control characters are still stripped), and the centred templates (`title`, `hook`, `meme`) centre each line with drawtext's `text_align` on FFmpeg ≥ 6.1; on 5.1 and 6.0 the block is centred with its lines left-aligned. `overlay.py --text` keeps a user's newline too.
- fix(graphics): a wrapped title is drawn on its lines (#309)

## 2.5.0

_Automated release: version and notes generated from pull requests merged since 2.4.2._

- feat(loop): `--boomerang` plays the clip forward then backward (frames 0..N-1, then N-2..1, repeated), so any clip loops without a jump. Each turnaround frame is shown once, unlike the common split/reverse/concat recipe, which shows the last frame twice and, on every repeat, the first frame twice. `--times` counts round trips (1 is allowed) and `--duration` still hits its target. The output is constant-rate at the source's nominal frame rate: a variable-frame-rate source (phone footage) is retimed by frame index, because a CFR conform after the reverse duplicated a turnaround frame. The audio is dropped, with a `notes` line (reversed sound plays backwards). The result gains `boomerang`. It warns when the decoded frames it holds would pass ~2 GiB and refuses clips under 3 frames or cycles over the `loop` filter's 32767 frames.
- feat(loop): --boomerang plays a clip forward then backward (#310)

## 2.4.2

_Automated release: version and notes generated from pull requests merged since 2.4.1._

- fix(join): a `--dry-run` plain cut (`--transition none`) with a pending input now notes that the planned `trim` lengths are the stub's 0 s placeholders, as the crossfade path already did for its offsets.
- note (2.4.1): a plain cut's `expected_duration` is now the sum of each clip's `clip_length` (the length both streams are trimmed or held to), not the container durations. A value that callers see changed; the old one could not be met, so `verified` was false.
- fix(join): plain-cut dry run names a pending clip's trim as a placeholder; #302 follow-ups (#308)

## 2.4.1

_Automated release: version and notes generated from pull requests merged since 2.4.0._

- fix(join): a plain cut (`--transition none`) no longer leaves a hole in the video where a clip's sound runs past its picture. The concat filter starts each clip after the *longer* stream of the one before, so a music bed padded to the container left 0.3 s of missing video (an odd average rate downstream), and even a 20 ms AAC tail left a one-frame gap; the run succeeded with `verified` false. Every clip now gets the crossfade path's one length for both streams: the last frame held when the sound runs more than a frame past the picture, the sound trimmed when it runs less. `expected_duration` counts those lengths, not container durations.
- fix(join): a plain cut leaves no hole where a clip's sound outruns its picture (#302)
- chore(deps): Bump github/codeql-action from 3 to 4 (#307)

## 2.4.0

_Automated release: version and notes generated from pull requests merged since 2.3.2._

- feat(join): each `silent` entry carries `at`/`end`, where that input sits in the output (seconds, transition overlap included), and `--allow-silent N[,N]` (1-based) marks a planned pause: always joined, listed with `intended: true`, no warning or note, whatever `--on-silent` says.
(nothing yet)
- feat(join): silent entries carry at/end; --allow-silent marks a planned pause (#300)

## 2.3.2

_Automated release: version and notes generated from pull requests merged since 2.3.1._

- fix(doctor): `filter:drawtext` is probed with the `fontfile=` the tools pass by default, so a build whose fontconfig lookup crashes (winget's gyan.dev 9.x) is no longer reported as missing a required capability while every drawtext tool renders; the fontconfig-only crash is a `notes` entry instead (#298).
- fix: docstrings in `_common/drawtext.py` and `_ass_overlay.py` are raw strings, so Python 3.12+ no longer prints `SyntaxWarning: invalid escape sequence` on import, and `-W error` no longer fails it (#297). A test compiles every tracked `.py` with warnings as errors.
- docs(SKILL.md): MCP line said "the other 42" stay callable (it is the other 30, as `mcp/server.py` and the tests say); `--fit-size off` described by what it does rather than "1.16 behaviour" (also in `caption.py --help`); workflow heading drops "always" (steps 0 and 8 are conditional). From a prompt audit.
- fix: doctor probes drawtext with the tools' fontfile=; raw docstrings for invalid escapes (#299)
- docs(SKILL.md): fix MCP tool count, describe --fit-size off, drop 'always' (#296)

## 2.3.1

_Automated release: version and notes generated from pull requests merged since 2.3.0._

- fix(render): a plan's `check` verify step honours `"content": true` (`check.py --content`), with or without a `platform`, the same key a project's `check` stage takes. Before, `render.py PLAN` ran a check step only when it named a platform and never passed `--content`.
- fix(render): plan check step honours "content": true (#295)

## 2.3.0

_Automated release: version and notes generated from pull requests merged since 2.2.5._

- feat(join): `--on-silent warn|fail|skip` (default `warn`) and `--silence-threshold DB` (default -50 dBFS). The preflight measures every input with audio (one volumedetect pass on a real run; `--dry-run` measures nothing and says so) and treats a peak at or below the threshold as silent -- the trace of a TTS step that wrote a valid but empty wav, which the 2.2.0 missing/empty/unreadable checks let through. `warn` joins it and names it under the new `silent: [{index, path, peak_db}]` key and in `notes`; `fail` refuses it in the same `kind: input` document as the other problems (`silent (peak -91.0 dBFS)`); `skip` drops it into `skipped`. Inputs without an audio stream are never silent. The join's own ffmpeg command is unchanged, and render.py forwards nothing new.
- fix: `audio.py` no longer passes a silent `--music` / `--replace` / `--effects` file, or a silent
  voice under `--duck`, as verified. Each is peak-measured in the 2.2.4 preflight (real runs; a dry run measures nothing);
  new `--on-silent warn|fail` (default warn: `silent: [{flag, path, peak_db}]` + note; fail:
  reason `silent (peak X dBFS)` in the one refusal) and `--silence-threshold` (default -50 dBFS).
- fix: no `--json` document contains `-Infinity` / `NaN` any more. `print_json` writes
  non-finite floats as `"-inf"` / `"inf"` / `null` (as `loudness.py` already did) with
  `allow_nan=False`; `export.py` on silent audio reports `loudness.lufs: "-inf"`,
  `silent: true`, and a note saying "output audio is silent" instead of recommending loudness.py.
- fix(caption): a burn whose cues are never visible is refused with `kind: input` instead of reporting `verified: true` -- every cue outside `[0, duration]`, every cue blank, or `--ass` with no `Dialogue` lines; applies to `waveform.py --srt` too. The `caption` block reports `cues_burned` and `cues_outside`, and cues partly outside get a warning note
- fix(graphics, overlay): whitespace-only `--title`, `--name`, `--text` (and the other text flags) count as missing and are refused instead of burning an empty graphic
- feat(check): `--content` (opt-in) adds `black` (blackdetect share: WARN > 10%, FAIL >= 95%), `frozen` (freezedetect longest span: WARN > max(3 s, 30%), FAIL when the whole video is frozen) and `silence` (silencedetect share at -50 dB: WARN > 50%, FAIL >= 95%) rows from one decode pass. Without it the row set is unchanged. render.py's `check` section takes `"content": true` to forward it.
- fix(check): the `audio` row no longer PASSes "present" for a silent track: FAIL under a platform/`--lufs` loudness target, WARN with none (a muted screen recording is legitimate), when the track is silent (peak <= -50 dBFS) -- read off the loudness pass, or from one volumedetect pass when `--no-loudness` or a spec without a loudness target skips it.
- fix(caption): the "re-run without --dry-run to produce X_adjusted.srt" note appears only on dry runs
- fix(join): a segment shorter than 2 frames (audio-only: 0.05 s) and a path listed twice no longer join unremarked: new `short_segments: [{index, path, duration}]` and `duplicates: [{path, indices}]` keys (always present, `[]` when none) plus notes. Warnings only; the join command is unchanged.
- fix(waveform): silent input audio no longer renders a flat-line audiogram without a word. A real run peak-measures the input; `--on-silent warn|fail` (default warn) and `--silence-threshold` (default -50 dBFS) as in `audio.py`; new `silent` key (`null` under `--dry-run`) and a note.
- fix(asr): a speech engine that ran and found no speech says `<engine> found no speech in <input>` (`kind: input`, `reason: "no_speech"`, `engine`) instead of faster-whisper's "no local speech-to-text engine found" or whisper.cpp / openai-whisper's "no cues found in /tmp/ffskill_asr_*/audio.srt".
- feat: catch valid-but-empty content (silent TTS, invisible captions, -Infinity JSON) (#294)

## 2.2.5

_Automated release: version and notes generated from pull requests merged since 2.2.4._

- SKILL.md and README: `multicam.py --edl` is a plain cut list, not an EDL an editor opens. The multicam
  row now routes "for Premiere/Resolve" through `--write-project p.json` then `render.py --export-timeline`, and
  the "open it in Premiere / Resolve / Final Cut" row says to write a project first when there is none (found
  reading the eval-25 tl2 prompt).
- fix: route "timeline for Premiere" from multicam through --write-project; add eval 25 kit (#293)

## 2.2.4

_Automated release: version and notes generated from pull requests merged since 2.2.3._

- **caption.py: an existing `.srt`/`.ass` side file is refused without `--overwrite`**, like the
  video. Through 2.2.3 only ffmpeg's output was checked: `--transcribe` warned and then replaced
  a hand-corrected transcript, and `--text`, `--write-srt` alone, the generated/`--write-ass`
  ASS, `_adjusted.srt` and `_offset.ass` were overwritten without a word -- even by a run that
  was then refused for the existing video. Every file the run will write is now checked up
  front (kind `input`, each existing one named), before speech recognition starts and before
  the first write; the dry run predicts the same refusal. New `_common.refuse_existing_outputs()`.
- **waveform.py: `--title` and `--srt`/`--text` stages get the shared flags.** graphics.py and
  caption.py are now launched with `--overwrite`, `--timeout`, `--fast` and `--dry-run`
  forwarded (as render.py's stages are), so a second run with `--overwrite` no longer fails in
  the caption or title stage. A failed stage keeps the child's own kind and hint instead of
  always `kind: ffmpeg`; the `_vis`/`_titled` intermediates are removed on failure too; a
  missing `--srt`/`--text` file is `kind: input` before anything is encoded; and
  `--title --dry-run` completes.
- **audio.py:** `--music`, `--effects` and `--replace` files that are missing, empty, unreadable
  or have no audio stream are refused together in one `kind: input` failure with
  `problems: [{flag, path, reason}]`, before ffmpeg runs (dry run included).
- **render.py:** a real run names every unreadable clip source in its preflight refusal, not
  only the first one.
- **sync.py / multicam.py:** "not enough audio to analyse" now names the file.
- fix: caption never overwrites sidecars silently; waveform, audio, sync and render name every bad input (#292)

## 2.2.3

_Automated release: version and notes generated from pull requests merged since 2.2.2._

- `color.py --to-sdr` no longer tone-maps BT.2020 SDR input. A file with BT.2020 primaries on
  an SDR transfer (bt709, bt2020-10) went through the PQ tone map, which took white from Y 235
  to 151 and mid-grey from 126 to 90 and still reported `verified: true` -- and export, check,
  verify and the gotchas all send wide-gamut SDR files there. It now gets a gamut conversion
  only (its own transfer to linear, BT.2020 to BT.709 primaries, back to the BT.709 transfer);
  PQ, HLG, Dolby Vision and `--force` on an untagged file are tone-mapped as before. The result
  says which path ran in the new `sdr_path` key (`tonemap` / `gamut`) and in `notes`.
- **join.py: a crossfaded join keeps each clip's sound with its picture.** Every clip now has one
  length for both streams -- its video stream's, or its audio's when the sound runs more than a
  frame past the picture -- and the shorter stream is padded to it (silence, or the last frame
  held) before `xfade`/`acrossfade`, whose offsets both come from it. Clips with 5 s of picture
  and 3 s of narration used to speak clip 2 at ~2.6 s instead of 4.5 s; audio longer than the
  picture could lose a clip's picture; parts gained a frame or two per join from the container's
  AAC tail. `verified` now includes a `duration` step comparing the output's video-stream length
  with `expected_duration`, and `probe` reports each stream's own `duration`. The audio-only
  join and `--transition none` build the same commands as before.
- fix: color --to-sdr keeps BT.2020 SDR bright; crossfaded joins keep sound with picture (#291)
