# Changelog detail — 3.x releases

Index to the 3.x release notes, 3.15.1 down to 3.0.0 (74 releases). The exact
notes as originally published — wording, PR numbers, measurements, rationale —
are verbatim in the range files under `## Detail Files`; open one when you need
a specific 3.x change. The curated current state is `CHANGELOG.md`; nothing
here overrides it, and several 3.x defaults below were superseded in 4.x.
Automated release notes often restate a change twice (prose, then the PR-title
line); this index states each once.

## What 3.x was

3.0.0 was the announced break, not a feature release: FFmpeg 5.x and Python 3.9
support were removed (floors FFmpeg/ffprobe >= 6.1, Python >= 3.10, refused up
front as `missing_tool`/`ffmpeg_unsupported` rather than failing later),
`contract_version` became 2.0, and `cut.py` took its new defaults — MP4 edit
list kept on a single `.mp4`/`.mov` stream copy (`--no-edit-list` restores
2.x), SDR HEVC re-encoded as HEVC (`--no-keep-hevc` restores x264),
`--vfr-guard sampled` instead of the whole-file average, `precision` the least
exact segment's, `keyframe_snapped` true only when a copied start really moved
(`null` under `--dry-run`). `probe` gained the source start timecode
(`timecode: {value, drop_frame, source}`). The 90-day deprecation waiver is
recorded in `docs/contract.md`, whose "What 3.0 changed" is the migration table.

