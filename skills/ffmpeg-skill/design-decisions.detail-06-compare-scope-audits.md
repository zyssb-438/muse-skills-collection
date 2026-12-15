# Design decisions — detail 06: After 3.2.3 — two reports from outside (#436, #437) … After 3.8.3 — the millisecond in fit.py, broll.py and sync.py, and where it changes nothing (follow-ups of #470)

Detail for [docs/design-decisions.md](docs/design-decisions.md). Outside reports, plugin installs, declared change scope for compare (all four phases), check.py content rows, protocol allow-list, join crossfade default, non-finite numbers, MCP registry/annotations, platform limits, sample/millisecond timing.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 3.2.3 — two reports from outside (#436, #437)

- **A `force_style` Alignment is the legacy SSA number, a Style line's is the numpad one.**
  `caption.py` keeps two tables: `ALIGN` for the ASS file it writes (`--text`, `--transcribe`,
  karaoke) and `FORCE_STYLE_ALIGN` for the SRT burn. They agree on the bottom row only, which is
  why the default placement hid the bug. Measured on libass 0.17.1 (FFmpeg 6.1.1) and reported on
  FFmpeg 9.0.2. Code: `caption.FORCE_STYLE_ALIGN`. Test:
  `UserReportTests.test_caption_srt_position_lands_where_it_says` (the text's bounding box on the
  burned frame, for all seven positions).
- **An odd-sized BT.601 source is padded to even for its matrix conversion and cropped back to
  its own size, not cropped or scaled.** The `colorspace` filter refuses an odd frame, and it has
  to come first in the graph (it converts the source's own pixels). Padding by one row or column
  and cropping it off again after the conversion loses and resamples nothing (a 4:2:0 frame's
  chroma planes are the same size either way), so a caller's own rectangle (`crop.py --x 1
  --width 628` on a 629-wide source) still addresses the pixels it measured; a first version
  cropped the edge off and shifted such a rectangle. The odd axis is read after the rotation swap
  FFmpeg applies before the graph. `_MATRIX_FILTER_RE` accepts the wrapped form, so the code that
  folds the conversion into a tool's own `-vf` still finds it (without that the command carried
  two `-vf` and the second replaced the tool's graph). Code:
  `_common.color.bt709_matrix_filter()`. Test: `UserReportTests.test_insert_takes_an_odd_sized_jpeg`.

## After 3.2.3 — what a plugin install copies, and what it leaves out

- **The plugin tree is a branch built from the npm tarball, not the repository root.** A plugin
  host copies whatever the marketplace entry points at; at `./` that is every tracked file (28 MB:
  tests, evals, the site, brand files, docs images) for a skill that reads 2.6 MB. Each release
  commits the npm tarball's contents, plus `.claude-plugin/plugin.json` and
  `skills/ffmpeg-skill/SKILL.md`, to the `plugin` branch (`.github/scripts/publish_plugin_branch.sh`,
  run by release.yml before the npm publish). An npm plugin source was measured and rejected:
  Claude Code 2.1.322 and Codex 0.167 both shell out to `npm` for it ("npm exited with an error",
  "npm pack failed" without one), and the plugin route has never needed Node. A git source with
  `ref` installed with git alone in both, but not alike: from the 3.3.0 branch (tree at the root,
  a `url` source) Claude Code cached 2.6 MB and Codex kept the whole clone with every branch's
  history (39 MB, more than the repository's files). So since 3.4.0 the branch holds the tree
  under `ffmpeg-skill/`, for a `git-subdir` source: both hosts then copy that directory alone and
  keep no `.git` (2.6 MB each, measured). The two plugin files stay out of the npm package itself
  because `npx ffmpeg-skill` copies the package into an agent's skills folder, where a second
  `SKILL.md` under `skills/` would be the same skill twice. The marketplace entry moved from `./`
  to that directory after 3.4.0 had published the layout, and after both hosts installed from the
  real branch through it (3.4.0, 2.7 MB each, no `.git`). The marketplace itself is still this
  repository, so `marketplace add` checks it out: 50 MB in Claude Code and 66 MB in Codex, or
  1.1 MB and 2.2 MB with `--sparse .claude-plugin`, which the README's commands use. The one-line
  `/plugin install ... --marketplace` form was not measured. The cost of the move is a floor: by
  Claude Code's changelog a `git-subdir` source exists from 2.1.69, and installs correctly on git
  older than 2.39 only from 2.1.288. Neither older combination was run here; the README names
  both and points older installs at `npx ffmpeg-skill`.
  Test: `test_plugin_branch_tree_is_the_runtime_set`.
- **The plugin tree is the npm tarball minus `bin/`, plus the manifest, the `skills/` copy and
  the icon.** `bin/install.js` is the `npx ffmpeg-skill` installer: it copies the package into a
  skills folder and shells out to `python3` and `ffmpeg -version`. A plugin host does the
  installing, and the Claude plugin directory's checks read the file as an install-time risk
  (three findings on the 3.4.0 branch, plus a notice that `bin/` will later be accepted only from
  verified organisations). So the tree leaves it out and removes `bin` from its `package.json`,
  which the contract still reads for the version. `.claude-plugin/icon.png` is `assets/icon.png`;
  the directory takes the icon once, at the first submission, so it has to be on the branch before
  that. Same test.
- **The plugin does not register the MCP server.** `mcp/server.py` rides along in the plugin tree,
  but no `.mcp.json` or `mcpServers` entry starts it. In a host that runs a plugin (Claude Code,
  Codex, Gemini CLI) the agent has a shell, and the skill reaches all 42 tools through it; the MCP
  server exposes 12 tools whose definitions are 68 KB (about 17,000 tokens) and would be loaded
  into every session of a host that does not defer tool definitions, for a second route to the
  same scripts. The server is for clients without a shell, which do not install plugins: they get
  it from the MCP Registry entry (`server.json`) or the one-line config in the README
  (`npx -y ffmpeg-skill mcp`). Report this as a defect only with a host that runs plugins, has no
  shell, and cannot add an MCP server by its own config.

## After 3.3.0 — a declared change scope for `check.py --compare` (#439)

- **`--expect-changed` takes the scope from the caller and only measures.** The tool does not
  decide what an edit was meant to touch, and it does not align frames: pairs are by decode order,
  as `--compare` has paired them since 2.24. A declared span is closed at both ends and widened to
  whole frames (`between(t,3,5)` draws on the frame at 5.000 s). With a rectangle, the tiles it
  does not touch are still held to "unchanged" in those frames. Code: `check.change_scope()`,
  `_common.probe.change_tiles()`. Tests:
  `test_check_expect_changed_fails_on_a_change_outside_the_declaration`,
  `test_change_scope_is_closed_at_both_ends_and_holds_the_rest_of_a_rectangle_frame`.
- **Rectangles and reported places are in the displayed picture.** Both files go through
  `square_pixels()` before they are subtracted, so the grid covers `display_size()`: rotation
  applied and non-square pixels squared (1440x1080 at 4:3 is 1920x1080). A first version used the
  stored width, which refused a rectangle that fits the picture a viewer sees and picked the wrong
  tiles for one that passed.
- **"Not compared" is FAIL here, where `similarity` says WARN.** Another frame size, another frame
  count, a frame count or frame times that cannot be read, or a pass that failed: the flag exists to
  stop a false "nothing else changed", and a check that did not run would be one. The same
  reasoning as `--expect-identity`. An edit that changes the length therefore fails as not
  compared; declaring a removed span is a later phase, never detection.
- **Tiles, not SSIM.** In the issue's measurements a 200x60 box on 1920x1080 (0.6 % of the frame) leaves every frame's SSIM
  above `COMPARE_SSIM_WARN` on a clean source, and on a noisy one the edited and unedited frames'
  SSIM ranges overlap. The difference of the two pictures as 8-bit RGB, area-scaled to 32x18, with
  a tile's value the largest of its channels, separates them: 72 or more inside the edit against
  16 or less outside, in every case below.
- **The floor is 24, from footage, not 16.** The issue proposed 16 from synthetic pictures and
  asked for it to be set from real ones. The same box, 3 s to 5 s, FFmpeg 6.1.1, libx264:

  | source | settings | edited frames (min-max) | everything else (max) |
  |---|---|---|---|
  | iPhone 4K60 HEVC, scaled to 1080p30 | crf 20 veryfast | 72-128 | 9 |
  | same | crf 23 medium | 73-128 | 11 |
  | same | crf 28 medium | 73-128 | 16 |
  | Android screen recording 720x1600 | crf 20, 23, 28 | 107-109 | 3, 3, 4 |

  "Everything else" is not zero because later frames of a GOP are predicted from the changed ones
  and the rate control looks ahead; it grows with the quantiser and reached 16 at crf 28. A floor
  of 16 would sit on that value; 24 leaves a margin and is a third of the smallest edit measured.
  Two encodes with the same settings and no edit gave 0 everywhere. The row prints the floor and
  the largest tile that stayed under it (`quiet_peak`), so a run close to the floor shows. Two
  sources and one encoder are not a survey: `--change-floor` exists for footage this did not cover.
- **Files that are not encoded alike are a WARN and a note, not a higher floor.** A different
  preset alone moved the largest tile of every frame to 11 on a noisy source (and the mean SSIM to
  0.87) in the issue's measurements: the comparison then measures the encoder. The row compares codec, pixel format and frame
  rate and says so; it cannot see a different CRF or preset, which the docs state.
- **A changed frame is kept as a bit mask of its tiles.** Two unrelated files differ in every tile
  of every frame; as lists of tuples an hour of that is tens of millions of objects, as masks about
  10 MB. The pass streams 1728 bytes a frame and a frame under the floor costs one `max()`.
- **Limits, stated in `references/scripts.md`.** A change much smaller than a tile is diluted (a
  full-contrast change needs about a tenth of a tile); a faint shift over the whole picture stays
  under the floor in every tile, and `similarity` is the row for that; picture only. Measured on
  FFmpeg 6.1.1 locally; the test runs on every FFmpeg in CI.

## After 4.8.3 — a declared change scope for sound: `--expect-audio-changed` (#442 phase 2)

- **The same contract as `--expect-changed`, for sound.** The caller declares where the sound may
  differ (`SPAN|none`, the span spelled as phase 1's, no rectangle), the tool only measures, "not
  compared" is FAIL (another length, a missing track, a failed pass), a declared span that did not
  change is WARN, and files that are not encoded alike (codec, sample rate, channels) are a WARN
  and a note on an otherwise passing row. Spans are closed at both ends and placed on whole
  windows (`times[n] <= end and times[n+1] > start`), as for frames. Same length only: a removed
  span (phase 3) is a declaration, never detection. Code: `check.audio_change_row()`,
  `_common.probe.audio_change_windows()`. Test:
  `test_check_expect_audio_changed_finds_the_edited_windows_and_not_a_re_encode`.
- **Windows of 0.1 s, the last partial one not compared.** The edits this is for are a word (a few
  tenths of a second) or a level change over seconds; 0.1 s places both to a tenth. The stretch
  under one window at the end is dropped: with it, a window of a few samples that a codec's
  padding had made differ between two copies of the same sound read as a change (found in the
  first test).
- **Not a waveform floor alone.** AAC keeps little of a noise's waveform: re-encoded pink noise
  differs from its source by -7.6 dB against the signal at 128 kbps (-5.1 at 64 kbps, -4.4 at 32),
  while real recordings sit at -18 to -23 dB (128 kbps). A floor above -5 dB on the waveform would
  also pass every gain change under 6 dB (a +3 dB change is -10.7 dB; a +6 dB one -6.0 dB). So a
  window changed when either test says so, both in dB against the louder file's own level in that
  window and per channel (stereo; mono is duplicated, 5.1 downmixed):
  1. the difference's RMS is above **-3 dB** of the signal (and above -70 dBFS: a difference under
     that is 16-bit noise, not an edit). Replaced, inserted or muted sound is 0 dB or above because
     the level is the louder file's; a codec's error is a fraction of the signal.
  2. the two levels are more than **2.5 dB** apart (both above -60 dBFS). This is the test for
     a gain change: the level moves by what the gain was, a codec leaves it within 1.5 dB.
- **The floors are from 78 re-encodes, not guessed.** Ten 8 s sources at 48 kHz stereo: a tone,
  pink noise, speech-like noise (two levels, the quieter at -54 dBFS mean), a decaying chord and
  five LibreOffice gallery sound effects (11 or 22 kHz mono, looped to 8 s: applause, drama, a
  storm, a nature recording, a spoken clip), each through AAC at 32, 64, 96, 128 and 256 kbps, AAC
  at 44.1 kHz, MP3 128 kbps and Opus 64 kbps, FFmpeg 6.1.1. Worst unchanged window, test 1 / test 2
  (dB):

  | encode | test 1 (floor -3) | test 2 (floor 2.5) |
  |---|---|---|
  | AAC 256 / 128 kbps, MP3 128, AAC 44.1 kHz | -13.1 / -7.6 (pink noise) | 0.7 |
  | AAC 64 kbps | -5.1 (pink noise) | 1.5 |
  | AAC 32 kbps | -1.1 (storm) | 3.2 (storm) |
  | Opus 64 kbps | -2.8 (pink noise) | 2.8 (pink noise) |

  At 64 kbps and above on every source and for the MP3, nothing is flagged; the margin to test 1
  is 2.1 dB at its narrowest (64 kbps AAC on pink noise, the hardest source) and to test 2 is 1.0.
  The two rates under that, and Opus on noise, are flagged: the file is then not the same sound
  to the ear either, and the row prints the floor and the largest unchanged window (`quiet_peak`),
  as phase 1's does. Edits through AAC 128 kbps on the same sources: a +6 dB or -3 dB gain over
  2-3 s flagged windows 20-29 (2.0-3.0 s) on every source with sound in them (the speech-like ones
  skip their own silent dips: a gain on silence is no change); +2 dB was found in one to three windows on four sources
  and in none on the rest (under the floor by design); a word replaced by other sound and one muted were
  found at their own windows on all of them.
- **Sound that starts later is placed on the container's clock.** A window's time is its index
  times 0.1 s plus the audio stream's lead over the container start, so a span means the same
  second as for `--expect-changed`.
- **No `--audio-change-floor`.** Phase 1 has `--change-floor` for footage the measurements did not
  cover; this phase adds no option under the feature freeze (the owner's decision of 2026-11-26
  covers `--expect-audio-changed` and its result fields, not a second flag). The constants are
  `probe.AUDIO_REL_DB` and `probe.AUDIO_LEVEL_DB`; a source that needs another floor is a reason to
  add the flag, with its measurements.
- **Remaining in #442:** phase 3 shipped next (`--expect-removed`, below); phase 4 (`render.py`
  deriving the declaration from two project files) is not started.

## After 4.12.0 — a cut checked against the reference with its spans taken out: `--expect-removed` (#442 phase 3)

- **Declared, never detected.** `--expect-removed START-END` names a span of the reference's time
  that the edit cut out; the tool takes it out of the reference and pairs what is left as phases 1
  and 2 do. It does not look for where the two files line up: an alignment search would find a
  pairing for a wrong cut too, and the row exists to say the edit did what was asked. Code:
  `check.change_scope_row()`, `check.audio_change_row()`, the `removed` argument of
  `_common.probe.change_tiles()` and `audio_change_windows()`. Test:
  `test_check_expect_removed_pairs_a_cut_with_the_reference_minus_its_spans`.
- **The reference's time for what was removed, this file's time for what changed.** A removed span
  is what the edit instruction said ("cut 30-35 of the original"); a changed span is where a caller
  looks in the result. Converting either would make the caller do the arithmetic the flag saves.
- **A frame is removed when its own time is in the span, start included, end not.** `cut.py
  --remove 1-2` at 25 fps drops frames 25-49 and keeps frame 50 (2.00 s), so the same span
  spelled the same way takes out the same frames. The sound is cut at the same instants after
  resampling to 48 kHz and the parts are joined before the subtraction.
- **A mismatch is a FAIL, of one of two kinds.** When the frame counts (or lengths, beyond one
  0.1 s window) still disagree, the row is "not compared" and says how many frames or seconds were
  left, so a caller sees which span is off. When they agree but a different part was cut, the
  frames after the first join differ from the reference, and that is an undeclared change at its
  own time.
- **Not for stream-copy cuts of AAC sound.** A copy cut lands on packets: in the measurement
  (`cut.py --remove 3-5` on 10 s of 25 fps H.264 and pink noise in AAC, FFmpeg 6.1.1) the picture
  matched, but the sound came out one packet (21 ms) late, and on noise-like sound every window
  then reads as changed. That is a true difference of the file, so it is reported, and the
  reference says to check the sound of a `cut.py --accurate` cut.
- **No new option beyond the flag** (the feature freeze; the owner approved #442 as an exception on
  2026-11-26): no tolerance for a join, and the floors are phases 1 and 2's.
- **Remaining in #442:** phase 4 (`render.py` deriving the declaration from two project files), the
  floor survey and `--change-grid`.

## After 4.16.0 — the change scope read from two render.py projects: `--compare-project` (#442 phase 4)

- **The declaration comes from the edit, and the check is check.py's.** `render.py NEW.json
  --compare-project OLD.json` maps each key in which the two projects differ to
  `--expect-changed`, `--expect-audio-changed` and `--expect-removed` values and runs `check.py
  --compare` against OLD's own output after the last stage. Phases 1 to 3 measure; this phase only
  decides what the caller would otherwise have typed, from the project rather than from the
  agent's account of what it did. Nothing new is measured, so the floors, the tile grid and the
  "not compared is FAIL" rule are phase 1's to 3's. Code: `render.derive_scope()`,
  `render.compare_plan()`. Tests:
  `test_the_declaration_comes_from_the_project_diff_and_is_checked`,
  `test_whole_file_settings_and_layers_on_their_own_clock_are_declared_whole`,
  `test_what_no_span_states_is_refused_before_the_first_stage`.
- **What no span states is refused, before the first stage.** A clip added, removed or re-timed
  other than a later `in` on the first clip or an earlier `out` on the last, and any change to
  `transition`, `silence`, `fit`, `frame`, `audiogram` or `snap`, moves frames by an amount only
  the render knows (a crossfade's offset, a silence cut's measurement, a beat). Declaring a guess
  would pass or fail on the guess. So the run is refused (`project_diff_not_derivable`, one reason
  per difference), under `--dry-run` too, and the caller renders without the flag. A refusal costs
  no encode, and "not compared" was already a FAIL in check.py.
- **A whole-file setting is the whole stream, not "not derivable".** `audio` and `loudness` change
  every sample a level is applied to, `brand` and `template` every frame a style reaches, `export`
  both: the span is the whole file (`0` to the previous render's length), which is true and still
  holds the other stream to "unchanged". The same for the sound under a trim when an `audio`
  block, a `loudness` stage or a normalising export is present: a bed starts at the new start and
  a measured level is measured over a different file.
- **A layer or cue is its own window, old and new.** An overlay or graphic entry (by index) whose
  keys other than `start`/`end` differ, or whose window differs, declares both windows; a cue
  (start, end, text) in one file and not the other declares itself. Caption times are read as
  caption.py reads them (auto-timed lines 3 s apart, `offset`, at most `min_duration`); an ASS file
  or inline text cannot be timed without the stage, so it is the whole picture. Files are compared
  by `batch.file_key()` (a file replaced under its name is a difference).
- **Under a trim, a layer that moved with the head is unchanged only when it has no clock of its
  own.** After a head trim of D seconds an entry at `start - D` with the same keys is the same
  picture over the same frames, unless it is a video layer (its frames run from its start), a
  graphic with no end (a progress bar fills to the clip's end), a fading whole-clip overlay, or it
  started before the cut (its animation is part way through). Those are declared.
- **Windows are closed at both ends, as the stages draw them.** `"end": 2` draws on the frame at
  2.000 s, and `--expect-removed 0-2` keeps that frame, so a 2 s head trim under an overlay at 1-2 s
  declares `0.000-0.000`: the new first frame had the overlay and has it no longer. Found by the
  first test, which FAILed that frame before the end was kept.
- **Only the two scope rows decide.** check.py is run without a platform, so its format and
  judgement rows describe the file against youtube's spec; they are kept in `compare_project.check`
  but `ok` is the `change_scope` and `audio_change_scope` rows. `ok: false` fails the render
  (`kind: verification`, the file kept), as a failed `"check"` stage does.
- **No new option beyond the flag** (the freeze; the owner's decision of 2026-11-27 makes #442's
  phases freeze exceptions): `--compare-project` and the `compare_project` result field. A whole
  clip removed from a cut list, the floor survey and `--change-grid` remain open in #442.

## After 4.13.0 — dropped and repeated frames in `check.py --content` (#574)

- **Held to the file's own median step, not its stated rate.** A file with dropped frames states
  an average rate that the gap has already lowered: an MP4 of 100 frames at 25 fps with 5 dropped
  says `avg_frame_rate` 95/4, and `probe` then suspects a variable rate. Grading only constant-rate
  files would skip exactly the files the row is for. The median step is the same 40 ms in both.
  Code: `check.frame_timing_row()`. Test:
  `test_check_content_frame_timing_finds_dropped_and_repeated_frames_574`.
- **A gap is a WARN, a repeated time a FAIL.** A step over 1.5 median steps is round(step /
  median) - 1 missing frames. A phone lowers its rate in low light on purpose and that reads the
  same, so a gap never fails a delivery template's check. Two frames at one time are never right.
- **From packets, no decode.** `presentation_times()` (the times `--expect-changed` uses) is one
  ffprobe pass over the packets, so the row costs no decode of the picture.
- **`batch.py`'s per-item table is not changed here.** #574 also asked for the row there; this
  change adds it to `check.py` only.

## After 4.14.0 — an FFmpeg the test suite does not run is said, not refused (#556)

- **Whole majors, 6 to 9.** `runner.TESTED_FFMPEG_MAJORS` is the range of majors CI installs (Ubuntu
  apt 6.1, Debian 7.1, Homebrew 8.x, gyan.dev 9.0). Exact minors would warn on 8.0.2 against CI's
  8.0.1, which the suite protects no less; the defects seen on one version so far were one major's
  behaviour. A test reads the versions out of `.github/workflows/ci.yml` so the two cannot drift.
  Test: `test_a_build_outside_the_tested_majors_is_said_once_and_the_run_goes_on_556`.
- **A warning, once per run, at the first ffmpeg/ffprobe lookup.** `runner.require_tool()` already
  reads the version there for the 6.1 floor; `_report_untested_build()` adds
  `ffmpeg_version_untested` {version, build, tested} the first time and not again. Nothing is
  refused: the build works as well as it did, the result only says the suite has not seen it.
- **A git or vendor build is its own case (`build: git`).** Its libavutil major names the FFmpeg
  major but not the release, so it is neither "tested" nor "untested"; it is reported as a build
  the suite cannot be matched to. An unreadable version is `build: unknown`.
- **doctor says the same** (`ffmpeg_tested`, and a warning line on stderr), from the same
  `runner.tested_build()`.
- **SKILL.md is not changed.** It is at its byte budget, and the warning reaches a caller in every
  result; README names the doctor field.

## After 4.14.0 — a timed zoom on video (#647)

- **Options on `fit.py`, not a new tool.** The project is reducing its tool count (#633, #683),
  and `fit.py` already shapes the delivered frame (reframe, rotate, fades) and has the anchor a
  zoom needs. The flags take `insert.py`'s words (`--zoom in|out`, `--zoom-amount`, default 1.3)
  plus `--zoom-start` and `--zoom-duration`; `--crop-x`/`--crop-y` are the anchor, with the
  meaning they have for a crop (0 keeps the left/top edge, 0.5 the centre), and with `--fit crop`
  the one anchor places both. Code: `fit.main()`. Test:
  `FitZoomTests.test_fit_zoom_out_moves_toward_the_anchor_647`.
- **A per-frame `scale` and a `crop` back, not `zoompan`.** Measured on a 6 s 30 fps clip of
  180 frames (FFmpeg 6.1.1): `zoompan` with `d=1` wrote the 180 frames at its default 25 fps, a
  7.2 s picture, and with `d=125` each input frame became 125 (stopped at 20 s, 500 frames for 4
  of the source's); it makes its own frames and timestamps.
  `scale=eval=frame:flags=lanczos` to the zoomed size and `crop` to the frame wrote 180 frames at
  30 fps in 6.0 s, each at the source's timestamp. `crop` reads `in_w` once, from the first
  frame, so the offsets are written as the same expression of `t` the scale uses; the zoomed
  sides grow in steps of 4 px and the offset is kept even (4:2:0), so a centred move stays
  centred. Code: `fit.zoom_filters()`. Test:
  `FitZoomTests.test_fit_zoom_pushes_in_over_its_window_and_keeps_every_frame_647`.
- **Linear, the start zoom before the move and the end zoom held after it**, in output seconds
  (after a `--method trim` the graph's clock is offset by the output-side seek, which the
  expression subtracts). No easing: the issue did not need one. It is drawn on the delivered
  frame, after the reframe and before the fades; with no reframe a non-square-pixel source is
  made square first, as for every tool that scales. Test:
  `FitZoomTests.test_fit_zoom_after_a_trim_is_not_measured_against_the_source_647`.
- **The zoom adds no detail.** The zoomed frame is the delivered frame upscaled once with
  lanczos; scaling up further first (what `insert.py` does for `zoompan`, which samples whole
  pixels) adds no information to a frame of video. Detail at 1.5x needs a source with 1.5x the
  delivered frame's pixels, reframed by another run.
- **`zoom.check` is measured, or says it is not.** It compares the output's packet times
  (`presentation_times()`) with the source's: count, timestamps within half a frame, length
  within a frame, and rate. When the run also trims, retimes, conforms a variable rate or takes
  `--fps`, the source's frames are not the output's, and the check is `measured: false` with the
  reason, never a pass. Code: `fit.check_zoom()`.
- **Refused as kind input:** `--zoom-amount` of 1 or less, or one that scales the frame past
  16384 px on a side (the whole zoomed frame is scaled), a start at or past the output's end,
  a move that ends past it (half a frame of slack), a zero duration, `--zoom-*` without
  `--zoom`, and `--zoom` on a still (`insert.py --zoom` animates one). Test:
  `FitZoomTests.test_fit_zoom_refuses_a_move_it_cannot_make_647`.

## After 4.14.0 — a protocol allow-list on every input and FFMPEG_SKILL_ROOTS (#572)

- **Every input of every ffmpeg and ffprobe command carries `-protocol_whitelist file`.** It is
  a second guard behind the URL and playlist refusals (`_refuse_url_media()`,
  `_refuse_playlist()`, above): those decide by the name and the first bytes the skill can see,
  and a demuxer can still find a name inside a file. The list is added where the input names are
  already guarded, `runner.guard_input_names()` (which `run()`, `run_analysis()` and the frame
  readers apply), and `runner.guard_input_protocols()` is applied directly by the short probes
  that start their own process (`runner._ffprobe()`, the two stream checks inside `runner`,
  `_review.py`); `pacing.py` no longer passes its own. It goes first among that input's own
  options (after the leading `-hide_banner`/`-loglevel`/`-nostdin`/`-y`), so an option such as
  `-ss`, `-f wav` or `-c:v libvpx-vp9` stays right before its `-i`. `file` alone is what the
  skill's own commands need, measured: the whole suite (`tests/run_parallel.py`, 2021 tests:
  concat lists, image sequences, `-f lavfi` inputs, two-pass and multi-part cuts) ran with it,
  no ffmpeg reported "not on whitelist", and the only failures were tests that pinned an argv
  without it. `-f lavfi` takes it
  and ignores it; a concat list's entries and an image sequence's frames are opened through the
  input's own list. What it changes was measured on FFmpeg 6.1.1: a demuxer opened from a local
  file already inherits `file,crypto,data`, so the allow-list takes away `data:` and `crypto:`
  (an `-f concat` list with a `data:` entry is read without it and refused with it), and keeps the
  network protocols out whatever a later FFmpeg's default is. It does not stop a demuxer from
  reading another *local* file; that is what the playlist refusal is for. Not built here: the
  AVI/GAB2 case named in #572 (a playlist inside an AVI subtitle stream; FFmpeg's own avidec
  limits GAB2 to SRT and ASS, which was not measured), and an HLS playlist behind an ID3 tag
  (6.1 already refuses to probe HLS under a name that is not `.m3u8`: "Not detecting m3u8/hls
  with non standard extension"). Tests: `test_every_executed_ffmpeg_and_ffprobe_input_carries_the_protocol_whitelist`
  (stand-ins for ffmpeg and ffprobe on PATH log each process a tool starts),
  `test_a_file_a_demuxer_opens_from_inside_a_local_input_is_kept_to_the_file_protocol`.
- **`FFMPEG_SKILL_ROOTS` bounds every input and output to named directories, and is off by
  default.** Unset, nothing changes. Set (absolute directories, `os.pathsep`-separated), a path
  that does not resolve under one of them after `os.path.realpath()` is refused, `kind: input`,
  `error.reason: path_outside_roots`, details `{path, resolved, roots, ignored}`, before ffmpeg
  runs, dry runs included. An entry that is not absolute allows nothing and is listed in
  `ignored`, so a mistake narrows what is allowed instead of widening it. One check,
  `runner.refuse_outside_roots()`, is called where the path guards already are: every input and
  the output of an ffmpeg/ffprobe command (`_refuse_url_media()`), every output a tool writes
  itself (`_check_output_path()`, `refuse_existing_outputs()`, so side files, plans and
  `place_output()` deliveries too), every caller file read as text or JSON (`read_text_or_die()`,
  `read_json()`: projects, recipes, brands, subtitles, word lists), every concat-list entry
  (`decision.concat_list_line()`), `color.py --lut`, and the directories and files an
  orchestrator writes itself (`render.py --work`, `--cache`, `--audit-log`; `batch.py`'s
  `output_dir` and `--work`). Children started by `render.py`,
  `batch.py` and `verify.py` inherit the variable and check their own paths. **The system temp
  directory is always allowed**: the tools write their intermediates there and hand them to
  child tools, which cannot tell those from a caller's paths; a caller's file in the temp
  directory is therefore allowed too. Reading the skill's own `templates/` is allowed; writing
  there is not. `verify.py` runs its steps as tools, so a step refused this way is reported as
  that step's failure (`kind: verification`), as any failed step is. A font (`--font-file`, `--fonts-dir`, or one fontconfig finds) is not
  checked, because it is usually a system file outside any media folder. A symlink swapped after
  the check is outside what one check can close. Tests:
  `test_ffmpeg_skill_roots_keeps_every_input_and_output_under_the_named_directories` (every tool
  in `tests/sweep.py`'s table, plus `join`, `render` (an output and a `--work` outside), `batch` (an `output_dir` outside), `sequence` and a `--plan`).

## After 4.17.0 — join.py joins without a crossfade by default (#681)

- **`join.py`'s default is `--transition none`: "join these" is the clips' summed length.** It was
  `--transition fade --duration 0.5`, so a request to join, stitch or put one clip after another
  came out 0.5 s shorter per boundary with the clips blended across each cut, and a caller that
  read `expected_duration` read the shortened length back as what was asked. In the 24-request
  benchmark behind #681 one small model reported `join_mixed` done on a short file for this reason
  (one run: a pointer, not a rate). A crossfade is a creative choice the caller names
  (`--transition fade`, `dissolve`, `fadeblack`, ...), as the skill's boundary says it should be;
  the default no longer makes it for them.
- **It changes what an existing call writes, and that was decided, not slipped in.** The issue
  offered keeping the default and splitting the routing (no behaviour change); the owner chose
  the change on 2026-11-27. The changelog says it under `### Changed` with the way back
  (`--transition fade`), and `docs/contract.md`'s 4.x promise names it as the one owner's exception
  to "behaviour changes only to fix a defect or track an FFmpeg change".
- **`--duration` with no transition is refused, not ignored.** Its default is no longer 0.5 but
  unset (0.5 s when a transition is named). Without `--transition` it used to be the crossfade's
  length, so a caller that wrote `join.py a b --duration 1` meant a fade; after the change it would
  have joined end to end with `verified: true`. With `--transition none` it was already ignored.
  Both are a `kind: input` refusal whose hint names `--transition fade`.
- **Callers inside the repository keep their output.** `render.py` reads its project's
  `transition` (a 0.5 s fade unless the project says otherwise) and always
  passed `--transition` to join.py by name; it now passes `--duration` only with a transition. The
  timeline export (`_common/timeline.py`) reads the same project default. Every demo
  (`demos/build.py`, `demos/showcase.py`, `demos/pages_videos.py`) already names its transition.
- Code: `join.main()` (the two `add_argument` calls and the refusal after `apply_common`),
  `render.py`'s join stage. Test: `test_join_default_is_end_to_end_and_a_crossfade_is_asked_for`
  (tests/test_editing.py): two clips of 2 s and 3 s joined with no flag are 5 s, `expected_duration`
  5.0 and `transition_frames` 0; `--transition fade` is 4.5 s; `--duration` alone and with
  `--transition none` are refused.

## After 3.3.0 — non-finite numbers are refused in one place

- **`add_common()` registers `finite_float` for every `type=float`; `parse_time()` refuses a
  non-finite time.** An outside reviewer reported a `nan` or `inf` accepted by one flag at a time on
  nine PRs, and each was fixed where it was found. Run as a class (`nan` and `inf` on every float
  flag of the 25 single-input tools, 232 runs), all 232 were accepted at parse time: argparse's
  `float` reads them. A per-flag check cannot keep up with new flags; argparse looks a `type=` up
  in a per-parser registry at parse time, so one `ap.register("type", float, finite_float)` covers
  the flags a tool added before and after the call. With `--json` the refusal is a failure document
  (`kind: input`), as it was for the flags that checked themselves (`export.py --max-mb nan`);
  without it, argparse's usage error (exit 2), like any other value argparse cannot read. Times are `str` flags read by `parse_time()`, so
  that is the second place, and its refusal is `kind: input` through `time_arg()`. A number inside
  another string was probed in one place only: `speedramp.py --segment 0-1:FACTOR` is range-checked
  by its own parser, which a `nan` already failed; the others were not swept. Code: `_common.runner.finite_float`, `_common.decision.parse_time`. Test:
  `test_no_numeric_flag_of_any_tool_takes_nan_or_inf`, which walks the contract, so a new tool or
  flag is covered without being listed.

## After 3.4.3 — the MCP Registry entry is published by the release, not by hand

- **`release.yml` publishes `server.json` to the MCP Registry after the npm publish.** The entry
  names the npm package, so it can exist only once npm has the version, and the registry refuses
  a version it already lists. The steps therefore ask both registries on every run and publish
  when npm has the version and the registry does not: they do not depend on "was a tag created
  in this run", which is what lets a re-run finish a failed publish. The re-run checks out the tip of `main`, so
  it lists the version that is current then; a failed version that `main` has since moved past is
  not listed, and the registry's newest entry is the one clients read. The registry is asked for
  the exact name and version (`/v0/servers/{name}/versions/{version}`: 200 or 404), not through
  its paginated list, where a version on a later page would read as absent. A registry that
  cannot be asked, or any other status, stops the step, as does any `npm view` failure; neither is
  read as "not listed".
  A version npm answers E404 for also fails the step: by then it is tagged, so it is a release
  that never reached npm, which a re-run would otherwise pass over in silence. Authentication is
  GitHub's OIDC token for this repository, which the registry accepts for a name under
  `io.github.kajisho5/`, so no secret is stored. `mcp-publisher` is a pinned release whose
  Sigstore bundle is verified before the binary runs, as the registry's GitHub Actions guide
  says to; `releases/latest` is not used. The three steps may fail without stopping the job and
  a last step turns it red, the same shape as the plugin branch: a missing registry entry must
  not undo a release. The first run was the merge of the PR that added the steps (#445): it listed 3.4.3, a
  version released before they existed. Test: `test_mcp_registry_manifest_tracks_the_package_version`.

## After 3.6.0 — a fold-down, a tone map and an overlay keep the source's levels and depth

- **`audio.py --downmix` is quieter than its input, by design.** It folds 5.1/7.1 with the
  ITU-R BS.775 weights (centre and every surround at 0.707, LFE dropped) and pan's `<` scales
  each side so its gains sum to 1 over the channels the input has: a front channel alone comes out
  7.7 dB lower on 5.1, 9.9 dB on 7.1, and in-phase channels at full level cannot clip. Through
  3.6.0 pan's `=` summed 2.7× per side (3.2× on 7.1) with the LFE at 0.5, so a loud 5.1 clipped
  (flat factor 20+) while the run said verified. A limiter instead of the scale would change the
  programme's dynamics, and the loudness is `loudness.py`'s job. `--stereo`/`--mono` on more than
  two channels already went through swresample, which normalises the same way (measured on 6.1:
  s16, f32 and AAC sources fold in-phase -6 dBFS channels to -6 dBFS). Code:
  `audio.DOWNMIX_PAN`. Tests: `DownmixLevelTests`.
- **`--to-sdr` linearises at 100 nits per unit and gives `tonemap` the source peak; `--peak` is a
  PQ setting.** FFmpeg's `tonemap` reads linear 1.0 as 100 nits (SDR white) and takes `peak` in
  those units, so the zscale before it uses `npl=100` and the filter gets `peak=--peak/100`: a PQ
  pixel at `--peak` nits and HLG at 100 % land on Y 235. Through 3.6.0 the zscale used
  `npl=--peak`, so a 1000-nit pixel arrived as 1.0 (100 nits to the filter): nothing reached white
  (PQ 1000 nits and HLG 100 % at Y 151, HLG reference white at 91), and raising `--peak` to a
  brighter master's darkened everything. zimg decodes HLG for a 1000-nit display, so an HLG
  picture always peaks at 1000 nits there and `--peak` is not applied to it. `look.py` shows an HDR
  source through the same chain at `--to-sdr`'s defaults (hable, 1000 nits), and a BT.2020 SDR one
  through the gamut conversion only, so the sheet shows what the conversion would give; with
  `--compare`, each picture by its own tags (a BT.709 SDR one gets none). Code:
  `_common/color.py` (`hdr_to_sdr_chain`), `look.display_conversion`. Test:
  `test_to_sdr_takes_the_source_peak_to_sdr_white`,
  `test_look_shows_an_hdr_sheet_at_the_to_sdr_levels`,
  `test_look_compare_converts_each_input_by_its_own_tags`.
- **An overlay onto a picture deeper than 8 bits, on a line that keeps more than 8 bits, runs at
  10 bits.** overlay's default format is 8-bit `yuv420`, `format=auto` picks an 8-bit one as soon
  as a layer is 8-bit, and `drawbox` is 8-bit only on 6.1: through 3.6.0 a cutaway, a redaction,
  a graphics layer or box, an emoji and a PiP took a 10-bit HDR or ProRes picture to 8 bits before
  the 10-bit encoder, and `overlay --image`'s RGBA logo took it through 8-bit RGB (Y 402 / Cb 602
  / Cr 422 came out 400 / 603 / 423, through RGB 399 / 608 / 418). `overlay_format()` names
  `yuv420p10` (`yuv422p10`/`yuv444p10` for those sources) for such a picture, an 8-bit layer is
  widened to meet it (bit depth only, no matrix), and graphics.py draws its boxes as layers there.
  Not changed: an 8-bit main, an SDR H.264 line (its output is 8-bit; a 10-bit SDR source is
  reduced at the encoder as before), the alpha line (its tool picks the format), and the colour of
  an RGB layer on an HDR line, which is still FFmpeg's own conversion ("Not converted ... an HDR
  line" above). `overlay --video --opacity` scales the layer's alpha with `lut` in YUV: the RGB-only
  `colorchannelmixer` it used made FFmpeg composite the whole main picture in RGB, which came back
  BT.601 under the BT.709 tag (#333's defect, on the video path; C03028 read 188/42/35 at opacity 1
  and 199/55/32 at 0.999). Code: `_common/decision.py` (`overlay_format`), `broll`, `redact`,
  `graphics`, `overlay`, `caption`'s emoji. Tests: `test_an_overlay_onto_a_10_bit_main_keeps_its_low_bits`,
  `test_a_pip_with_opacity_leaves_the_main_picture_alone`.

## After 3.6.0 — MCP annotations and argument values (audit A9, A10)

- **Over MCP, `probe`, `check` and `cropdetect` refuse `plan`; the property stays listed.** They
  are annotated `readOnlyHint`, and a client may run a read-only tool without asking; `--plan FILE`
  was the one file they could still write, and with `--overwrite` it replaced any existing file.
  The CLI keeps both flags (every tool gets `--plan`, above). The MCP schema keeps both names,
  because the 3.x promise removes no `inputSchema` property (`mcp_tools.json` pins it), and says in
  their descriptions that `plan` is refused and `overwrite` has no effect
  (`_contract.MCP_READ_ONLY_REFUSED`). The server runs these three with
  `FFMPEG_SKILL_READ_ONLY=1`, which refuses `--plan` after argparse (`read_only_plan_refused`),
  so a raw `argv` cannot write one under any spelling either. Every other tool is
  `destructiveHint: true`: its `overwrite` replaces an existing file, which MCP does not count as
  additive. Code: `_contract.mcp_annotations()`, `_common.apply_common()`. Tests:
  `test_mcp_annotations_match_what_the_schema_lets_a_call_write`,
  `test_mcp_read_only_tools_write_no_plan_in_any_spelling`.
- **A value that starts with `-` is passed as `--flag=value`; others keep `--flag value`.**
  argparse reads a separate token that starts with `-` as an option, so `{"text": "-50%"}` was
  refused and an overlay in a project could not start with a minus. Only those values change
  form, so a call without one records the same argv as before (a plan's `argv`, a `--cache` key);
  a render stage with a negative number (`loudness.lufs`, `audio.gain`) gets a new cache key once.
  Positionals that start with `-` follow `--`, after every option. The joined form needs a long
  flag, so `output` and `loudness.lufs` use `--output` / `--lufs` there. A raw `argv` is passed
  as given: its caller chose the tokens. Code: `_common.option_args()`, `mcp/server.build_argv()`,
  render.py's stage commands. Tests: `test_mcp_value_starting_with_a_dash_is_a_value_for_every_tool`,
  `test_dash_leading_text_over_mcp_and_in_a_render_project`.

## After 3.6.3 — a tagged version npm never got is finished by dispatch, on its tag (#448)

- **`release.yml`'s `recover` job refuses a run whose commit is not the tag's.** It is dispatched
  with `--ref vX.Y.Z` and checks out `refs/tags/vX.Y.Z`; dispatched on `main` it publishes only
  while `main`'s tip is still the tagged commit. npm's provenance attestation names the run's
  commit (`GITHUB_SHA`) as the package's source, so a package built from the tag in a run on
  another commit would carry an attestation for a commit it was not built from. The cost is that
  a tag cut before the job existed (every tag up to v3.6.3) has no dispatch trigger at its own
  commit and cannot be recovered by CI. The job lives in `release.yml`, not a workflow file of its
  own, so it shares the `release` concurrency group and the workflow filename an npm trusted
  publisher would name; the publish authenticates as the `release` job's does (npm trusted
  publishing, with `--provenance`).
- **A recovered version below one npm has is published as `backport`; the plugin branch takes it
  only when the branch's tip is older, and the MCP Registry only when it goes out as `latest`.**
  `latest` is what `npx ffmpeg-skill` installs, so it never moves back; the plugin branch only
  moves forward and hosts read its tip; the registry's newest entry is the one clients read. A second dispatch stops at "npm already has
  it", so a plugin branch or registry step that failed during a recovery is finished by hand, as
  the job's last steps say. Code: `.github/scripts/recover_release.py`. Test:
  `test_release_recovery_publishes_only_a_tagged_version_npm_lacks`.

## After 3.7.0 — a platform's upload limits are guidance (#485)

- **`check.py --platform` WARNs, never FAILs, on a length or file size over the platform table's
  limit, and marks those rows `basis: guidance`.** How long and how large an upload may be changes
  often, differs by account, and is owned by whoever uploads (publish-skill reads each platform's
  current documentation); `scripts/_platforms.py`'s numbers are the table's as of
  `UPLOAD_LIMITS_AS_OF` and are known to differ from the platforms' (X 140 s / 512 MiB against
  1200 s / 8 GB, Reels 90 s against 900 s). A FAIL made `check.py` exit 1 on a file its platform
  takes. The row stays, with the measured value and the table's limit, and its `reason` says the
  limit is the table's as of that date and that the uploader checks the current one; it is not
  counted in `failed`. A length or size that could not be measured against a table limit is WARN
  `could not measure` (3.6.7 made the length a FAIL): still never a PASS. The encoding rows (codec,
  aspect, resolution, fps, pixel format, colour, loudness, true peak) are what this tool writes and
  measures, and stay requirements. `basis` is a second field rather than a third `kind`: `kind` says
  what a fix costs (`duration` stays `judgement`, cutting loses content), `basis` says whose limit
  it is, and one row is both. Code: `check.main()` (`guidance`), `_platforms.upload_limit_note()`.
  Test: `test_check_a_platforms_length_and_size_limits_are_guidance`.
- **A limit the caller states is the caller's requirement and still FAILs.** `--max-duration` and
  `--max-mb`, on any platform including `custom`, are `basis: requirement`: the caller asked for
  that number, as with `--levels`. Without a named platform the `duration` row is WARN as every
  judgement row is (1.8.0); that rule is unchanged. Same test.
- **`export.py` still trims to the table's maximum, and its `duration` step still fails when the
  written file is over it.** The trim is the preset's documented behaviour with `--allow-long` as
  the way out, and the step verifies that trim, not the platform's rule; changing what a preset
  cuts is a larger decision than the label on a check row. The `notes` line now says the limit is
  the table's as of its date. The numbers themselves are not edited here (#464 A116, Reels 90 s):
  the uploader's table is the current one, and a second copy kept current here would drift again.

## After 3.8.0 — a length that is not stated, and sound trimmed to the sample (#491, #493)

- **A tool that computes with the input's length refuses an input that states none.** A Matroska
  written to a pipe has no duration in its container or its streams, and `probe()` reports
  `duration: null`. `meta.get("duration") or 0.0` read that as a clip 0 s long: `reverse.py`,
  `grid.py` and `broll.py` ended in a traceback, `fit.py` refused a "speed factor 0.00x",
  `freeze.py` and `speedramp.py` quoted a clip of `0..0.000`, `join.py` joined the clip as 0.04 s
  with `verified: true`, and `fit.py --method trim`, `scenes.py` and `metadata.py --auto-chapters`
  completed on a length of 0. `input_length()` is where these tools read the length now: `null`
  is refused as `kind: input`, the message says the length could not be read and the hint names
  the remux (`export.py --preset copy`), which writes a container that states it. The tool does
  not measure the length itself: that is a full read of the file per tool, and the remux does it
  once for every later step. A dry run's pending input (the probe stub), a stated 0 and a still
  picture (an image demuxer states no length) pass as before; `fit.py --dry-run` does not refuse
  either, because `render.py` plans a clip's speed stage on the source in place of a cut that
  does not exist yet (A97). A tool that only uses the length when a flag needs it refuses only then: `fit.py`
  without `--duration`, `graphics.py` with `--end`, `look.py --at`, `metadata.py` without
  chapters, `export.py` without `--max-mb` and `reverse.py --no-audio` run on the file as it is;
  `cut.py` treats an unknown total as no upper bound, and `loudness.py` and `check.py` report the
  length as not measured (2.20, A113). Code: `emit.input_length()`, `decision.av_clip_length()`.
  Test: `test_an_unread_length_is_refused_by_every_tool_that_computes_with_it`.
- **grid.py, broll.py and multicam.py end their sound to the sample, with audio.py's conform.**
  They ended it with `atrim=duration={:.3f}` / `atrim=0:{:.3f}` and the output's `-t {:.3f}`, as
  `audio.py` did before #478: a length of 59244 samples at 48 kHz was written as 59232.
  `decision.conform_to_length(length, rate)` is the one filter now (`aformat` pinning the rate,
  `apad=whole_len=N,atrim=end_sample=N`, then `atrim=end=length + half a sample` so sound that
  starts late still ends with the picture), and `audio.py` emits the same string it did. The
  sound is padded with silence as well as trimmed, so in `grid.py` every `--audio-from` track
  goes through it (the longer clip's sound was cut by `-t` alone), and a `broll.py` mix or a
  `multicam.py` track that ends early is as long as the picture. The output's `-t` sits half a
  sample past the last one (`conform_output_t`): at `{:.3f}` it would cut the sound back, and a
  frame is far longer than the difference. A dry run's pending input has no rate or length to
  count in and keeps the old filter. The count is of the track's samples: an MP4 edit list is in
  1/1000 s, so the stream's *stated* duration stays a whole millisecond, and the test reads the
  packets with the edit list ignored. Code: `decision.conform_filter()`,
  `decision.conform_to_length()`, `decision.conform_output_t()`. Test:
  `test_grid_broll_and_multicam_end_their_sound_to_the_sample`.

## After 3.8.1 — a length or a silence between two milliseconds (the siblings of #493)

- **A tool whose output ends on `-t` writes the millisecond unless it names another sample
  count.** `overlay.py --image/--video`, `waveform.py`, `loop.py --duration` and `sync.py
  --replace-audio` have no filter that ends the sound: the output's `-t` does, and it was
  `{:.3f}`. 59244 samples at 48 kHz (1.23425 s) were written as 59232. `length_output_t(length,
  rate)` keeps the millisecond text when it cuts nothing off the track at that rate and writes
  the length to the microsecond when it does; FFmpeg takes `-t` in microseconds and rounds it to
  the nearest sample. Where the sound runs on past the length (`sync.py`'s endless `apad`,
  `loop.py`'s next repeat) a millisecond that rounds up is too long as well (59280 for a
  reference of 59261), so there the microsecond is written whenever the two counts differ
  (`runs_on=True`); in `overlay.py` and `waveform.py` a `-t` past the end of the sound cuts
  nothing and stays. The rate is the kept track's (`--audio-stream`), in `sync.py` the second
  file's. No sound, or a dry run's pending input, has no rate: the millisecond stays.
- **That `-t` has no half sample of slack.** `conform_output_t()` adds one beside
  `conform_to_length()`, whose tools end their picture in the graph. Here the same `-t` ends the
  picture, and with the slack a layer's frame that starts exactly at the main input's end (31
  NTSC frames under a longer layer on the same grid) came through on a 1/60000 and a 1/90000
  time base: 32 frames for 31 (FFmpeg 6.1.1; on 1/30000 the slack rounds away). At the
  microsecond the frame stays out. What does change: a frame that starts in the last half
  millisecond before the stated end, which a `-t` rounded down left out and one rounded up always
  let in, is written. `overlay.py --video` over a main input whose sound outlasts its last frame
  by 8 microseconds writes the layer's next frame, as it already did when the sound outlasted it
  by a millisecond.
- **A silence that is not a whole millisecond is counted in samples.** `pad.py --start/--end`
  and `freeze.py --hold` (at the clip's end and at its first frame) wrote `adelay=<ms>` and
  `apad=pad_dur={:.3f}`: 0.23425 s of silence was 11232 samples for 11244. `silence_filter(rate,
  lead, tail)` writes `aformat=sample_rates=R,adelay=NS:all=1,apad=pad_len=N` when an amount is
  between two milliseconds (the `aformat` pins the rate the count is in, as in
  `conform_filter()`; a part of 0 is left out), and the old text when both are whole
  milliseconds, so those commands are the ones they were. One exception, a defect of its own: the
  millisecond was `int(seconds * 1000)`, which cuts 1.001 to 1000 (741 of the whole-millisecond
  values up to 100 s), and is `round()` now. `freeze.py --at T` in the middle of a clip already
  pads by the held frames' length to the microsecond and is unchanged. After 3.8.11 the silence
  *ahead* of a clip (`pad.py --start`, `freeze.py --at 0`) is the length of the frames `tpad` puts
  ahead of its picture, not the amount asked ("After 3.8.11").
- **The picture's `tpad` keeps its millisecond.** `tpad=start_duration/stop_duration={:.3f}`
  becomes a whole number of frames, so the text only matters when the amount is within half a
  millisecond of a half-frame boundary (`--end 0.0504` at 29.97 fps: 1 frame from "0.050", 2
  from the amount), where both counts are half a frame from what was asked. Not changed.
  Code: `decision.length_output_t()`, `decision.silence_filter()`. Test:
  `test_a_length_or_a_silence_between_two_milliseconds_is_written_to_the_sample`.

## After 3.8.3 — the millisecond in fit.py, broll.py and sync.py, and where it changes nothing (follow-ups of #470)

- **`fit.py --method trim` ends its sound on the output's `-t`, written to the sample.** It was
  `-t {:.3f}`: `--duration 1.23425` on a 48 kHz source that runs on wrote 59232 samples for 59244,
  `--duration 1.2346` wrote 59280 for 59261, and `--duration 1.2343` at 44.1 kHz 54419 for 54433.
  It is `length_output_t(target, rate, runs_on=True)` now, the rate the kept track's
  (`--audio-stream`). `--method speed` takes the same text only when the change is too small to
  retime (a factor within 1e-4 of 1, where no `atempo` is added and the source's sound runs on:
  3 s to `--duration 2.9999` wrote 144000 for 143995). Not covered: a retimed track keeps
  `-t {:.3f}`. Its sound ended 13 to 62 ms before the target in every case measured (58368
  samples for a target of 59244, 3 s to 1.23425 s; FFmpeg 6.1.1), so the millisecond cuts nothing
  there; that shortfall is `atempo`'s and is not addressed here, and `render.py` hands a speed
  stage's length to `fit.py` as `{:.3f}` on that path. A whole millisecond, a source without
  sound and a dry run's pending input write the command they did. After 3.8.11 a retimed track is
  conformed to the target's samples ("After 3.8.11").
- **The same `-t` bounds fit.py's picture.** With sound, a trim to 37 frames of a 30000/1001
  source (`--duration 1.2345666`) wrote 38 under `-t 1.235` and writes 37 under `-t 1.234567`.
  Without sound there is no rate, the millisecond stays, and that trim still writes 38 frames:
  seen, measured and not changed here (counted in frames after 3.8.11).
- **`broll.py` delays a cutaway's sound by `--at` to the sample.** It was
  `adelay={int(at * 1000)}|...`: `--at 1.001` started the sound at sample 48000 for 48048
  (`int(1.001 * 1000)` is 1000), `--at 1.2346` at 59232 for 59261 and `--at 1.23425` at 59232
  for 59244.
  An `--at` between two milliseconds is `silence_filter(MIX_RATE, lead=at)` now (`adelay=NS:all=1`
  at the mix's 48 kHz); a whole millisecond keeps `adelay=MS|MS`, rounded. The mix's rate is fixed
  and `--at` is the caller's, so a plan for a pending A-roll writes the delay the run will.
  Not covered: the cutaway's picture keeps its millisecond text (`trim=start={:.3f}:
  duration={:.3f}`, `setpts=PTS-STARTPTS+{:.3f}/TB`, the overlay's
  `enable='between(t,{:.3f},{:.3f})'`). At 30000/1001 with `--at 1.2345666 --from 1.2345666
  --duration 1.0343666` (frames 37, 37 and 31) the cutaway is on output frames 38-67 showing its
  frames 39-68, for 37-67 showing 37-67: a frame time whose millisecond rounds up is past the
  frame. That is a choice of frames, cured by bounds half a frame early as in `av_trim()`, and
  it changes the whole-millisecond commands too; it is left for its own change. The
  `--audio b` gate (`volume=0:enable='between(t,...)'`) is not limited by its text either way:
  FFmpeg evaluates it once per audio frame, and a window of samples 48000-95999 was muted over
  48128-96255. Both are changed after 3.8.11, and the sound's delay with them ("After 3.8.11").
- **`sync.py --replace-audio` delays the second file by the offset it measured, to the sample.**
  At the default `--fine-ms 1` and without `--fix-drift` the offset is a whole millisecond (8
  samples of the 8 kHz the measurement is made at) and the command is the one it was.
  `--fix-drift` adds the measured drift's share to the offset, which is then kept to a tenth of a
  millisecond (0.234 s can become 0.2339 s): that offset is written in samples as well, where it
  was `adelay=234`. With `--fine-ms 0.25` an offset of
  0.2343 s was written as `adelay=234` (the sound started at sample 11232, 11246 now, 11244 in
  the fixture), and one of 0.2345 s as 234 as well (`int(round(234.5))`; 11232, 11256 now, 11261
  in the fixture). Not covered: `--trim-second` still delays by the millisecond, because its
  `-af` reaches every audio track the second file has and the `aformat` that pins the rate of
  the count would resample a track at another rate; and `multicam.py`'s `adelay`, whose offsets
  are whole milliseconds (its step is fixed at 1 ms) except under `--fix-drift`, which was not
  measured and is not changed. After 3.8.11 `--trim-second` delays to the sample: the reason given
  here does not hold, its command writes one audio track ("After 3.8.11").
- **Where the millisecond changes nothing (measured, left as it was).** `join.py`'s
  `anullsrc -t {:.3f}` for a part without sound is padded and trimmed to that part's sample
  count like every other part (`apad=whole_len=N,atrim=end_sample=N`), and silence padded with
  silence is the same silence: two 37-frame parts at 30000/1001 came out as 94494 samples for 59
  frames (a 0.5 s fade, join.py's default until #681) under `-t 1.235`, and a 31-frame part ahead of a 37-frame one
  as 84885 samples for 53 frames under `-t 1.034`. `insert.py` and `background.py` have no
  sound, and their `-t` is applied in the 1/fps time base of the picture they generate, where
  FFmpeg rounds it to the nearest frame:
  at 30 fps 1.01 s is 30 frames and 1.02 s is 31, two frames (0.066667 s, written "0.067") are
  2, and 37 frames at 29.97 ("1.235") are 37. The text only decides within half a millisecond of
  a half-frame boundary (1.0166 s at 30 fps: 31 frames from "1.017", 30.498 asked), the case the
  3.8.1 section leaves to `tpad`. `grid.py`'s `trim=duration={:.3f}` and
  `tpad=stop_duration={:.3f}` sit behind its `fps` filter in the same time base (37 frames for
  1.234567 s at 29.97 and at 30 fps, 31 for 1.034367 s). `export.py`'s `-t` is a platform maximum
  from the table, whole seconds. `broll.py`'s own `-t {:.3f}` with `--audio a` ends a
  stream-copied track, whose packets are kept whole (59244 of 59244 samples of PCM).
  All of it on FFmpeg 6.1.1, the only one measured. Test:
  `test_a_length_or_a_silence_between_two_milliseconds_is_written_to_the_sample`.
