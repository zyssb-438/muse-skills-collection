# Changelog detail — 4.5.3 to 4.1.3

Full release notes for 4.5.3 down to 4.1.3, as originally published. The index is `CHANGELOG-4.x.md` and the curated current state is `CHANGELOG.md`; open this file with `muse.read` when you need the exact wording, PR number, or rationale of a specific change in 4.5.3–4.1.3. Automated notes often restate a change twice (prose, then the PR-title line).

## 4.5.3

_Automated release: version and notes generated from pull requests merged since 4.5.2._

### Fixed

- **`cut.py --segments`, `cut.py --remove` and `silence.py` move the chapters with the ranges they
  keep (#696).** A join of several ranges kept the source's chapters at the source's times, past
  the output's end. Found by the new time guard, not by a report.
- **Any tool that changes the length and leaves chapters behind now says so (#696).** The common
  result writer warns `chapters_not_retimed` when an output of another length carries chapters and
  its tool declared no time map.

### Added

- **Every class of defect fixed three times has a guard that runs every tool (#698).**
  `tests/test_guards.py` runs all the tools (the multi-input ones included) on a 16:9, 5.1,
  chaptered, subtitled clip with stdin left open, and fails on: chapters left at the source's
  times (time), a lost channel or a picture mostly bars or cropped away with nothing said
  (claim), a dry run that reports a measurement, or a record that judges a file it does not name
  (not_measured), the sound before the picture or a result whose first line is not `wrote`
  (surface), a tool that waits on an open stdin (automation). Each was checked by putting the old
  defect back. `docs/defect-guards.json` lists them, and `revert_proof.py` refuses a fix of a
  class with three ledger entries and no guard, so the next class that keeps coming back gets
  one before its fourth fix.
- fix: every class of defect fixed three times has a guard that runs every tool (#700)

## 4.5.2

_Automated release: version and notes generated from pull requests merged since 4.5.1._

### Fixed

- **A crop that keeps less than half of the picture is said (#688).** `fit.py`, `export.py` and
  `join.py` with `--fit crop` into a frame of the other shape (a 16:9 clip into 9:16 keeps 32%)
  now warn `picture_mostly_cropped` with the fraction kept, as a pad that leaves the picture small
  has since 4.3.4. The file is unchanged.
- **Chapters follow a change of time (#696).** `pad.py --start`, `reverse.py`, `speedramp.py`,
  `freeze.py` and `fit.py --method speed|trim` left a source's chapters at the source's times;
  they are now moved, mirrored or scaled with the picture, clipped to the output, and a chapter
  left with no length is dropped. MP4 and MOV still start their first chapter at 0 (the
  container's chapter track has no gap); Matroska keeps the exact times.
- fix: a crop that keeps less than half of the picture is said, and chapters follow a change of time (#697)

## 4.5.1

_Automated release: version and notes generated from pull requests merged since 4.5.0._

### Fixed

- **A forced frame rate relabels the start timecode in every tool that takes `--fps` (#470).**
  `proxy.py`, `denoise.py`, `crop.py`, `redact.py`, `straighten.py` and `sphere.py --fps 50` on a
  25 fps source starting 01:00:00:12 kept 01:00:00:12; it is 01:00:00:24 at 50 now, as `fit.py`
  already wrote.
- **`audio.py` keeps the picture as the first stream (#470).** With the picture kept (`--voice`,
  `--music`, `--replace`, ...) the sound was stream 0.
- **`broll.py --audio b|mix` keeps a 5.1 A-roll in 5.1 (#470).** It was folded to stereo with
  `verified: true`. Mono and stereo A-rolls are mixed in stereo as before.
- fix: a forced frame rate relabels the timecode, audio.py keeps the picture first, broll keeps 5.1 (#695)

## 4.5.0

_Automated release: version and notes generated from pull requests merged since 4.4.2._

### Added

- **`wrote`: the first line of a result says what was written and where it misses.** Every tool
  that writes a media file now puts one line first in its `--json` document:
  `"wrote": "7.620 s (ASKED 7.500 s: 0.120 s longer), 1920x1080, 24.0 fps, picture and sound"`.
  A stream-copied cut that lands on a keyframe said `verified: true` with the miss in
  `duration_error_ms` further down, and a caller that read the top reported the cut as exact.
- feat: the first line of a result says what was written and where it misses (#693)

## 4.4.2

_Automated release: version and notes generated from pull requests merged since 4.4.1._

### Fixed

- **`font_used.substituted` is `null` where no face was established (#663).** `caption.py
  --fonts-dir` with no face of the asked name, `--ass`, and a family looked up by name reported
  `file: null` beside `substituted: false`, which reads as "not substituted". It is `null` there
  now: `false` means the file is the asked family, `true` that it is another.
- fix: font_used.substituted is null where no face was established (#674)

## 4.4.1

_Automated release: version and notes generated from pull requests merged since 4.4.0._

### Fixed

- **A position given in milliseconds is its frame in `freeze.py`, `broll.py` and `speedramp.py` too
  (#653).** At 30000/1001, `freeze.py --at 1.902` held the frame after the one at 1.9019 s,
  `broll.py --at 1.902` began the cutaway a frame late, and a `speedramp.py` segment ending at
  1.902 changed speed a frame late. The three now read the time as `cut.py` does since 4.3.6: the
  nearest frame when it is within half a millisecond.

### Changed

- **SKILL.md: one ordinary edit is one call.** The workflow's eight steps (probe, dry-run, run,
  check, verify, look) read as the path for every request, and a model took a plain cut or resize
  through all of them. A paragraph now says which requests need one call with `--json` and which
  need the steps (a delivery, a long or overwriting job, an edit that changes what the picture
  shows). Nine routing rows are merged into their neighbours to stay inside the 220-line budget;
  no request loses its row.
- fix: a position given in milliseconds is its frame in freeze, broll and speedramp too (#672)
- docs(skill): one ordinary edit is one call (#670)

## 4.4.0

_Automated release: version and notes generated from pull requests merged since 4.3.6._

### Added

- **`audio.py --mute`: the sound is removed in one call.** The picture and subtitles are copied;
  nothing is re-encoded.
- **`fit.py --fade-in S --fade-out S`: a fade from and to black, picture and sound together.** The
  fade-out ends at the output's length, with `--duration` too. `audio.py --fade-in/--fade-out`
  stays the sound-only fade.
- **`export.py --duration S`: a delivery of the first S seconds**, for "a Reel of the first 15
  seconds" (`--preset reels --fit crop --duration 15`). `--max-mb` sizes for the shorter length.

### Changed

- **A 9:16 frame smaller than a delivery frame is said.** `fit.py --aspect 9:16` on a 1280x720
  clip keeps the source's size and writes 406x720, as before; the result now says so and names
  `--width 1080` for the usual 1080x1920. SKILL.md's "make it vertical" row asks for it.
- **An enlargement is Lanczos.** When `fit.py` or an `export.py` preset writes a frame larger than
  the picture, the scale uses `-sws_flags lanczos`; a frame of the source's size or smaller is the
  command it was.
- feat: a small 9:16 frame is said, an enlargement is Lanczos, and mute, fade and a delivery length are one call (#669)

## 4.3.6

_Automated release: version and notes generated from pull requests merged since 4.3.5._

### Fixed

- **MCP on Windows: a `tools/call` is answered while the client keeps its pipe open (#664).** From
  3.10.0 the response was written only when the client closed stdin: the tool ran and wrote its
  file, but its process had inherited the server's stdin (the client's JSON-RPC pipe) and did not
  finish exiting while that stayed open. A client that waits for the answer waited for ever. Every
  child this skill starts now gets its own stdin. Reported, traced and fixed in one word by
  @haikal2715.
- **A time given in milliseconds is cut on its frame (#653).** At 30000/1001, `cut.py --start 1.902`
  kept one frame fewer than `--start 1.9019` and `--end 1.902` one more: a boundary rounded to the
  millisecond fell just after its frame. `cut.py` now cuts a start or end on the nearest frame when
  that frame is within half a millisecond; `requested_start` and `requested_end` stay what was
  asked. By @zfareed.
- **Twenty options have their help text (#558).** `--help` showed twenty options of `graphics.py`,
  `join.py`, `look.py`, `multicam.py`, `overlay.py`, `silence.py` and others with nothing after the
  name; each now says what it takes, and a test refuses an option without help. By @zfareed.
- fix: MCP on Windows answers a tool call, a millisecond time is cut on its frame, twenty options have help (#668)

## 4.3.5

_Automated release: version and notes generated from pull requests merged since 4.3.4._

### Fixed

- **`look.py --at` no longer enlarges the frame.** Every frame was written at `--width` (default
  1280): a 720x1280 clip's frame came out 1280x2276, interpolated and over 2 MB. A frame taken to
  inspect is now at most `--width` wide and never wider than the source; contact sheets and
  `--compare` images keep the width asked. Found by a reader's test of 4.2.2.
- fix: look.py --at no longer enlarges the frame (#667)

## 4.3.4

_Automated release: version and notes generated from pull requests merged since 4.3.3._

### Fixed

- **A picture that ends up mostly bars is said (#665).** A 720x1280 clip through
  `export.py --preset youtube` was written as 1920x1080 with the picture a third of the frame,
  `verified: true`, and no word about it; the same for a landscape clip into `reels` and for
  `fit.py --aspect 9:16` with its default `pad`. `diagnostics.warnings` now carries
  `picture_small_in_frame` (the fraction, the source size, the frame) when a solid-colour pad leaves
  the picture less than half of the frame, and the message names `--fit crop` and the presets of
  the other shape. The file written is unchanged. Found by a reader's test of 4.2.2.
- fix: a picture that ends up mostly bars is said (#666)

## 4.3.3

_Automated release: version and notes generated from pull requests merged since 4.3.2._

- fix: leave unestablished fonts-dir selections unresolved (#662)

## 4.3.2

_Automated release: version and notes generated from pull requests merged since 4.3.1._

- fix: an incomplete indexed input fails before its partial output is accepted (#661)

## 4.3.1

_Automated release: version and notes generated from pull requests merged since 4.3.0._

### Fixed

- **FFmpeg 9.1: a tool that writes AAC no longer runs until its time limit (#659).** 9.1 made a new
  coder the AAC encoder's default, and on some sound it never returns: `sync.py --replace-audio`
  with a second file starting 0.1 s or 2.5 s late (mono, 192k) left a 48-byte file on Windows with
  FFmpeg 9.1.0. From 9.1 on, every AAC track is written with the coder that was the default until
  then (`-aac_coder twoloop`, visible in the plan); on older builds the commands are unchanged. A
  command that names a coder keeps it.
- fix: from FFmpeg 9.1 on, AAC is written with the coder that was the default until then (#660)

## 4.3.0

_Automated release: version and notes generated from pull requests merged since 4.2.2._

- **A wrong call is answered with the corrected command.** Where every mistake on the line has one answer, the usage error ends with `try:` and the whole command, ready to copy: `denoise.py --strength strong` gets `--strength high`, `silence.py --threshold -30dB --min-silence 0.8s` gets `--threshold=-30 --min-silence 0.8`, `cut.py --strat 1` gets `--start 1`. Nothing is suggested when a mistake has no single answer.
- **Three things most models asked for.** `proxy.py --height 360` (the width follows), `redact.py --rect 100:40:180:60` (the rectangle in one value) and `metadata.py --chapter 0:00=Intro --chapter 1:30=Main` (chapters without a file). Each came from most of nine models given the same tasks blind.
- `tests/first_try.py` gives a blind call a two-minute clip and real files for the names it invents (`b.mp4`, `music.mp3`, `a.srt`, `logo.png`), so a refusal is about the call. The strongest model's calls that run on the first try read 48 of 126 with it (39 before).
- feat: the corrected command after a wrong call, and three options most models asked for (#656)

## 4.2.2

_Automated release: version and notes generated from pull requests merged since 4.2.1._

- **An output that ffmpeg would split into files of its own naming is refused.** `-o out.m3u8` wrote `out0.ts`, `-o out.mpd` wrote `init-stream0.m4s` and `-o frame%03d.png` wrote `frame001.png` onward; files of those names that already existed were replaced without `--overwrite`, and the tool failed only afterwards (#562). Every tool now refuses such a name before anything runs, dry runs included, as `output_extension_unsupported`. A literal percent in a name (`100%.mp4`) and `look.py`'s single image are written as before. Thanks to @zfareed, whose #568 worked out which names ffmpeg expands.
- Seven range checks that the shared step of 4.1.3 had made unreachable are removed (`straighten --degrees`, `cropdetect --limit`, `overlay --opacity` and `--chromakey-blend`, `stabilize --zoom`, `audio --stereo-widen` and `--denoise-strength`); the answer for a value outside the range is the shared one.
- fix: an output ffmpeg would split into files it names is refused, and seven unreachable range checks go (#655)
- Build(deps): Bump release-drafter/release-drafter/autolabeler (#649)
- Build(deps): Bump release-drafter/release-drafter from 7.10.0 to 7.11.0 (#650)

## 4.2.1

_Automated release: version and notes generated from pull requests merged since 4.2.0._

- **A half frame rounds up in the timeline.** 0.5 s at 25 fps is frame 13 in a timeline, in its EDL and in the output's start timecode, as `decision.py` and FFmpeg count it; Python's `round()` had made it 12 (#638, contributed by @dchaudhari7177 in #644).
- **`render.py --cache DIR --dry-run` leaves the disk alone.** It created the directory and wrote and removed a file named `.writable` there, which deleted a caller's file of that name (contributed by @xunguangzlj-cloud in #561).
- **`join.py --copy` reads the whole stream when the tail was not read.** Some ffprobe builds answer the head interval and stop; the measured span then ended early (#566, contributed by @Ethereal49 in #567).
- fix: three fixes from outside contributors (half-frame rounding, dry-run cache, join span), with their ledger lines (#654)

## 4.2.0

_Automated release: version and notes generated from pull requests merged since 4.1.3._

- **Ten options take the name people reach for.** An angle is `--angle`, a length of time `--duration`, a text size `--font-size`, a strength `--strength`, the fill of a frame `--pad-color`: decided in 4.1.1, and until now a tool that held an older name answered the decided one with a hint. Now it runs: `straighten.py --angle 2` (and `--pad-color`), `freeze.py --duration 2`, `cropdetect.py --duration 5`, `verify.py --duration 6`, `caption.py --font-size 40`, `metadata.py --min-silence 1`, `stabilize.py --strength 6`, `grid.py --audio 0` (and `--pad-color`). The older spellings (`--degrees`, `--hold`, `--seconds`, `--size`, `--silence-min`, `--shakiness`, `--fill-color`, `--audio-from`, `--background`) keep working, and MCP argument names are unchanged. Eight recorded first-try stumbles are now calls that run.
- **Eight more spellings, chosen by measuring.** The same 126 tasks were given blind to nine models, from an 8B open model up; where most of them used the same word for an option a tool already has, that word now runs: `silence.py --padding` and `--min-duration`, `loudness.py --target` and `--true-peak`, `loop.py --count`, `sphere.py --fov`, `broll.py --broll` and `--start`. Calls that ran on the first try went from 33 to 39 of 126 for the strongest model, 22 to 29 for a 26B model and 2 to 6 for an 8B one. A refused number is now named by the spelling that was typed.
- feat: options take the name people reach for, as a second spelling (#652)
- docs: a new basketball take in the showcase and the gallery, and README buttons and badges (#651)

## 4.1.3

_Automated release: version and notes generated from pull requests merged since 4.1.2._

- **Edge values are probed, and the probe is a skill.** `tests/edge_values.py` gives every numeric option of the single-input tools a zero, a negative and a huge value in a dry run and lists the calls that ran or hung; `.claude/skills/edge-probe/SKILL.md` has the loop, with the few properties a tool should keep. The first round is #645: 558 calls, 344 refused, two options that hang on a huge value. Nothing in the tools changes here.
- **A number outside what an option takes is refused, on every tool.** `cropdetect.py --samples 1000000000` and `graphics.py --template countdown --from 1000000000` gave no answer; `caption.py --size -1` and `overlay.py --font-size 1000000000` wrote a file; `fit.py --width 1000000000` failed inside ffmpeg with a message that named no option (#645). One shared step now reads every numeric option: a range the help states as `a..b` is the range taken, a negative is refused unless the help names one (a level in dB, an angle, `-1 = never`), and no value is past a million (a sample count aside). The answer names the option and prints its help. Ranges that were missing are in the help: `cropdetect --samples` 1..100, `graphics --from` 0..600, `overlay --font-size` 1..2000, `audio --gain` -96..96, the widths of `fit`, `look`, `proxy` and `waveform` up to 16384; `scenes --threshold` is 0..100 as its help said. The same probe that found 213 accepted edge values now finds 104, each one a value its help describes.
- fix: a number outside what its option takes is refused on every tool (#648)
- docs: edge values are probed by tests/edge_values.py, and the probe is a skill (#646)