The rest of 3.x is mostly audit-driven hardening. Repeated sweeps (#401–#632)
found one defect class in one tool and fixed it across every sibling: results
that claimed what was not measured, picture and sound drifting apart by frames
or samples, colour relabelled instead of converted, streams dropped silently,
outputs and side files overwriting inputs, caller text and manifests read as
instructions, caches serving stale outputs, and dry runs promising what the
real run refused. Feature steps sit inside that: alpha masters and a smart
cut (3.2.x), `source_carry` (3.3.0), `check.py --expect-changed` (3.4.0),
silence margins by side and by sentence (3.5.0–3.6.0), `audio.py --tempo` and
sample-exact length (3.7.0), platform limits as guidance (3.8.0), measured
picture placement (3.9.0), and caption, VFR, container and MCP refinements
through 3.15.1. Many fixes were measured on FFmpeg 6.1.1 only; the range files
say which, and that caveat is part of the record.

## Superseded since — do not read these as current

- **Tool count:** 42 throughout 3.x. Since 4.21.0 it is 41 plus the `crop`
  alias (`crop.py` folded into `fit.py --rect`).
- **Join transition:** 3.x joins crossfaded 0.5 s by default; since 4.26.0
  `join.py` joins end to end (`--transition none`) unless `--transition fade`
  is passed. `render.py` projects still default to a 0.5 s fade.
- **Export loudness:** 3.x platform presets measured and reported, normalizing
  only under `--normalize`; since 4.0.0 they normalize by default
  (`--no-normalize` restores 3.x). The 4.0.0 stability split (12 stable tools,
  the rest beta) and the refusal of unnamed-language speech are also 4.x, not
  3.x, facts.
- **Python floor:** 3.10, set in 3.0.0, still runs through 4.x but is
  deprecated since 4.38.0 (`removed_in: 5.0.0`); `doctor` and the installer
  warn and name Python 3.11+. The FFmpeg >= 6.1 floor still stands.
- **Within 3.x:** a refused data stream once cost the subtitle track beside it
  (3.8.23) — since 3.10.1 it costs only itself. A multi-clip render once sized
  itself from `frame` while its timeline export disagreed (noted unchanged in
  3.8.22) — since 3.10.0 both take the `fit` object, as one-clip projects
  already did since 3.8.16. The VFR `atempo`/`freeze`/`reverse` timing items
  left open in 3.8.16 (#523) were closed in 3.8.22; the broll picture-window
  rounding left in 3.8.4 was closed in 3.8.12; `cut.py -o x.mka` re-encoding a
  picture, left open in 3.10.1, ended when `.mka` became audio-only
  (3.14.0–3.14.1). `cut.py --dry-run` planning a copy the real run might
  re-encode (3.8.9) gained `possible_reencode_reason` in 3.8.21.

## Rules 3.x established that still hold

- **Refuse before ffmpeg, name every problem.** A missing encoder or filter, an
  out-of-range or non-finite number, a flag the chosen mode does not read, an
  unknown brand/project/recipe key, a still where a clip is needed, a picture
  under an audio-only filename (`.mka` included), a `.wma` encode, an
  H.264/AAC encode named `.webm`, a media output with no extension, and a file
  in the wrong format are all refused `kind: input` (or `kind: ffmpeg` with
  `reason: encoder_missing`/`filter_missing`) before anything runs, dry runs
  included, with a stable `error.reason` and a hint naming the way out.
  `render.py` and `waveform.py` run their own dry run first so a missing
  component is refused before the first stage encodes anything.
- **Never claim what was not measured.** Unmeasured properties are
  `not_measured`/`unverified`, never a value or a pass: loudness of a clip
  shorter than one block, a length the container does not state (refused where
  a tool computes with it, with a remux hint), `subject_framing` after a
  reframe, a cached row's `verified` under `--dry-run`. Execution evidence is
  required for result claims (3.11.2), and a degraded result says so:
  `large_speed_change` above 1.15x (3.11.0), `audio_lead_dropped` on a copied
  extraction (3.8.23), `crop_check` for what a crop discards (3.12.0).
- **Streams are kept or reported.** `source_carry: {kept, dropped}` (3.3.0,
  later attachments and extra picture streams) and `dropped_non_av_streams`
  name lost subtitles, chapters, cover art, surround, timecode and audio
  tracks; text tracks convert to the output container's format; a chapter
  track is never copied as stray data; the start timecode moves with the
  picture. Tools write the picture and sound `probe()` describes
  (`probed_maps`, 3.6.6), not FFmpeg's default selection.
- **Picture and sound share one clock, to the frame and the sample.** VFR
  sources conform through the `fps` filter with the grid laid from the cut;
  windows and lengths keep the frame they name; sound ends, delays and fades
  are counted in samples, not milliseconds; late-starting streams are padded
  on the file's clock in cuts, joins, silence removal, sync, freeze, reverse,
  speedramp and transcription; joins cut whole frames and start transitions
  on their frame; `atempo` chains no longer lay sound early. A Matroska/WebM
  `DURATION` tag is read as the end it is, and a WAV is selected from its RIFF
  header.
- **Colour is converted with the matrix the output is tagged with.** SDR
  re-encodes land in BT.709, HDR/BT.2020 RGB in bt2020nc (3.13.1), alpha lines
  in tagged BT.709; `gbr` and `bt470m`/`bt470bg` tags are spelled as their
  destination takes them; BT.2020 with no transfer tag is BT.2020 SDR, not
  HLG; `--to-sdr` takes the source peak to SDR white and `look.py` matches it;
  full/limited range is converted when pictures mix; an identity LUT returns
  the source. Losing a used alpha is a failing `alpha` step, not `verified`.
- **Outputs and side files are guarded like inputs.** Nothing replaces an
  input (same file by hard link, case variant, side input, or project-named
  file included), an existing file without `--overwrite`, or a file that
  appeared at the output during the run (identity rechecked under the output
  lock); temps are created exclusively and never written through a planted
  link; a stale lock is taken over by one run only; an interrupted run names
  the file it kept and its exit code (124/130/143), and a second signal does
  not disturb the cleanup. Side files — SRT/ASS, EDL, chapters, plans, reports,
  packs — get the same guards, and one that belongs to a run (an EDL, a
  generated caption SRT) is delivered only once that run's output exists.
- **Caller text and files are data.** One reader for text (BOM dropped, line
  ends normalised) and JSON (too deep or wrong-typed refused); SRT cues grouped
  by timing line as ffmpeg reads them; caption, graphics and brand colours are
  six hex digits, and colour flags take six or eight bare hex digits or a known
  colour name; control characters and line breaks from arguments are
  escaped in messages; DASH/IMF manifests, playlists and `subfile:` URLs are
  refused by content; a path with a line break never enters a concat list; a
  `%` in a still's name is literal. MCP arguments are never read as options,
  and read-only tools refuse `--plan` over MCP.
- **Caches key everything an output depends on** — side inputs, brand logo and
  font, project files — by nanosecond mtime, recomputed on `--watch` passes
  and again when a stage ends; a stage whose inputs changed mid-run stores
  nothing. A batch step that writes without naming `{out}` is refused rather
  than delivering a stale file, and `--watch` waits for a source to settle.
- **Captions are laid out as drawn.** Wrapping respects kinsoku and phrase
  rules (fullwidth punctuation, reduplicated ideographs, common Chinese
  two-character words), keeps the space at a moved break, and wraps Korean at
  spaces; scripts beyond Latin are detected and given a covering font or
  refused (eight more in 3.8.10, Vietnamese coverage in 3.14.0, RTL reading
  order preserved); karaoke follows word timings through layout rewrites and
  `--offset`; `--mode mux` adds a soft track without burn-in layout; the font
  reported is the font libass drew with, substitution included.

## Landmarks by release

Facts not already stated above, in release order:

- **3.1.x** — ffmpeg failures name their cause (`disk_full`, `input_incomplete`,
  …), no orphan ffmpeg on Linux (`PR_SET_PDEATHSIG`), no blind second encode;
  lean builds without libass/drawtext refuse or fall back with a recorded
  fallback; dropped audio tracks reported by every writing tool; HDR10 static
  metadata reaches libx265/SVT-AV1; filler transcription primes Whisper with
  the filler list; timeline export honours source timecode, rates and media
  ends; the round-1 audit fixed colour, A/V sync and non-square-pixel
  geometry across the tools. SKILL.md split into `references/` (3.1.2).
- **3.2.x** — alpha masters (`prores4444`, `qtrle`, `vp9-alpha`, `hap-alpha`),
  `export.py --preset key-fill`, DNxHR presets, `loudness.py --versions`,
  `loop.py --crossfade` with a measured seam, `look.py --guides`;
  `cut.py --smart` (keyframe-aware, frame-exact H.264, checked, with named
  fallback), `check.py --levels` / `color.py --legalize`, `probe.py
  --keyframes-near`; `scenes.py --beats` on audio-only input, beat grid within
  1 ms of a click track; `--denoise-strength` narrowed to 20..60.
- **3.3.0–3.4.x** — `npx ffmpeg-skill mcp`, `tests/sweep.py` and the
  sibling-sweep rule, a reduced `plugin` branch and `skills/` copy for
  Codex/Gemini, odd-sized picture fixes; `check.py --compare --expect-changed`
  grades where a picture may differ, tile by tile; no numeric flag takes
  `nan`/`inf`; plugin listing, icon and privacy page settled.
- **3.5.0–3.6.x** — `silence.py --margin-lead`/`--margin-tail`, then
  `--sentence-min-silence`/`--sentence-margin-tail` keyed on transcript
  punctuation; MCP Registry publishing automated with recovery for a tagged
  version npm lacks; security hardening (pinned Actions, per-job write scopes,
  fuzzed parsers, manifest/temp/link guards); sequence frame grid exact over
  long runs; `audio.py --downmix` ITU BS.775 without clipping.
- **3.7.0–3.8.0** — `audio.py --tempo`, `--length-samples`, `--sample-rate`,
  `--channel`, each verified in the written file; limiter latency compensated;
  `check.py --platform` duration and size rows became guidance (WARN, exit
  code changed), caller
  limits still FAIL, the table dated and known stale.
- **3.8.1–3.8.23** — the long audit tail: sample-exact sound in grid/broll/
  multicam/overlay/waveform/loop/pad/freeze, flag-range and mode-irrelevant-flag
  refusals, contract and docs made to match the code (`contract --json --tool
  NAME` for one tool), render/batch cache and work-directory ownership,
  caption/text-drawing audit, VFR conform, odd-pixel overlay and crop
  placement, MCP cancellation and failure documents, brand-key and font-file
  refusals. Exact items are in the range files; several entries list what was
  deliberately not changed.
- **3.9.0–3.10.x** — `fit.py` reports the measured `picture` rectangle after a
  reframe; `stabilize.py` takes RGB; VFR cut grid and hold/pad last-frame
  fixes; `.aif`/`.aiff`/`.caf` written as 16-bit PCM (3.9.3).
- **3.11.0–3.15.1** — crop-discards reporting, doctor licence and
  Whisper-startup checks, MCP tool selection (`FFMPEG_SKILL_MCP_TOOLS`),
  drop-frame captions, `look.py --compare-at`, `waveform.py --at`, live encode
  progress to MCP, `npx ffmpeg-skill setup` (3.15.0), and CI checks that stop
  fixes from fixing earlier fixes (3.15.1).

## Detail Files

Verbatim notes for each range; open the one covering the version you need
with `muse.read` for exact wording, PR numbers, measurements, or rationale.

- `CHANGELOG-3.9.2-3.15.1.md` — 3.15.1 down to 3.9.2: setup command, `.mka`
  audio, RTL/Chinese/Vietnamese captions, HDR RGB matrix, MCP tool selection
  and progress, crop_check, large-retime warning, refused-stream and
  audio-only-extension rules, multi-clip `fit` sizing, aif/caf/wma handling,
  VFR cut grid and hold/pad, cache re-keying.
- `CHANGELOG-3.8.20-3.9.1.md` — 3.9.1 down to 3.8.20: measured picture
  placement, still refusals, stabilize RGB, caption font reporting, VFR
  reverse/atempo/freeze timing, render up-front refusal, batch `{out}` and
  side-file rules, digit-leading brand colours.
- `CHANGELOG-3.8.16-3.8.19.md` — 3.8.19 down to 3.8.16: side-input output
  guards, blurred-pad and sequence-frame checks, broll/grid stills, brand-key
  refusal, audit #465 shared-code and MCP items, VFR fps-filter conform,
  odd-pixel overlay/crop, one-clip timeline sizing.
- `CHANGELOG-3.8.14-3.8.15.md` — 3.8.15 down to 3.8.14: alpha key luma, verify
  input guards, `--json-brief` everywhere, BT.2020-no-transfer tagging, proxy
  and sphere defaults, youtube fps limit, `contract --tool`, npm bytecode,
  gallery and agent-eval honesty.
- `CHANGELOG-3.8.13.md` — 3.8.13: audio duck/limit/fade/bitrate semantics, sync
  confidence, multicam switch/drift, scenes highlights and sheet at scale,
  silence margins and EDL timing, smart-cut GOP copy, Matroska duration tags,
  WAV selection on FFmpeg 9.
- `CHANGELOG-3.8.9-3.8.12.md` — 3.8.12 down to 3.8.9: frame/sample-exact
  windows, broll and sync placement, compositing and edge-input audit,
  caption script/wrap/karaoke audit, missing encoder/filter refusal,
  unmeasured reporting, wrong-format refusals.
- `CHANGELOG-3.8.4-3.8.8.md` — 3.8.8 down to 3.8.4: cache keys and render work
  directory, container naming, caller-text injection guards, EDL limits,
  contract/docs accuracy, flag-range and mode-irrelevant refusals, karaoke
  sidecar timing, sample-exact fit/broll/sync sound.
- `CHANGELOG-3.7.0-3.8.3.md` — 3.8.3 down to 3.7.0: sample-exact overlay/
  waveform/loop/pad/freeze, alpha-line BT.709, no-length input refusal,
  platform guidance rows, audio tempo/length/rate/channel, `.webm` refusal.
- `CHANGELOG-3.6.4-3.6.7.md` — 3.6.7 down to 3.6.4: test/CI/installer/eval
  audit, not-measured reporting, probed stream mapping, one text/JSON reader,
  output identity under lock, sequence frame grid, release recovery.
- `CHANGELOG-3.6.1-3.6.3.md` — 3.6.3 down to 3.6.1: whole-frame joins and
  transitions, security hardening and MCP annotations, batch watch settling,
  emoji/wrap/caption-markup fixes, timecode movement, downmix, tone mapping,
  manifest and temp-file guards, six-hex colours.
- `CHANGELOG-3.2.3-3.6.0.md` — 3.6.0 down to 3.2.3: sentence-aware silence,
  margin lead/tail, MCP Registry publishing, plugin listing, expect-changed,
  nan/inf refusal, source_carry, sweep tooling, alpha path, smart cut, legal
  levels, beat grid, alpha masters and DNxHR.
- `CHANGELOG-3.1.7-3.2.2.md` — 3.2.2 down to 3.1.7: beat grid accuracy,
  denoise range, guides/key-fill/alpha/DNxHR/loudness versions, batch and
  render orchestration, filler and transcript timing, timeline export,
  subtitle conversion, Windows fonts, contract drift.
- `CHANGELOG-3.1.4-3.1.6.md` — 3.1.6 down to 3.1.4: colour/sync/geometry audit
  round 1, side-file guards and path spelling, HDR10 static metadata, notes
  escaping.
- `CHANGELOG-3.0.0-3.1.3.md` — 3.1.3 down to 3.0.0: message escaping, dropped
  audio tracks, lean-build fallbacks, filler priming, Pages landing page,
  failure reasons, and the 3.0.0 break (floors, contract 2.0, cut defaults).
