# Changelog detail — 1.26.0 down to 1.17.0

Verbatim release notes, as originally published, for late 1.x: caption fit-size and margins, beats and beat-snapped cuts, filler removal, batch jobs, render cache, MCP core-12 and prompts, faststart, per-word karaoke. The curated index is `CHANGELOG-1.x-and-earlier.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 1.26.0

_Automated release: version and notes generated from pull requests merged since 1.25.0._

- docs: eval 23b at 1.25.0 — real-execution coverage for `caption.py --karaoke-style word` (#276)
  and the `+faststart` fixes (#275, #277, #279), continuing eval 23's partial close at 1.19.3;
  Opus-grader and trigger-judge passes remain blocked on model access this sandbox lacks
- feat(skills): add repo-local code-review skill (#268)
- evals: cross-vendor regex-only eval runner, runnable from Cursor/Codex (#281)
- docs: eval 23b at 1.25.0 — karaoke-style word + faststart-fix coverage (#280)

## 1.25.0

_Automated release: version and notes generated from pull requests merged since 1.24.1._

- Add -movflags +faststart to remaining mp4 stream-copy paths (#279)

## 1.24.1

_Automated release: version and notes generated from pull requests merged since 1.24.0._

- feat(caption): `--karaoke-style word` -- one ASS Dialogue event per word, active word scaled/emboldened, past/upcoming colours (#276)
- fix(loudness): stream-copy branch was dropping -movflags +faststart (#277)
- caption.py: --karaoke-style word for per-word Dialogue events (scale + 3-colour highlight) (#278)
- docs(skill): regroup the request table by intent, not script name (#274)
- docs: README documents the MCP prompts capability; roadmap truth-up to 1.24.0 (#273)

Closes: #276

## 1.24.0

_Automated release: version and notes generated from pull requests merged since 1.23.0._

- feat(mcp): add a prompts capability with five workflow recipes (#272)

## 1.23.0

_Automated release: version and notes generated from pull requests merged since 1.22.0._

- feat(mcp): shorten tools/list descriptions to one line, move structured-arguments note to initialize (#271)

## 1.22.0

_Automated release: version and notes generated from pull requests merged since 1.21.0._

- feat(batch): report cut.py's stream-copy vs hybrid re-encode rate across a folder (#269)
- docs(roadmap): truth up the released-version sentence and table to 1.21.0 (#270)

## 1.21.0

_Automated release: version and notes generated from pull requests merged since 1.20.0._

- feat: contract --json gains per-tool examples, parsed from SKILL.md's own table (#267)
- docs: demo gallery entries for --shots, --speech-aware, --motion-centre, --switch energy (#263)
- docs: eval iteration-23 partial results (Phase 3, Set A + Set C) (#265)
- test: promote eval 22 Set B (b1-b8) into evals/agent_prompts_24.json (#264)
- test: expand trigger set with 5 symptom-only 1.18 prompts (#262)

## 1.20.0

_Automated release: version and notes generated from pull requests merged since 1.19.3._

- feat: look.py --ink measures non-background pixels per PNG (#261)

## 1.19.3

_Automated release: version and notes generated from pull requests merged since 1.19.2._

- fix: graphics.py slices an unbreakable overlong word at the column edge, matching caption.py (#259)

## 1.19.2

_Automated release: version and notes generated from pull requests merged since 1.19.1._

- fix: SKILL.md rows for the overlong-word break and MCP core-12 rule; roadmap truth-up at 1.19.1 (#260)

## 1.19.1

_Automated release: version and notes generated from pull requests merged since 1.19.0._

- fix: --filler no longer jump-cuts unrelated silence gaps (#257)

## 1.19.0

_Automated release: version and notes generated from pull requests merged since 1.18.4._

- feat: multicam.py --write-project reproduces its cut decision as a render.py project (#258)
- docs: roadmap truth-up at 1.18.4, broken_inside_word in the contract, version-drift test (#256)

## 1.18.4

_Automated release: version and notes generated from pull requests merged since 1.18.3._

- fix: caption word wider than the column breaks at the edge instead of clipping (#255)
- docs: eval 22 at 1.18.3 — routing-fix re-check and cs1/cs3 recheck (#254)
- chore: gitignore scratchpad/ (eval staging, not repo content) (#253)

## 1.18.3

_Automated release: version and notes generated from pull requests merged since 1.18.2._

- fix: MCP default tools/list is the core 12, opt-in for the full 42 (#252)

## 1.18.2

_Automated release: version and notes generated from pull requests merged since 1.18.1._

- fix: README routing for scenes/cropdetect/silence/sync/multicam 1.18.0 flags (#251)
- docs: move 1.17.2 caption-margin write-up out of 1.17.1 (#250)
- docs: eval 21 at 1.18.0 (12 prompts, discoverability gap found) and 1.18.1 shipped (#249)

## 1.18.1

_Automated release: version and notes generated from pull requests merged since 1.18.0._

- fix: 1.18.1 — SKILL.md routing rows for the five 1.18.0 flags (#248)
- docs: roadmap — 1.18.0 shipped (eval pending) (#247)

## 1.18.0

_Automated release: version and notes generated from pull requests merged since 1.17.3._

- feat: 1.18.0 — measured analysis and multicam at scale (#246)
- docs: roadmap — text.py split refactor shipped (#245)
- refactor: split _common/text.py into fonts, emoji, drawtext and wrap (no behaviour change) (#244)
- docs: roadmap — 1.17.3 shipped (eval pending), released-version paragraph (#243)

## 1.17.3

_Automated release: version and notes generated from pull requests merged since 1.17.2._

- fix: 1.17.3 — SKILL.md: the cue text is burned as written; keep the template's max-lines and let the size drop (#242)
- docs: eval 20 at 1.17.2 (20 caption runs, the picture fixed) (#241)

## 1.17.2

_Automated release: version and notes generated from pull requests merged since 1.17.1._

- fix: 1.17.2 — caption ASS side margins from the horizontal safe zone (#239)
- docs: eval 19 at 1.17.1 (26 runs, the margin root cause, 1.17.2 queued) (#238)

### Fixed

- **Caption side margins are the horizontal safe zone, not the vertical one** (eval 19 headline,
  present since 1.14). `caption.py`'s generated ASS (`--animate`, `--karaoke`, the emoji overlay
  route) wrote `--margin` into the Style's `MarginL` and `MarginR` as well as `MarginV`. But
  `--margin` is the *vertical* safe margin: `--platform tiktok` makes it 22 % of the frame height
  = 63 ASS units = **420 px** on a 1080x1920 frame, so libass was given a 1080 - 840 = **240 px**
  text column and broke "Hello world" into "Hello" over "world", one word per line — while the
  fitter and the wrapper measured against the horizontal safe width, reported `split: 0` and put
  no `\N` in the file. `MarginL`/`MarginR` now come from the destination's own `safe.left` /
  `safe.right` (TikTok: 54 px and 151 px on a 1080-wide frame, the like/share rail included), or
  from the conventional `(1 - SAFE_WIDTH_FRACTION)/2` border with no `--platform`, and the
  fitter's budget is exactly `play_w - MarginL - MarginR`, so the wrap the ASS states is the wrap
  libass draws. The SRT `force_style` burn path never set side margins and is unchanged.
  **Behaviour change, allowed by the stability paragraph of `docs/contract.md` because it fixes a
  defect**: the pinned `--fit-size off` fixture (`tests/fixtures/caption_1_16_1_fitsize_off.ass`)
  carried the wrong margins and has been re-pinned; `--fit-size off` still means "the size is
  never shrunk".

## 1.17.1

_Automated release: version and notes generated from pull requests merged since 1.17.0._

### Fixed

- **The caption size is fitted on the template path too.** `render.py --template NAME` fills the
  caption `size` from the delivery table and forwarded it as an explicit `--size`, which is how
  `caption.py` is told "a human chose this size" — so `--fit-size auto` never ran and a long cue
  was split across two consecutive cues on every template run (eval 18 cw1/dl1/dl3/dl4), the one
  path a "make this a TikTok" request takes. A template's filled project now states
  `"fit_size": "on"`; a template file that states its own `fit_size`, and a brand file that
  actually states `caption.size`, still win — `--brand` on its own is not a stated size, so a
  brand of colours or a font keeps the fit — and `"fit_size": "off"` reproduces 1.17.0's captions
  byte for byte.
- **`render.py` project captions accept `fit_size`, `min_size` and `fit_size_scope`** (eval 18
  cs1: the keys were refused as unknown, so the fit policy could not be stated in a project at
  all and the four stages had to be run by hand). `render.py`'s result also carries the caption
  stage's own block as `caption`.
- **SKILL.md routes the 1.17 features.** Filler words → `silence.py --filler --words`, cutting to
  the music → `scenes.py --beats` then `cut.py --snap beats`, a folder and the cores →
  `batch.py --jobs auto`, one stage changed → `render.py --cache DIR`. None of them appeared in
  the routing table, so runs rebuilt them by hand or reported the feature does not exist (eval 18
  bt2/fw1/fw3/rc1). Paid for with duplicated wording elsewhere: the file is still under the
  30,000-byte budget.
- **One label for a partial result.** SKILL.md now states it: a partial result is `Done:` with the
  shortfall in `Notes:`, never a third label like `Done (partially):`.
- **`caption.py` says when the text is unchanged**: `caption text unchanged` in the summary and
  `text_unchanged: true` in the result when the drawn text equals the cues that were handed in —
  nothing transcribed, no cue dropped, no cue split across two cues and no glyph stripped by
  `--emoji none`. Wrapping, line breaks and timing do not count as a change; the key is burn mode
  only (`--mode mux` never touches the text and omits it).
- **#234: child-process output is decoded as UTF-8, never as the machine's code page.** On a
  Windows cp932 locale `text=True` decoded ffprobe's UTF-8 JSON with the console code page, the
  reader thread raised `UnicodeDecodeError`, `communicate()` returned an empty stdout and
  `probe.py` printed `?s | no video | no audio` and exited 0 — an unmeasured file reported as
  measured. Every child capture in `scripts/` (ffmpeg, ffprobe, fc-list/fc-match, whisper, the
  sibling tools render.py and batch.py run) now passes `encoding="utf-8", errors="replace"` --
  including `run_analysis()`, the capture every ffmpeg *measurement* goes through, and the two
  captures in `evals/` -- and
  a probe whose ffprobe printed nothing refuses with `kind: input` naming the unreadable output
  instead of returning a document of nulls.
- **evals**: `write_fixtures.py` stages a batch recipe's `output_dir` absolute under the prompt's
  own directory — a relative `"out"` resolved against the caller's cwd, so the staged recipe wrote
  outside the prompt folder and had to be rewritten before the prompt could be answered.
- fix: 1.17.1 — fit-size reachable from templates, SKILL.md routes the 1.17 features, UTF-8 child output (#234) (#237)
- docs: eval 18 at 1.17.0 (100 prompts, focused Opus grader, trigger 50/50) (#236)

## 1.17.0

_Automated release: version and notes generated from pull requests merged since 1.16.1._

_1.17.0 — throughput, plus the caption-size half of the eval-17 finding. The release
workflow turns this heading into the version number._

### Added

- **`caption.py --fit-size auto|on|off`, `--min-size N`, `--fit-size-scope file|cue`.** The caption
  size is fitted to the cue *before* the cue is split. At a platform caption size (24 ASS units,
  about six em per line at 1080x1920) an ordinary sentence needs four lines, so `--max-lines 2`
  cut it into consecutive cues and half of it arrived late — the size, not the breaker, was what
  did not fit. `--min-size` defaults to `ass_units(0.045) = 13`, the 4.5 %-of-frame-height
  legibility floor, one floor for every destination. New keys inside the existing `caption` block:
  `fit_size`, `size_requested`, `size_used`, `size_floor`, `size_pct_height`, `shrunk`,
  `fit_scope`, `fit_exhausted`. The caption text is never rewritten, shortened or paraphrased to
  make it fit; below the floor the cue is split exactly as before and `fit_exhausted` says so.
- **`scenes.py --beats`, `--beat-step`, `--beat-range`, `--min-confidence`.** The measured beat
  grid — onset flux, median+MAD peak picking, an autocorrelation tempo with octave
  disambiguation, and a confidence that is half how far the winning lag stands above the others
  and half the fraction of onsets that land on the grid. New keys `beats` and `beat_grid`. With
  `--beats` the file is decoded once and both envelopes come from that pass.
- **`cut.py --snap beats`, `--snap-tolerance`, `--snap-source`, `--min-confidence`.** In/out points
  move to the nearest measured beat before the keyframe decision. Below the confidence threshold
  the run refuses and names the measured number and `--snap none`: a cut point may move to a
  measured grid point and may not appear from one. New key `snap`. `render.py` forwards a
  project's `"snap": {"to": "beats", ...}` and reports what came back.
- **`silence.py --filler`** and its family (`--filler-lang`, `--filler-words`, `--filler-extra`,
  `--filler-keep`, `--filler-pad`, `--words`, `--transcribe`, `--filler-list`, `--max-cuts`).
  Filler words are removed through the existing `keep_ranges()`/`aselect` graph — and only where a
  speech engine measured a start/end pair for the word. Built-in lists for en, ja, es, de, fr, pt
  and it; `like`, `tipo` and `cioè` are deliberately not in them (discourse markers are not
  disfluencies) and are reachable with `--filler-extra`. New keys `filler` and
  `removed_seconds_total` (silence plus filler); `removed_seconds` is unchanged and still holds
  the silence-only figure. Whisper stays optional for this tool
  exactly as it is for `caption.py`. `--transcribe` drives whichever engine is installed with
  its own word-timestamp option (whisper.cpp `--output-json-full`, faster-whisper
  `word_timestamps=True`, openai-whisper `--word_timestamps True`); an engine whose build
  produces none refuses by name rather than reporting an empty removal as a success.
- **`batch.py --jobs N|auto`.** Parallel items under one shared `--timeout` budget, capped at
  `min(N, cpu_count, 8)` with the applied value reported. The per-item table keeps its shape and
  its order, and each item's log is flushed in file order. New keys `jobs`, `jobs_requested`,
  `wall_seconds`, `item_seconds_total`, `timed_out`.
- **`render.py --cache DIR` and `--from STAGE`.** An opt-in stage cache keyed on the stage, its
  arguments, its inputs' content hashes, the flags render forwards to its children (`--fast`,
  `--codec`, …), the output's extension and the ffmpeg build banner plus the skill and contract
  versions, so a cache is never reused across any of them. New key `cache`. There is no default cache directory.

### Changed

- `caption.py` now fits the caption size to the cue before splitting it when the size was not
  stated (`--fit-size auto`, the default). A run that passed `--size` explicitly, or that took a
  size from a `brand.json`, is unchanged; `--fit-size off` restores 1.16.1 byte-for-byte (a pinned
  ASS fixture asserts it). This changes the rendered ASS for platform caption runs that took the
  default size — the defect eval 17 measured.
- The optional local speech-to-text bridge and the SRT reader/writer moved from `caption.py` into
  `scripts/_common/asr.py` and are re-exported through the `_common` facade, so `silence.py
  --filler --transcribe` shares one engine probe and one "no engine found" message.
  `caption.parse_srt`, `caption.transcribe` and `caption.whisper_word_timings` are unchanged as
  names; `caption.py --help` is byte-identical.

### Fixed

- `render.py` left its auto-named work directory behind after a failed render: a function-local
  `import shutil` shadowed the module-level one and the `atexit` cleanup raised `NameError`.
  (Introduced by this release's own `--cache` work; 1.16.1 never had it.)
- feat: 1.17.0 — throughput (caption size that fits the cue, beat-synced cuts, filler-word removal, batch --jobs, render --cache) (#235)

