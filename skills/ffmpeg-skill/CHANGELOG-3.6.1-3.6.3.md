# Changelog detail — 3.6.3 down to 3.6.1

Verbatim release notes, as originally published, for 3.6.3 down to 3.6.1: whole-frame joins and transitions, security hardening and MCP annotations, batch watch settling, emoji/wrap/caption-markup fixes, timecode movement, downmix, tone mapping, manifest and temp-file guards, six-hex colours. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.6.3

_Automated release: version and notes generated from pull requests merged since 3.6.2._

### Fixed

- **`join.py` cuts every clip to whole frames and its sound to whole samples** (#455). Each clip
  was trimmed to its length in milliseconds (`trim=duration=0.167` for 5 frames at 30 fps), and the
  next clip started after it: 60 five-frame clips had one-frame holes from about 8 s. The picture
  is now cut with `trim=end_frame`, the sound with `atrim=end_sample` at the samples those frames
  last (counted from the running total, so the sound stays within a sample of the picture), at the
  first clip's exact rate (30000/1001, where the fps filter used to run at 29.97). The result
  reports `frame_rate`, `clip_frames` and `transition_frames`.
- **A `join.py` transition starts on its frame** (#468). The xfade offset was written to the
  millisecond, and xfade starts on the first frame at or after it: 2.566667 s written 2.567
  started the fade a frame late (138 frames where 137 were due). Offsets are now frames of the
  output rate, written rounded down to the microsecond, the transition is a whole number of frames
  (at least one: `--duration 0` with a transition built `acrossfade=ns=0`, which FFmpeg refuses)
  and each acrossfade overlaps the samples of those frames, taken from the output's rounded frame
  positions so the sound never runs a sample longer per transition.
- **`join.py` reads a short clip without a last-frame duration at its own rate** (#475). FFmpeg 7.1
  read a 5-frame MOV that stores no duration for its last frame as 0.1333 s at 37.5 fps; join.py
  ran the whole join at that rate and held every clip to its 0.1667 s sound, 7 frames each (60
  clips: 418 frames for 300). The clip's declared `r_frame_rate` is used when the average is short
  by exactly the last frame, and its picture counts every frame it holds.
- **A slow `latest` on npm no longer stops the MCP Registry publish.** The release job waited five
  minutes for npm's `latest` to read the new version and then failed, which skipped every later
  step: 3.6.2 was on npm but not on the MCP Registry until the job was re-run. It now waits for
  npm to have the version (that is what the registry steps need), runs the registry steps, and
  only then fails the job if `latest` is still behind after ten minutes.
- fix(join): whole-frame clip lengths and frame-exact xfade offsets; release waits for the npm version, not for latest (#473)

## 3.6.2

_Automated release: version and notes generated from pull requests merged since 3.6.1._

### Security

- **Every GitHub Action is pinned to a commit.** A tag can be moved; the release job's
  third-party step ran on one after the release token was in the checkout. Each `uses:` now names
  the commit of the tag it replaced (Dependabot keeps them current), and a contract test refuses
  a tag reference.
- **Write scopes are granted per job.** No workflow grants a write scope at the top level any
  more; CodeQL, Pages, Dependabot auto-merge and the release each grant theirs to the one job
  that needs it, and checkouts that never push no longer keep the token.
- **The landing page loads its icon stylesheet with Subresource Integrity.** The unpkg script that
  added six stylesheets at run time is replaced by the one stylesheet the page uses, pinned by
  hash.
- **The input parsers are fuzzed.** `fuzz/` holds atheris targets for the time grammar, the SRT
  reader and the hardened timeline XML reader; ClusterFuzzLite fuzzes them on each pull request
  that changes `scripts/**.py`, `fuzz/` or the fuzzing setup, and for half an hour each week, and the contract suite runs every target on
  its seed inputs so a target that stops importing fails CI.
- `SECURITY.md` links the private advisory form by its full address, which also resolves outside
  GitHub's file view.
- **MCP annotations now match what a call can write.** `probe`, `check` and `cropdetect` were
  annotated `readOnlyHint: true`, yet `plan` + `overwrite` let them replace any existing file, and
  every tool said `destructiveHint: false`. Over MCP the server now runs the three read-only tools
  with `FFMPEG_SKILL_READ_ONLY=1`, which refuses `--plan` structured or in any raw `argv`
  spelling, and their schemas say so (`kind: input`, `error.reason: read_only_plan_refused`). Every tool
  that writes is now `destructiveHint: true`. The CLI is unchanged.
- **A structured value is never read as an option.** MCP arguments and render.py's stage commands
  pass a value that starts with `-` as one `--flag=value` token, so overlay text `-50%` or a title
  `--help` works instead of failing with "expected one argument". Positionals that start with `-`
  follow `--`, so an input named `--plan=x` can no longer set `--plan`.

### Fixed

- **`batch.py` project recipes read the project's side files beside the project.** Each item's
  copy of the project was written into its work directory with its relative paths unchanged, and
  `render.py` reads those against the project file's directory, so a project naming
  `"music": "bed.wav"`, a brand, captions or a chapters file failed every item after its earlier
  stages had encoded (the dry run said it would complete). The copy now carries them absolute.
  The same list of path keys is what `render.py` applies to its own project, so
  `audiogram.image` and `overlays[].font_file` are read against the project file too, not the
  working directory, and `multicam.py --write-project` writes its clip paths absolute, so the
  project renders from wherever it is written.
- **`batch.py --watch` no longer processes a source that is still being written.** A file copied
  into the watched folder was processed as the fraction already there and reported `ok` (and
  `verified` for MKV and TS); once the copy finished, every later pass refused that output with
  `output_exists`, so the truncated file stayed. A source is processed once its size and mtime
  are unchanged across one poll (first seen: last modified at least one interval ago); until then
  its row is `skipped: "settling"`. A file an earlier pass of the same watch delivered (the
  output and any side file a step wrote, such as an `.srt`), and nobody changed since, is
  replaced when its source changes. Each file is checked on its own, by the output check of the
  step that writes it (batch passes no `--overwrite`) or under the output lock when batch moves
  the output into place, so an edited sidecar (also one edited while the same item was still
  encoding: each file is recorded as it was when written), or an output another process put there
  meanwhile, is still refused without `--overwrite`.
- **Text symbols are no longer taken for emoji.** `♪ ✓ ★` (not emoji in Unicode's emoji-data)
  and `♥ ✔ ☺` (emoji only when VS16 follows) were counted as emoji because the whole Misc
  Symbols, Dingbats and Misc Symbols and Arrows blocks were. A `mode: none` run (auto on macOS, or
  on Linux with no colour emoji face) then cut SDH music notes and check marks out of the burned
  captions and said no face could draw them. In those blocks only Emoji_Presentation characters
  start an emoji on their own now, and a text-default one does with VS16 or a skin tone; the
  playing cards and mahjong tiles other than 🀄 🃏 are text too. The same rule reaches
  `graphics.py` and `overlay.py`, where such a title no longer switched to libass or reported
  `emoji: mono`.
- **A wrap pass that moves a break keeps the space that stood there.** The orphan, weak-line and
  rebalance passes guessed whether a space stood at a break from the script on each side, so a
  moved break in Korean, in Japanese or Chinese written with spaces, next to an emoji, or between
  Latin and CJK ran two words together (`늦지마세요`, `したよろしく`) while the result said
  `text_unchanged: true`. The greedy fill now records each break's space and every pass carries
  it. Korean is wrapped as the spaced script it is: at the spaces between words, never inside one
  unless the word alone is wider than the line (`broken_inside_word`). Shared by `caption.py`,
  `graphics.py` and `overlay.py --text`.
- **`caption.py` styles SRT markup on the routes where it writes its own ASS.** `--animate`,
  `--karaoke`, an emoji-forced ASS and the tiktok/reels/shorts templates drew `<i>`, `<b>`,
  `<font color>` and `{\an8}` as text, and counted them as width in the wrap and the size fit.
  They become the overrides ffmpeg's own SRT route gives them (`<u>` and `<s>` too); the wrap,
  the fit, the emoji placement and the blank-cue count measure the words only, and a cue split
  across `--max-lines` keeps its italics and position on every part. Any other tag or `{...}`
  block stays escaped text, as before; under `--karaoke` a `<font color>` is dropped for the
  highlight's colours, and `--karaoke-style word` no longer resets the cue's style (`{\r}`) after
  the active word. A tag pair around whitespace alone (`A<font color=red> </font>B`)
  stays around it through the wrap, rather than styling the next word, and a `{\an8}` that a
  `--max-lines` split puts in a later part places the earlier parts too.
- **`speedramp.py`: a sped-up segment no longer leaves the rest of the picture late.** `setpts`
  kept each sped-up frame's unscaled duration, and the concat started the next segment after it:
  a 2x segment followed by a 1x one showed every later frame two frames (67 ms) after its sound
  and wrote 92 frames for 90. Each segment's frames now get the source rate's durations back
  (`fps` after `setpts`, as `reverse` and `freeze` do); `0-4:2` writes 60 frames, `0-4:0.5` 240.
- **`sync.py --trim-second` no longer stream-copies a video source file.** The copy started at
  the keyframe before the trim point and showed the frames from it, so the "synced" file started
  early by up to a GOP (with a 5 s GOP nothing was trimmed at all) and still reported `verified:
  true`; even a keyframe on the trim point moved the picture by its B-frame delay. A video source
  is now re-encoded from the frame at the trim point and re-measures at 0; a sound-only source is
  still copied.
- **`cut.py`: an upper-case `.MOV`/`.MP4` output is an MPEG-4 output.** The join's container
  checks compared the suffix case-sensitively, so a `--segments` re-cut of more than 32 ranges
  (and every `silence.py` render keeping that many) into `IMG_0001_tight.MOV` wrote HEVC tagged
  `hev1`, which Apple players refuse, with the index at the end, and a copy join into `.MP4` lost
  `+faststart`. A `.TS` part list is also recognised as MPEG-TS for the copy join's check.
- **The start timecode moves with the start of the picture.** `cut.py` (copy and re-encode, one
  range), `fit.py --method trim` and `sync.py --trim-second` wrote the source's start timecode
  unchanged on a file that starts later (a cut from 1 s stamped 01:00:00:00 on frame 30), and so
  did a `render.py` clip with an `in`, disagreeing with the render's own `--export-timeline`. They
  now write the label of the frame the output starts on (drop-frame where the source is; a padded
  head counts back). A join of several ranges writes no start timecode, and a stream copy out of
  MXF writes none, both listed under `source_carry.dropped`. `source_carry` compares the
  timecode's value, not only its presence. The label is counted at the rate the output is
  delivered at (`fit.py --fps 50` on a 25 fps source starting 01:00:00:12 writes 01:00:00:24, and
  a `render.py` clip reaching `frame.fps` the same), a cut that starts before a picture which
  starts after the file's origin is stamped with that picture's first frame, and `sync.py
  --trim-second` and `fit.py --method trim` seek a second early and drop the margin on the output
  side, as `cut.py` does, so a B-frame HEVC camera does not lose the frames before a keyframe.
  The source label and the offset to the first frame are rounded once, at the delivered rate,
  and a delivered rate below 1 fps (where no frame count names a frame) writes no label instead
  of failing.
- **`audio.py --downmix` no longer clips, and uses the weights the docs name.** pan's `=` summed
  2.7× per side (3.2× on 7.1) and mixed the LFE in at 0.5, so a 5.1 with every channel at
  -6 dBFS came out hard-clipped (flat factor 20+) while the run said verified, and the weights
  were not the ITU ones `references/scripts.md` claimed. The fold-down is now ITU-R BS.775
  (centre and surrounds at -3 dB, LFE dropped), scaled with pan's `<` so each side's gains sum to
  1: in-phase channels cannot clip, and a front channel alone is 7.7 dB lower (9.9 dB on 7.1).
- **`color.py --to-sdr` takes the source peak to SDR white; `look.py`'s HDR frames match it.**
  The linearising zscale used `npl=--peak`, while `tonemap` reads linear 1.0 as 100 nits, so no
  HDR pixel reached white: PQ at 1000 nits and HLG at 100 % came out at Y 151 of 235, HLG reference
  white at 91, and raising `--peak` to a brighter master's darkened the picture further. It now
  linearises at `npl=100` and passes `peak=--peak/100` (HLG: always 1000 nits, the peak zimg
  decodes it to), so a PQ pixel at `--peak` nits and HLG at 100 % land on Y 235. `look.py` used
  the same `npl=1000` chain for HDR sheets and tone-mapped a BT.2020 SDR source too; it now uses
  `--to-sdr`'s chains at their defaults. `look.py --compare` converts each picture by its own
  tags: the first input's tone map ran on both, so an SDR clip beside a PQ one was read as PQ
  (and an HDR clip given second was shown untone-mapped).
- **`overlay.py --video --opacity` below 1 no longer shifts the colours of the whole frame.** The
  alpha was scaled with `colorchannelmixer`, which takes RGB only, so FFmpeg composited the main
  picture in RGB and it came back BT.601 under its BT.709 tag (the defect 2.10.2 removed from
  `--image`). The alpha is now scaled in YUV (`lut`). This covers `render.py` video layers with an
  `opacity` too. An untagged PiP over a BT.709-tagged main (or the other way round) is labelled BT.709 too:
  FFmpeg 8.0's overlay converted the tagged picture to the untagged one's "unknown" (BT.601)
  matrix, so the main picture shifted away from the PiP at any opacity.
- **Overlays onto a 10-bit HDR or ProRes source keep its 10 bits.** overlay's default format is
  8-bit, `format=auto` picks 8-bit beside an 8-bit layer and `drawbox` is 8-bit only on 6.1, so
  `broll.py`, `redact.py` (blur, pixelate), `graphics.py` (bars, boxes, emoji), `caption.py`'s
  emoji and `overlay.py --video` took the whole picture to 8 bits before the Main10 encoder, and
  `overlay.py --image` took it through 8-bit RGB, shifting its colours (Y/Cb/Cr 402/602/422 came
  out 399/608/418). These overlays now run at 10 bits in the source's chroma subsampling
  (`overlay_format()`), graphics.py draws its boxes as layers there, and a 10-bit PiP stays
  10-bit.
- **The sentence flags from 3.6.0 are named wherever transcription is.** `silence.py
  --transcribe` with `--sentence-min-silence` or `--sentence-margin-tail` runs the speech engine
  (under `--dry-run` too, and it may download a model on first use), but the contract's
  capabilities, refusal reasons and model-download statement, `PRIVACY.md`, the plugin README and
  `README.md` named only `--filler --transcribe`. README's `silence.py` row and SKILL.md's routing
  table now carry the 3.5.0 and 3.6.0 flags.
- **`silence.py`'s sentence lookup is a binary search.** Placing the word before each silence
  scanned the whole transcript once per silence: about 1.2 s for an hour of speech and 11 s for
  three hours. It is now proportional to the number of silences times the log of the words.
- fix: the audit's high findings (captions, timing, audio, colour, batch), MCP argument safety, and Scorecard hardening (#469)

## 3.6.1

_Automated release: version and notes generated from pull requests merged since 3.6.0._

### Security

- **A DASH manifest or an IMF composition playlist given as media is refused, whatever it is
  called.** The playlist guard knew HLS and ffconcat by name and first bytes only, so a DASH
  manifest saved as `clip.mp4` (with a `dash:profile` or the 3GPP `PSS:profile:DASH1`) made every
  tool follow its `BaseURL`: to another local file, which
  the output then contained (reported completed and verified), or over HTTP, which FFmpeg 6.1's
  `-protocol_whitelist file` did not stop. Both are now told the way ffmpeg's own probes tell
  them, by content, and refused as `media_path_is_playlist`.
- **`subfile,<options>:<url>` is refused as a URL.** ffmpeg opens it through the subfile protocol;
  the URL guard stopped reading the scheme at the comma and let it through, so the guards
  described the named file while ffmpeg read another.
- **A path with a line break is refused where it would go into a concat list** (`loop.py`,
  `join.py --copy`, `sequence.py`, multi-part cuts): `media_path_has_line_break`. Each line of a
  concat list is a directive, so such a name added entries and pulled a file named nowhere on the
  command line into the output.
- **The hidden temp files in the output directory are created exclusively.** The staging temp of
  an `--overwrite` run, `place_output()`'s temp, `export.py`'s key/fill temp and `batch.py`'s
  cross-filesystem delivery temp had fixed names and were opened through
  whatever was already there, a planted symlink included: the encode was written into the link's
  target and the output left as a symlink to it. A copy the tool makes itself is written
  through the descriptor that created the temp, never by reopening its name, and a directory that
  refuses the exclusive create fails the run (`output_dir_not_writable`) instead of handing ffmpeg
  a name nobody reserved. A lock's default audit log is opened without following a symlink.
- **`render.py` refuses an output that is any file the project names.** The guard compared the
  output with the clips and overlay videos only, so with `--overwrite` a project whose output was
  its own music bed, brand file (or the brand's logo or font), overlay image or font, caption
  file, beat source, or the project file itself replaced it. A `--stop-after` preview, which
  never writes the output, is not refused. `audiogram.image` and an overlay's `font_file` are now passed
  to their stages resolved against the project file, as every other project path is, instead of
  against the caller's working directory.

### Fixed

- **A colour given to `caption.py`, `graphics.py` or a brand must be six hex digits.** The check
  was on the length only: a six-letter name such as `yellow` or `orange` drew black text and was
  reported verified, and a quote or comma reached the filter graph and failed as `kind: ffmpeg`.
  It is now a `kind: input` refusal.
- fix(security): refuse DASH/IMF manifests and subfile URLs, refuse line breaks in concat paths, never write temps through a planted link (#456)

