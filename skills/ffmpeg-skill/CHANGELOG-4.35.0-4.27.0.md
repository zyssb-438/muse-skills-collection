# Changelog detail — 4.35.0 to 4.27.0

Full release notes for 4.35.0 down to 4.27.0, as originally published. The index is `CHANGELOG-4.x.md` and the curated current state is `CHANGELOG.md`; open this file with `muse.read` when you need the exact wording, PR number, or rationale of a specific change in 4.35.0–4.27.0. Automated notes often restate a change twice (prose, then the PR-title line).

## 4.35.0

_Automated release: version and notes generated from pull requests merged since 4.34.0._

### Added

- `audio.py --pan P` places a mono track in the stereo field or balances a stereo one (-1 full left, 0 centre, +1 full right) under `--pan-law` (-3 constant power by default, -4.5, -6, 0), and `--music-pan` / `--effects-pan` do the same to a bed before it is mixed. A stereo source is balanced, not summed: no left-to-right bleed, and `--pan 0` is a null. The result gains `pan` (position, law, mode, gains_db per source); a position outside -1..1, a layout flag beside a pan, or more than two channels without `--downmix` is refused (`pan_range`, `pan_conflict`, `pan_channels`) (#809).
- feat(audio): --pan, --pan-law, --music-pan and --effects-pan place a mono source and balance a stereo one (#824)

Closes: #809

## 4.34.0

_Automated release: version and notes generated from pull requests merged since 4.33.0._

### Added

- `fit.py --crop-path FILE` moves the `--fit crop` window over time (#803): a `detection-skill/reframe@1` document or `{"width", "height", "points": [{"t", "x", "y"}]}`, with `--crop-path-interp step|linear` between points. Two points at one time, or a new shot, are a cut. The window is scaled to the output size; a path shorter than the clip holds its first and last points and says so. The result's `crop_path` reports it; a path that is not followed (odd or outside-the-frame window, a size that is not `--aspect`, times going back, an empty path) is refused before ffmpeg runs. `--crop-x/-y`, `--rect`, `--zoom`, `--duration`, `--rotate` and `--flip` are refused beside it.
- feat(fit): --crop-path moves the crop window over time (#821)

Closes: #803

## 4.33.0

_Automated release: version and notes generated from pull requests merged since 4.32.0._

### Added

- `loudness.py --measure-only --bands octave|third_octave [--per-channel] [--stereo-width] [--start T --end T]` measures the average level per fixed frequency band (unweighted dBFS, ISO 266 centres, the edges used are in the result) and the L/R correlation and side-to-mid ratio, as `bands` and `stereo_width` beside the unchanged `measured`. One decode, an 8th-order Butterworth band-pass per band, a gate (-70 dBFS, then 20 dB under the rest) so silence does not pull the average down; a level that could not be measured is `null` with a note (#805).
- feat(loudness): band levels, stereo width and per-channel levels in --measure-only (#822)

Closes: #805

## 4.32.0

_Automated release: version and notes generated from pull requests merged since 4.31.0._

### Added

- `audio.py --limit --limit-mode true-peak` holds `--limit-ceiling` as a true peak in dBTP: the limiter runs at 4x the sample rate and returns to the original rate, with no delay and the same length. The result gains `limiter` and a `true_peak` verification step that measures the written audio. `--limit-mode sample` (the default) is the limiter as it was, byte for byte (#806).

### Changed

- The defect ledger's `test` class no longer lists #786 as pending. #685's form and the evals matcher's form have their guards; #659's form (a test that asserts an outcome without the condition it rests on) is a judgement, so it is a sentence under question 12 of the code review's list instead.
- feat: audio.py --limit-mode true-peak holds the ceiling between the samples (#806) (#820)
- docs: the test class's last form is a review question, and #786 is closed (#819)

Closes: #786, #806

## 4.31.0

_Automated release: version and notes generated from pull requests merged since 4.30.0._

### Added

- `--hw` encodes SDR H.264/HEVC on NVIDIA NVENC off macOS when `ffmpeg -encoders` lists `h264_nvenc`/`hevc_nvenc`, as it uses VideoToolbox on Apple Silicon (#694, from Har150n's patch and measurement). No new flag: `--hw` means VideoToolbox on macOS and NVENC elsewhere. An encoder the build lacks, an HDR source, ProRes and AV1 stay on the CPU with a note in `hw.notes`; a job the driver or GPU refuses is re-encoded on the CPU and reported in `hw.fallback`; an NVENC encode adds a `notes` line that it is not the CRF encode. `doctor`'s `hw.platform_ok` is true off macOS when the build lists an NVENC encoder.
- feat: --hw uses NVIDIA NVENC off macOS (#694) (#810)

Closes: #694

## 4.30.0

_Automated release: version and notes generated from pull requests merged since 4.29.1._

### Fixed

- **`silence.py` suggests a `--threshold` that finds the pauses, not one that removes the speech
  (#684).** When nothing sat below the threshold, the hint named the track's mean level + 6 dB; on a
  talk whose room sits above -35 dBFS that is above the speech (`--threshold -9` removed 18.8 s of a
  20 s talk). It names the peak of the quietest `--min-silence` stretch and the threshold 3 dB above
  it now, which on the same talk removes the four pauses and keeps the talk, and the `hint` is the
  third key of the result, after `status` and `wrote`. SKILL.md's "cut out the pauses" row says to
  run again with that threshold.

### Added

- **A with/without-skill benchmark in the repository, and its page (#677).** `python3 benchmarks/run.py
  MODEL --arm skill|raw --runs 3` gives 24 ordinary requests to a model through any OpenAI-compatible
  endpoint named in `BENCH_API_URL` / `BENCH_API_KEY` (never committed), with one `bash` tool and a
  limit of 20 calls, grades every output by measuring the file, and writes one results file under
  `benchmarks/results/`. `--dry-run` lists the tasks and the requests with no endpoint. The page,
  [docs/benchmark.md](docs/benchmark.md) and the Pages site, is generated from those files and shows
  the latest result per model and arm with date, release, correct count, calls per request and cost.
  It carries the figures published on 2026-11-21 (#633, #670, #675, #677, #684), each with its
  source; a figure the source did not state reads "not measured". The `benchmark` workflow runs it
  by hand after a release and needs two secrets the maintainer adds; CI does not call a model.
  `benchmarks/calls.py` counts where each task's calls go from the transcripts (#684).
- feat: a with/without-skill benchmark with its page, and silence.py's hint names the threshold that finds the pauses (#677, #684) (#770)

## 4.29.1

_Automated release: version and notes generated from pull requests merged since 4.29.0._

### Fixed

- A SIGTERM or Ctrl-C that reached a tool while it was making or removing an output lock left the
  lock beside the output (`.NAME.ffskill-lock`): a `verify.py` step stopped by its `--timeout`
  could leave it in `--out`, which made a macOS CI run fail once. A signal that arrives then, or
  between a child's start and the moment the tool starts tracking it, is now handled once that
  step ends, so the lock is removed and the child (ffmpeg, a sibling script under `run_tool()`,
  a `verify.py` step, a `batch.py` step) is stopped with its partial output instead of running on
  (#465).

### Changed

- CI runs in two stages: the macOS and Windows test jobs start only after the Linux jobs pass on a pull request, so a change that breaks a test costs Linux minutes only; on `main` every job still runs (#680).
- `tests/run_parallel.py --first ITEM[,ITEM]` starts the test modules of the changed files first (a test module, a file, or `git:REV`); the map from each tool to its test modules is read from the tests. CI passes `git:HEAD^1` (#680).
- The "ffmpeg next" workflow runs the probe and the whole suite every week on the newest FFmpeg on the Windows feed, and opens or comments on one issue with the version and the failing tests' names when it fails (#680).
- A test command killed at the harness limit has its ffmpeg killed first, so the failure message carries the tool's own report with ffmpeg's stderr tail; on Windows the whole tree is ended before the pipes are read (#680).
- fix: a step stopped for its time limit removes its own output lock (#465) (#811)
- ci: macOS and Windows after a green Linux stage, the changed area first, a weekly run on the next FFmpeg (#680) (#772)

## 4.29.0

_Automated release: version and notes generated from pull requests merged since 4.28.1._

### Fixed

- A usage error's `try:` line is printed only when the tool's own parser takes the corrected command: 10 of the taught first-try mistakes were answered with a command that failed its own usage check (`caption.py --soft` given as `--mode`, `--size 1920x1080` as `--width`, `color.py --grade` as `--source-alpha-mode`), and `color.py --correct --brightness 0.1` with `--peak 0.1`, which ran (#676).

### Added

- `speedramp.py --speed FACTOR [--start TIME] [--end TIME]`: one span at that speed and the rest at 1x, the same command as the three `--segment` pieces it stands for (#676). A `--speed` that is not one factor is refused with the `--segment` form.
- `color.py` and `batch.py` answer more first-try names: `--grade` (`--correct`), `--brightness` (`--exposure`, `--gamma`), `batch.py --config` (`--recipe`), `--parallel`/`--workers` (`--jobs`), `--no-cache` (`--force`); recorded in `docs/stumbles.jsonl` (#676).
- `--platform reels`, `tiktok` and `shorts` keep text clear of the UI a phone draws today: Reels' safe zone is 13 % at the top, 22 % at the bottom and 17 % on the right (was 8/20/12 %), so a title or logo no longer sits under the status bar, the Reels header or the like/comment column. TikTok's top and right edges and Shorts' top, bottom and right edges were raised the same way.

### Added

- `tests/caption_delivery.py`: caption delivery checked on a phone capture you supply (an argument or `$FFMPEG_SKILL_PHONE_CAPTURE`, only read) and on a 30000/1001 CFR control it generates: accurate cut, caption mux and copy export, each cue's delivered start within one frame of the request, the sample rate at every step, the CFR grid and the delivery's lengths, as a JSON and a Markdown report. The control's report is in `docs/caption-delivery/`; no phone footage is committed or downloaded (#729).

### Changed

- The social card (`brand/og.png`, `site/brand/og.png`) is drawn by `brand/og.py` with the tool count read from the contract and records the line it shows; a test fails when that line, or README's alt text for the card, is not the contract's count, so a change of the count redraws the card.
- fix: the vertical apps' safe zones clear the status bar, header and icon column a phone draws (#802)
- feat: speedramp --speed/--start/--end, try: lines the tool's parser takes, a caption delivery harness (#676, #729) (#775)

## 4.28.1

_Automated release: version and notes generated from pull requests merged since 4.28.0._

### Fixed

- A frame grab or a seek into an MPEG-TS (`.ts`, `.m2ts`, `.mts`) or MPEG-PS (`.mpg`) file starts
  far enough before its time to decode from a keyframe: `look.py --at`, `--compare` and the contact
  sheet no longer fail with "not written" or show the next keyframe's picture, `cut.py --accurate`
  no longer loses the picture or starts on another frame, and the review page's stills and
  `cropdetect.py`'s readings are no longer missing (#696).
- `fit.py --duration --method trim --from-center` with `--fade-in` or `--fade-out` draws the fades
  on the frames it delivers: they ran inside the margin its seek drops, so the fade-in was lost and
  the fade-out darkened the middle and left the rest black (#696).
- `cropdetect.py` on an MPEG-TS file no longer reads the bars of the stretch before a window (#696).
- `overlay.py --image --codec prores` on an 8-bit source leaves the main picture as it was: the
  still is made YUV in the source's matrix instead of the whole picture going through RGB (#696).
- `look.py --at T` shows the frame `cut.py --start T` starts on, on an MPEG-TS or MPEG-PS file whose
  sound starts before its picture: a time read on the picture alone counted from the picture's
  first frame, not the file's start. The same held for `look.py --compare` and the contact sheet,
  the review page's stills, the times `scenes.py` gives its cuts (and `metadata.py --auto-chapters
  --from scenes`), and the windows of `cropdetect.py`, fit's crop check and `scenes.py --shots`.
  `check.py --levels` gives its worst frame's time from the file's start on every container; a
  picture that starts late was counted from its own first frame (#766).
- fix: a picture read alone counts its time from the file's start, so look --at and cut --start pick the same frame (#766) (#813)

Closes: #766

## 4.28.0

_Automated release: version and notes generated from pull requests merged since 4.27.0._

### Added

- A local, opt-in record of how the tools are used (#689). Off by default: `FFMPEG_SKILL_USAGE_LOG=1`
  (or an absolute file path) makes every tool run append one JSON line to
  `~/.local/state/ffmpeg-skill/usage.jsonl` (`$XDG_STATE_HOME`; `%LOCALAPPDATA%` on Windows) holding
  exactly the tool, the skill version, `completed` or `failed`, the failure's `error.kind` and
  `error.reason`, the names of the options given, the seconds the run took and the FFmpeg major
  version. Never an option's value, a path, a file name or text; nothing leaves the machine.
  `_contract.py doctor --usage` prints the counts as JSON. A log path that is not absolute, is outside
  `FFMPEG_SKILL_ROOTS`, is one of the run's files or cannot be written is a warning on stderr, never a
  failed run. PRIVACY.md says what is written, where, and how to delete it.

### Changed

- **A new design decision is a file in `docs/design-decisions.d/`**, one per decision, so two open
  PRs no longer conflict at the end of `docs/design-decisions.md` and in its contents list. The
  file keeps its sections and points to the directory; the site builds the directory's page from
  the files. `.github/scripts/move_decisions.py` converts a branch that appended a section.
- feat: a local, opt-in record of how the tools are used (#689) (#781)
- docs: one file per design decision in docs/design-decisions.d/ (#814)

Closes: #689

## 4.27.0

_Automated release: version and notes generated from pull requests merged since 4.26.5._

### Added

- `scenes.py --find "TEXT" --words words.json [--nth N]` says when a word or phrase is said, from the words file `cut.py --words` reads: `find.matches` holds each time's `text`, `start`, `end` (the words' own times), `confidence` and `words` (the indices `cut.py --word-segments` takes). Case, punctuation and full/half width are set aside; not said is `completed` with no match and a note; a word without timing refuses the file (#692).
- feat: scenes.py --find says when a word or phrase is said (#692) (#782)

Closes: #692

