# Changelog detail — 3.6.7 down to 3.6.4

Verbatim release notes, as originally published, for 3.6.7 down to 3.6.4: test/CI/installer/eval audit, not-measured reporting, probed stream mapping, one text/JSON reader, output identity under lock, sequence frame grid, release recovery. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.6.7

_Automated release: version and notes generated from pull requests merged since 3.6.6._

### Changed

- **Tests no longer depend on the order they run in** (#467: A227, A228, A229, and the `gappy.mp4`
  item). `emoji_src.mp4` was built by three classes with different content, so `EmojiTests`
  usually ran without its sound; `export_reels.mp4` was a `--fit crop` fixture in `test_analysis`
  and a `--fit pad` output of `test_delivery`; `gappy.mp4` had two layouts; and
  `test_sequence_no_match_refused` used a directory another test creates, so it tested the
  missing-directory refusal instead. Each now has its own file, and the sequence test makes its
  directory and asserts the "no files match" refusal.
- **Three test defects** (#467: A230, A231, A232). `ContractTests` and `SilentPathTests` remove
  the temp folders they make; `_ass_advance` escapes the path it puts into `ass=` (a colon in it
  made the emoji-placeholder test skip); `test_json_determinism` compared a document with itself
  and now compares the emitted key order with the sorted one at every depth. The second A232
  item, a "cached" test that passes without the cache, could not be identified in the tree and is
  not changed.
- **`tests/sweep.py` runs every one-file tool** (#467: A225; #466: A216). Seven were left out
  (`probe`, `check`, `cropdetect`, `scenes`, `sphere`, `verify`, `waveform`): the table has 32 rows
  for 31 tools, a tool that takes no `-o` is run without one, and a `--baseline` run uses its own
  folder. `BY_HAND` names the eleven tools the table cannot run, and a test fails when a script is
  in neither list. CONTRIBUTING's "25 single-input tools" (24, `cut` counted twice) is corrected.
- **CI: a release no longer rebases its bump onto a merge it did not read** (#467: A25). A PR
  merged while the bump was being prepared was put under the release commit by `git pull
  --rebase`: it shipped in the tag without its label or changelog line, and its own run found
  nothing to release. The push is tried once; when `main` has moved, that run drops the bump and
  releases nothing, and the newer merge's queued run releases both.
- **CI: GitHub Pages is rebuilt after a release** (#467: A28). The bump commit carries
  `[skip ci]`, so the site kept the previous version and showed the shipped notes under
  "Unreleased". `release.yml` now dispatches `pages.yml` once the tag exists (the job gains
  `actions: write`); a failed dispatch does not stop the npm publish and turns the job red at its
  end.
- **Installer** (#467: A29, A30, A31, A37). `npx ffmpeg-skill` from a git checkout copies what
  the npm package ships (2.6 MB) instead of all of `docs/` and `references/` (17 MB), and copies
  `LICENSE`. An unknown argument, or `--dir` with no value, is refused with exit 2 before anything
  is installed or removed (`--uninstall --cursr` used to remove the Claude Code install). A failed
  install removes its `ffmpeg-skill.tmp-<pid>/` scratch folder, and `--uninstall` removes ones an
  interrupted install left.
- **Docs corrected against the code** (#466: A203, A204, A205, A206, A207, A208, A213, A214, A215;
  #467: A35, A248, A249). README: `contract_version` is 2.0, not 1.0; a PR does write
  `CHANGELOG.md` notes; three demos use AI-generated footage; the Gemini CLI install is the whole
  repository; the no-Node route copies `docs/contract.md`, not `docs/`. CONTRIBUTING: the MCP
  Registry entry is published by `release.yml`. Roadmap: `look.py --best-frame` never shipped, and
  the document ends at 2.0.0. CHANGELOG: the two `## 1.15.0` headings are one section, so the
  release-notes extraction reads all of it. The notes under `.claude/skills/` no longer say
  there is no release workflow, that an existing output is replaced without a word, that CI has
  no `concurrency`, that there are 22 tools, or that `probe` is an `analysis_only` tool.
- **Evals, demos and examples** (#467: A242, A245, A246, A250, A251, A252, A253, A272, A273).
  Gallery commands are shell-quoted (an unquoted `#` colour made the rest of a pasted line a
  comment). `examples/make_demo.sh` passes `--overwrite`, so a second run works, and says it runs
  13 of the 42 scripts. `evals/write_fixtures.py` builds `source.mp4`, so `kw1`, `ff1` and `--all`
  stage; `evals/grade_runs.py` reads `agent_prompts.json`; `evals/grade_runs_25.py` pairs each
  command with its own output by tool-use id, and grades a run that never started `NOT_RUN`;
  `evals/README.md` counts 99 + 11 prompts and says which paths in them are the maintainer's.

### Fixed

- **In the paths below, a measurement that did not happen is reported as not measured instead of as a value or a pass**
  (A60, A67, A76, A97, A111, A113, A114, A117, A131, A172, A182, A193, A236, A237, A239, A240,
  A241, A257). `check.py` PASSed the duration of a file that states no length (read as 0.00 s) and
  dropped its `--content` black/frozen/silence rows; those rows are now "could not measure"
  (duration FAILs under a length limit), as are an unread frame rate and file size. Its aspect row
  reads the displayed frame, so a 16:9 anamorphic file (1440x1080 at SAR 4:3) is 16:9, not 4:3,
  and `--platform custom --tp N` without `--lufs` now measures the true peak instead of reporting
  0 failed. `multicam.py --fix-drift` reports `drift_ppm: null` and a `drift_skipped_reason`
  (`too_short` / `low_confidence`, a `drift_correction_skipped` skip) for a camera whose drift it
  did not measure, as `sync.py` does, where it said 0.0. A clip shorter than one 400 ms loudness
  block is not silent: `loudness.py --measure-only` says `too_short` with its true peak and a
  normalisation is refused (`error.reason: audio_too_short`) without telling the caller to replace
  the audio; `export.py` records `loudness_not_measured` with the measured peak instead of
  `output_audio_silent`, and `check.py`'s loudness row WARNs. A loudness step on an output with no
  integrated loudness fails (`not_measured`) where a silent one passed. `loudness.py` reports
  `loudnorm_mode` and, when loudnorm fell back to dynamic mode, its shortfall note says so instead
  of blaming the encoder. `caption.py` reports `size_used: null` when no fit ran (a
  `--transcribe --dry-run`), `fit_scope: file` with a note when `--fit-size-scope cue` met the
  plain SRT burn (which draws one size), and a kept subtitle track's own default disposition in
  `--mode mux` (`probe.py`'s `subtitle_stream_details` carries `default`), clearing it when
  `--default-track` makes a new track the default. `render.py --dry-run` plans a clip's speed on
  its in..out (a stand-in 10 s only when nothing can be read, recorded as
  `speed_length_placeholder`), and a pack row whose check did not run says `not checked`, not
  `pass`. `overlay.py` and `graphics.py` refuse a `--start` at or after the end of the video,
  where they completed `verified: true` with nothing drawn. `pad.py` records the even scale it
  adds (`odd_dimensions_scaled_even`). A stopped run says "nothing was written" only when no file
  it wrote is on disk. `verify.py --dry-run` (accepted and ignored) says `dry_run: false` and a
  note. The contract lists `metadata` (`--auto-chapters`), `cut` (`--snap beats`), `render` and
  `batch` as `analysis_only` under `--dry-run`, which a test now derives from what each tool's dry
  run decodes; `report`'s note no longer claims contact sheets are measured, and `commands` no
  longer claims every ffmpeg command line.
- fix: a measurement that did not happen is reported as not measured (#490)
- chore: tests, CI, installer, evals and docs findings from the audit (#489)

## 3.6.6

_Automated release: version and notes generated from pull requests merged since 3.6.5._

### Fixed

- **A tool writes the picture and the sound it measured, on a file with two of either** (A110,
  A118, A128, A258). Where a command had no `-map`, FFmpeg's default selection chose the largest
  picture and the track with the default disposition or the most channels, while every
  measurement and check was taken from what `probe()` describes: the first picture that is not a
  cover (`V:0`) and the first audio track (`a:0`). `loudness.py` measured track 1 and applied that
  gain to track 0 (a -16 LUFS target came out more than 10 LU short); `export.py` exported a different track
  depending on whether the source had a subtitle stream; `cut.py` and `crop.py` wrote the larger
  picture they never probed (`crop.py`'s rectangle was checked against the other one);
  `stabilize.py` analysed and wrote it too. `audio.py --mono` read the channel count of track 0
  for the `--audio-stream` track, so a stereo track came out stereo and a mono one lost 6 dB.
  `_common.probe.probed_maps()` now maps those streams, and the shared measurements
  (`decode_pcm_mono`, `decode_gray_frames`, `measured_level_dbfs`, `detect_silences`,
  `detect_scenes`, `analyze_levels`) read them, as do `check.py`'s loudness row, `cropdetect.py`,
  `look.py`, `scenes.py --sheet`, `silence.py`'s cut levels and `sync.py`'s output. A file with
  one picture and one sound builds the same `cut.py` stream copy as before; with several, the copy
  maps the first subtitle stream where the container holds it as it is and reports it dropped
  (`dropped_non_av_streams`) where it does not.
- fix: map the picture and sound probe() describes on every tool (#484)

## 3.6.5

_Automated release: version and notes generated from pull requests merged since 3.6.4._

### Fixed

- **Caller text and JSON files are read one way, and odd input is read as ffmpeg reads it or
  refused as `kind: input`** (#457, #465: A262, A269, A73, A19, A268, A16, A15, A270, A66, A12,
  A20, A14, A13, A18, A17). Text files go through one reader that drops a UTF-8 BOM and ends every
  line at `\n` (`\r\r\n` is one line end): `metadata.py --chapters`, `silence.py
  --filler-words` and `--words` and `join.py --list` no longer keep the BOM in their first entry
  (join's `--list` is also refused as input, not a traceback, when it is not UTF-8). SRT cues are
  grouped by timing line: an SRT with no blank lines between cues, `\r\r\n` line ends, position
  fields (`X1:.. Y1:..`) or a second `-->` reads as ffmpeg's SRT demuxer reads it, and a cue line of
  only spaces no longer splits the SRT `write_srt()` writes. `caption.py --text` splits a line at
  `\n` only (not U+2028 or U+0085), and reads `3 to 5 apples` as text: with `to` both sides must be
  clock times (`0:03 to 0:05`); `0-1 Hello` still reads bare seconds. JSON files a caller names
  (render projects and plans, batch recipes and their project, brand files, `--words`, `cut.py
  --snap-source`) nested too
  deep, or of the wrong type where the run reads them (`clips[].speed`, `audio.stems`,
  `export.preset`; a plan's `inputs`, `unbound_inputs`, `verify`, `commands`, `cwd`; a recipe's `glob`, `project`,
  `output_dir`, `suffix`, `ext`, `clip_key`, an absolute glob or a step that is not a list; a brand
  that is not an object or whose `caption`/`styles.caption` is not one), are refused as
  `kind: input`; a plan gets the new `error.reason` `plan_field_invalid`. In a whisper word-timing
  JSON, a segment of the wrong shape (a string or a list) contributes no word timings, as the
  reader's docstring says, while valid words elsewhere in the file are still read;
  `silence.py --words` refuses a file only when no valid word is left. `caption.py --ass`
  with `--offset` refuses a file that is not UTF-8 on the real run as the dry run does.
- fix: one reader for caller text and JSON files; SRT cues keyed on timing lines (#483)
- test(join): cut, crop and join of three H.264 + AAC parts keeps every frame (#482)
- test(join): short H.264 + AAC MP4 clips keep their frames (#481)

## 3.6.4

_Automated release: version and notes generated from pull requests merged since 3.6.3._

### Fixed

- **A file put at the output path during a run is no longer replaced where the tool replaces it
  after a check** (#470). Whether an existing
  target may be replaced was decided at the output check, before the encode, and the replace
  after it did not look again: a file another process saved there meanwhile (over a file
  `batch.py --watch` had delivered, or at a path that was empty) was replaced. `run()`,
  `place_output()` and the files export.py and silence.py replace themselves (the fill beside a
  key, `--normalize`, `--timemap`) now compare the target's identity under the output lock right
  before the replace and refuse a changed or new file (`kind: input`, `reason: output_exists`),
  removing the new output's temp. A fill and its key are both checked before either is replaced,
  and the fill is put back if the key's replace then fails; a symlink created at an absent
  target, or a directory link switched on the way to it, counts as a different file.
  `--overwrite` still replaces whatever is at the path. Not covered: a process that ignores the
  lock file and writes the target in the instant between the last comparison and the replace; a
  target that did not exist, created between that comparison and ffmpeg opening it (ffmpeg
  writes it directly); and side files written with a plain open (subtitles, EDL, chapter lists),
  which are not compared again.

- **`sequence.py` keeps every frame on its frame grid in a long sequence** (#474). Each image was
  written to the concat list as `duration 0.033333` at 30 fps, 3.3e-7 s short of 1/30, and the
  demuxer adds the durations up: after about 50,000 frames (28 minutes) the running total was half a
  frame behind and a frame could be dropped or repeated; 29.97 and 23.976 drifted the same way.
  Each duration is now the difference of two frame positions at the exact rate, each rounded once
  to the microsecond, so the total stays within half a microsecond of the frame's time. `--fps 29.97`
  and `23.976` are read as 30000/1001 and 24000/1001, as the other tools read them, and the output
  is tagged at that rate. Each image is also read at that rate (`option framerate` per concat
  entry), not the image demuxer's default 25: two images could land on one input timestamp (at
  29.97 frames 3 and 4; at 120 fps a third of them) and the fps filter repeated one and dropped the
  other, with the frame count still right. Test:
  `test_sequence_keeps_every_picture_in_order_at_a_high_rate`.

### Changed

- **A version that was tagged but never reached npm can be finished from CI** (#448). A release
  whose npm publish failed kept its tag, and a re-run skipped the publish because the tag existed;
  the only way out was a hand publish with no provenance. `release.yml` now takes a
  `workflow_dispatch` with a `version`; dispatched on the tag
  (`gh workflow run release.yml --ref vX.Y.Z -f version=X.Y.Z`), its `recover` job checks out the
  tag, refuses a malformed version, a missing tag, a run on another commit and a version npm
  already has, and publishes with `--provenance` under `latest` when the version is above every
  stable version on npm and `backport` otherwise (`.github/scripts/recover_release.py`). It then
  publishes the `plugin` branch when it has no commit for that version and its tip is older (a
  backport leaves a newer branch alone), and the MCP Registry entry when it is missing (never for a
  backport). A tag cut before this job existed (every tag up to v3.6.3) has no `recover` job at its
  commit, so dispatching on it cannot recover that version. Test:
  `test_release_recovery_publishes_only_a_tagged_version_npm_lacks`.
- fix: recheck outputs under the lock, sequence frame grid, release recovery dispatch (#480)

