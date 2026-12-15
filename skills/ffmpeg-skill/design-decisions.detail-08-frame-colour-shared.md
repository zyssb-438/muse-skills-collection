# Design decisions — detail 08: After 3.8.13 — frame size, colour tags, delivery limits and verify's outputs (#463, #464) … After 3.8.19 — a brand colour that starts with a digit (#535)

Detail for [docs/design-decisions.md](docs/design-decisions.md). Frame size, colour tags, delivery limits, verify outputs, tests/CI/distribution/site, odd positions and CFR conform, shared code and MCP server, #510 leftovers, side inputs, brand colours.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 3.8.13 — frame size, colour tags, delivery limits and verify's outputs (#463, #464)

- **A BT.2020 source with no transfer tag is re-encoded as `bt2020-10`, not HLG** (A153).
  `probe()` reads BT.2020 primaries without a transfer tag as `hdr: false`, "BT.2020 SDR"; the
  10-bit line filled the missing tag with `arib-std-b67`, so the output read back as HLG, an HDR
  signal the source never was. Leaving the tag out would also be honest, but the x265 VUI needs a
  value and every other tag on the line is written; `bt2020-10` is the SDR curve BT.2020 defines
  (the same function as BT.709's) and reads back as what probe called the source. An HDR signal
  with no transfer tag (Dolby Vision whose base layer is untagged) keeps the HLG default it had.
  Code: `_common.decision.source_transfer()`. Test:
  `PictureTests.test_an_untagged_transfer_is_not_written_as_another_signal`.
- **`color.py --to-sdr --force` labels a frame missing a colour tag with what the chain assumes**
  (A161's sibling): on FFmpeg 6.1 zscale's `pin` does not reach a frame whose own primaries are
  unspecified ("no path between colorspaces"), so a file with no tags failed as `kind: ffmpeg`.
  A `setparams` with the chain's assumptions (PQ, BT.2020) comes first when a tag is missing; a
  fully tagged source's chain is unchanged. The note names the transfer and primaries the chain
  read. Code: `_common.color.hdr_to_sdr_chain()`. Test:
  `PictureTests.test_to_sdr_force_on_a_non_hdr_file_says_what_it_read_it_as`.
- **A pixel offset the caller gives is not moved by a filter's chroma rounding** (A157): fixed
  for `crop.py` and `redact.py` in 3.8.11 ("After 3.8.10", A170: `crop=...:exact=1`, and the
  redaction patch padded by a transparent column/row so the luma of exactly the asked rectangle
  is replaced). A layer `overlay.py --position x,y` places at an odd x or y still lands one pixel
  up or left on 4:2:0 (FFmpeg 6.1.1's overlay at 1,1 draws at 0,0): #512.
- **A media output with no file extension is refused before ffmpeg** (the sweep of A159): every
  tool that writes media gave it to ffmpeg, which failed as `kind: ffmpeg` after the run had
  started, and the dry run completed. `run()` refuses it as `kind: input`,
  `output_extension_missing`, unless the command names a format with `-f` after its last input.
  An unknown extension (`out.xyz`) is still left to the muxer: telling which of FFmpeg's 200-odd
  muxers a build has would cost a process per run. (Changed by #558, "After 3.13.2 — file names": it is
  refused, and the build is asked only for an extension outside the common ones.) Side files are not checked, and `look.py` takes
  an `-o` without an image extension as a stem in every mode (`<stem>_sheet.png`,
  `<stem>_vs_<other>_<i>_<t>s.png`, `<stem>_<t>s.png`), as the decision above already said for
  `--at`. Code: `runner._check_output_extension()`. Tests:
  `ContractTests.test_a_media_output_with_no_extension_is_refused_before_ffmpeg`,
  `AnalysisTests.test_look_takes_an_o_without_an_image_extension_as_a_stem_in_every_mode`.
- **A proxy is never wider than its source, and never under 2 px** (A162). A proxy exists to be
  smaller; the default `--width 640` upscaled a smaller source, and an explicit `--width` above the
  source width is capped too, with a `notes` line, rather than refused: the caller's intent ("at
  most this wide") is met. Test: `DeliveryTests.test_proxy_is_never_wider_than_its_source`.
- **`sphere.py`'s vertical field of view follows from the others unless given** (A163):
  `2 atan(tan(h/2) H/W)`, which keeps the pixels square. A pair the caller gives is drawn as
  given (a squeezed view can be what is wanted) with a `notes` line saying how far from square it
  is, past 0.5 %. Test: `EditingTests.test_sphere_default_view_has_square_pixels`.
- **`stabilize.py --zoom` is the only zoom** (A156): vidstab's `optzoom` is 0. Its default (1)
  adds an "optimal" static zoom on top of `--zoom`, which made `--zoom 0` ("keep the original
  framing") and `--crop black` mean nothing. The default output changes: it keeps the framing and
  shows (stretched, or black with `--crop black`) the edges stabilizing reveals; `--zoom N` crops
  them away. Test: `PictureTests.test_stabilize_zoom_zero_keeps_the_framing_and_shows_the_edges`.
- **A platform preset that keeps the source's frame rate conforms one above the platform's
  `fps_max`** (A115) to the source rate over the smallest whole divisor within it (120 to 60,
  119.88 to 59.94, 100 to 50), so each output frame is a source frame and motion keeps its
  cadence. Today that is the youtube family; the other platform presets already write 30 fps.
  Test: `DeliveryTests.test_a_platform_preset_writes_what_its_platform_check_passes`.
- **`export.py --max-mb --normalize` re-encodes the sound at the preset's bitrate** (A112), the
  one the size budget subtracted. loudness.py's own true-peak bitrate raise is off there: a file
  over the size the caller set is the larger miss, and a true peak still over the ceiling is
  reported as before. Without `--max-mb` nothing changes. Test:
  `DeliveryTests.test_export_max_mb_with_normalize_stays_under_the_limit`.
- **`probe.py --field` prints a string as itself and any other value present as JSON** (A123); a
  missing field is an empty line, as it always was (kept for callers that test for one). With
  `--json` or `--json-brief` every line is JSON: a string is quoted and a missing field is `null`.
  A string stays bare without them so `$(probe.py f --field video.codec)` keeps working. Tests:
  `AnalysisTests.test_probe_field_prints_json_not_python`,
  `AnalysisTests.test_json_brief_alone_prints_the_json_document`.
- **`verify.py` forwards `--overwrite` and `--fast` to its steps, and `--keep` alone keeps the
  outputs in a folder it names** (A119, A120); stems never collide, compared case-folded (A121).
  `--hw` is not forwarded: verify.py has no such flag. Without `--overwrite` a rerun into the same
  `--out` still fails each step on its existing output (every tool refuses to replace one). A name
  it generates that is another input (`clip.mp4`'s `clip_cut.mp4` beside it in a folder verified
  into itself, a link or another case of the name included) refuses the whole run before anything
  is written, `--overwrite` or not: each step checks its output against its own input only. Tests:
  `AnalysisTests.test_verify_stems_never_collide_and_its_outputs_are_where_it_says`,
  `AnalysisTests.test_verify_never_writes_a_name_that_is_another_input`.
- **`straighten.py --fit crop` writes the displayed frame's own size** (A154): fixed in 3.8.11
  ("After 3.8.10", A235). `EditingTests.test_straighten_crop_fit_writes_the_source_frame_size`
  pins it at every angle tried.
- **`fit.py --method trim` from 0 does not seek** (A158), so its subtitle and data tracks are
  kept as for any tool that leaves the timeline alone ("Subtitle/data tracks are kept where the
  picture's timeline is untouched", above). A cue that runs past the trim is kept whole, as
  export's platform trim keeps it, so the container can be longer than the picture by the rest
  of that cue. Test: `EditingTests.test_fit_trim_from_the_start_keeps_the_subtitle_track`.

## After 3.8.13 — tests, CI, distribution and the site (#467)

- **Decoded audio is still the whole file, at 4 bytes a sample** (A217). `decode_pcm_mono()` returns
  an `array('f')` instead of a list of Python floats: about 8 bytes a sample at the peak (the
  decoder's s16 bytes, a 16-bit copy, the floats) against about 72 to 81, so an hour at 8 kHz
  peaks at about 230 MB, not 2.3 GB, and an hour of `scenes.py --beats` at 22.05 kHz at about
  640 MB; 4 bytes a sample are held after the decode. It is not
  streamed: `scenes.py`'s speech ratio and onset refinement, `loop.py`'s seam and `sync.py`'s
  correlation read the samples themselves, not only an envelope, and a streamed envelope for some
  callers would be a second decode path with its own clock. Every value is the float the list
  held (a 16-bit sample divided by 32768 is exact in a float32). Code: `_common/probe.py`
  `decode_pcm_mono()`. Test: `test_decoded_pcm_is_four_bytes_a_sample_and_the_same_values`.
- **`contract --json --tool NAME` narrows `tools` and nothing else** (A220). The other keys stay
  whole, `provides` and `capability_map` included (a few KB together; they map ids to tools across
  the skill), so a consumer reads the same document shape with or without the flag and the 3.x
  promise that no key of `contract --json` is removed holds for it. One tool is about 55 to 85 KB
  against about 950 KB. An unknown name is refused with the list; `doctor` refuses the flag, since
  `doctor --json .tools` is already one short entry per tool. Code: `_contract.main()`. Test:
  `test_contract_tool_selects_entries_and_refuses_an_unknown_name`.
- **The lint for unused imports is a test, not a CI step** (A224). `tests/test_contract.py` walks
  the shipped modules (`scripts/`, `scripts/_common/`, `mcp/server.py`) with `ast`, so it runs in
  every job that runs the contract tests, on every OS, and needs no linter: a pip-installed one in
  CI would be the first third-party tool the gate depends on, and its version would move the
  result. `_common/__init__.py` and `_common/text.py` are left out: they import names for their
  callers. A `noqa` comment on the import line exempts it. Unused variables and dead functions are
  not checked (A224's two of each were removed by hand). Test:
  `test_the_runtime_imports_nothing_it_does_not_use`.
- **Bytecode is kept out of the npm package by `files`, not by `.npmignore`** (A222). With `files`
  set, npm 10 packs everything under a listed directory whatever `.npmignore` says, so the negated
  entries `!**/__pycache__/**`, `!**/*.pyc` and `!**/*.pyo` end `files` and `release_check.sh`
  fails a tarball with a `.pyc` in it. `.npmignore` stays, saying why it is not enough. Test:
  `test_npm_package_leaves_out_python_bytecode`.
- **A demo whose second command uses a measured value runs that value and stops when the gallery
  prints another** (A243, A244). `docs/demos.md` is written by replaying the builders with nothing
  run, so it can print only a constant (`CROPDETECT_GALLERY_RECT`, `SCENES_GALLERY_SEGMENTS` in
  `demos/build.py`). A real build reads the measurement (cropdetect's `crop`, the `--edl` ranges),
  and nothing measured or a value other than the constant is a `BuildError`, so the command under
  a picture is the one that made it. A different FFmpeg that measures the synthetic fixtures
  differently fails the build until the constant and the page are updated; that is the intent.
  Test: `test_a_demo_runs_the_measured_value_and_the_gallery_prints_it`.
- **The agent eval installs the shipped skill and watches the checkout; it does not sandbox the
  agent** (A271, A274). `evals/run_agents_25.sh` installs each run's skill with `bin/install.js
  --dir` (the set `npx ffmpeg-skill` installs: no evals, answer keys or tests) instead of linking the
  checkout, and compares the checkout's state before and after every run (`git status
  --porcelain`, the tracked files' diff against `HEAD` and the untracked files' hashes): a run
  that changed it is named in `RUN_DIR/<id>/.tree_changed` and the script exits 1. A `RUN_DIR`
  inside the checkout that git does not ignore is refused before anything is staged, rather than
  left out of the comparison: leaving out a folder that holds tracked files would hide edits to
  them. The state carries `HEAD` and the index as well (a run that commits its edit leaves the
  status clean; one that only restages leaves the status line and the diff against `HEAD`), an
  untracked link is hashed as its target's name without being followed,
  and a snapshot git cannot take stops the script with exit 3 before the agent starts: two failed
  snapshots are not an unchanged checkout. The agent still
  runs as the caller, with the caller's HOME and environment and `bypassPermissions`: `claude -p`
  reads its sign-in from HOME, and a headless run cannot answer a permission prompt. Run it in a
  container or a throwaway account when that matters. Tests:
  `test_the_agent_eval_installs_the_shipped_skill_and_watches_the_checkout`,
  `test_the_agent_eval_sees_a_second_edit_and_refuses_a_run_dir_it_would_see`.

## After 3.8.14 — odd positions, the CFR conform and the timeline's aspect (#512, #506)

- **A VFR source is conformed by the `fps` filter, in the picture's graph; the encoder line keeps
  `-fps_mode cfr -r` as well, and then moves no frame.** The encoder line's conform alone let a
  frame fall up to about two frames behind its slot before it dropped one: on a 30 fps clip with
  two runs of six frames dropped (27 fps on average) every tool through `cfr_args` wrote flashes
  18 and 56 ms after their beeps and a picture 74 ms longer than the source's. The filter takes
  the nearest frame for every slot; on that clip each of those tools wrote every flash 18-19 ms
  after its beep (within half a 27 fps frame) and a 4.000 s picture (FFmpeg 6.1.1). It is the last
  filter of a plain `-vf` chain, and the first of a `-vf` that is a graph of its own
  (drawn_chain()'s split/maskedmerge for a colour with chroma, `pad_filters()`'s blur pad in
  `fit.py --fit blur`/`--pad-fill blur` and `export.py`; `chain_with_rate()` places a rate that is
  not cfr_args()'s the same way) and of a `-filter_complex` graph
  that composites onto the main picture without moving it in time (`overlay`, `redact`, `broll`,
  `graphics`, `caption`'s emoji route, `color --keep-alpha`): FFmpeg 6.1's overlay and maskedmerge
  end their output at the last frame's start, so an fps filter after them lost the last frame
  (3.963 s of 4; `export.py --preset reels --pad-fill blur`, whose `-r 30` was appended after the
  blur pad, wrote 119 frames of a 4 s 30 fps picture). `fit.py` conforms after any retiming and
  ahead of the frame's own filters. `pad.py` conforms right after `tpad`, inside its drawn chain: in front of it the
  padding was rounded to the 27 fps grid on top of the frames' own rounding (37 ms late). After 3.9.0 it conforms ahead of `tpad`, the padding counted in the delivered
  rate's frames and the sound delayed by them (#538, in that section).
  `cfr_at_input()` raises when such a graph does not read the main picture exactly once, so no
  graph goes unconformed without a word. A graph that moves frames in time closes on the delivered
  rate (`speedramp.py`, `freeze.py` inside the clip) or takes the filter after its concat (`cut.py
  --segments`). `speedramp.py` gives each segment the frames between its retimed ends on the
  whole output's grid (its picture shifted by under half a frame onto that grid, padded by two
  clones and cut to the count; its sound padded or cut to its own sample count) and joins the
  two streams by separate concats: each segment's own length rounded to the grid drifted (eight
  0.5 s segments at 1x of the 27 fps clip held 14 frames each and put the last flash at 3.630 s
  for 3.5), and one concat over both started each segment after the longer of its two streams.
  The joined picture's timestamps are rebuilt from its running frame count
  (`setpts=N*den/(num*TB)` and a closing `fps` on the delivered rate): FFmpeg 6.1.1's video-only
  concat ends a segment at its last frame's timestamp, so a one-frame segment had no length, and
  three in a row put the rest of the picture a frame early (0.267 s for 0.3). A segment that falls
  wholly inside a VFR source's gap holds no source frame and still comes out empty. The rate is cfr_args()'s own, so a 29.97 average is still written as `29.97`. A
  rate the caller names (`--fps`), an `export.py` social preset's `-r 30`, a youtube preset's
  divided rate for a source above the platform's limit (120 to 60: `_platform_rate_args`, after
  3.8.11) and `fit.py --method speed`'s retimed picture (the picture only: its `atempo` track keeps
  its own length, see "After 3.8.11"; with `--fps` the retimed picture goes to that rate at once,
  where `fps=30` then `fps=60` kept 60 of a 2x speed-up's 120 pictures) go through the same filter (a 1.11x speed-up of a constant 30 fps clip
  showed each flash 50 ms late; the 30 fps social presets measured no shift on that VFR clip
  before or after). `grid.py` already conformed each cell with `fps=`, and `join.py` measured
  18-19 ms before the change; both are unchanged. Not changed, each with its own cause:
  `speedramp.py` puts its sound 21 ms early (atempo; a segment at 1.0 on a constant-rate clip, 40
  ms after a 0.5x segment), so its test measures the picture alone; and a `freeze.py --at` inside
  a VFR gap writes the picture after the hold early (56 ms at `--at 0.15`, 93 ms at `--at 2.2` on
  that clip). `reverse.py` is not changed either: `reverse` hands its frames the forward
  timestamps in order, so a reversed VFR picture keeps its gaps where they were in forward time
  and showed each flash 0.19 s late on that clip (its closing rate is already the delivered one,
  A234). Conforming before the `reverse` filter puts it within half a frame but can drop the
  source's last frame before the reversal (one that falls past the delivered grid's last slot),
  which `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame` pins; that is left for a
  decision (#512). After 3.8.20 all three are changed (#523, in that section). Code: `decision.cfr_filter()`, `with_cfr()`, `cfr_at_input()`,
  `graph_with_cfr()`, `chain_with_rate()`, `speedramp.main()`. Tests:
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`,
  `test_a_speed_change_puts_each_picture_within_half_a_frame`,
  `test_speedramp_segments_hold_the_frames_between_their_retimed_ends`,
  `test_a_one_frame_speedramp_segment_keeps_its_length`,
  `test_a_speed_change_to_a_named_rate_keeps_every_picture`,
  `test_a_rate_conform_ahead_of_a_composite_pad_keeps_the_last_frame`.
- **A VFR hold is counted at the rate its frames are cloned at.** `freeze.py` counted `--hold` in
  frames of the average rate and `tpad` cloned them at the nominal one, so 1 s held 27 frames
  spaced 1/30 s (0.9 s) while the sound was padded by 1 s. The count, and the sound's pad, are now
  in frames of the nominal rate. After 3.8.20 a hold inside the clip clones frames of the
  delivered rate, the picture being conformed as it is decoded, and is counted in those (#523).
  Code: `freeze.main()`. Test: the `freeze` case of
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`.
- **An `overlay.py` layer lands at its position in luma; the chroma sample on an odd edge is
  shared.** `overlay` places a layer on a 4:2:0 picture on the chroma grid, so an odd x or y was
  taken down to the even one before it (`--position 11,13` drew at 10,12; a right-aligned,
  bottom-aligned or centred layer whose position came out odd moved the same way). The position is
  computed from the main picture's and the layer's sizes (its integer part, as overlay takes it);
  where it is odd the layer gets a transparent column or row on that side (in RGBA for an
  `--image`, at 4:4:4 for a `--video` layer) and is overlaid at the even position before it. A
  4:2:0 chroma sample on that edge covers a pixel inside the layer and one outside, so it is half
  mixed: there is no exact answer at that resolution, as for `redact.py` (A170). A dry run whose
  input or layer does not exist yet has no sizes and plans the expressions as before. `--text`
  (drawtext) was already exact. The layer's own size is computed for the position as `scale`
  computes it (`-1`/`-2`, rounded half away from zero); the pad is written in `iw`/`ih`, so the
  layer is never resized by it. An `--image` that stores non-square pixels is made square at its
  display aspect first, as a `--video` layer is (square_pixels(), #411): the position was computed
  from its displayed size while overlay received the stored one, so a 100x100 PNG at SAR 2:1 sat
  at x=120 of a 320 px main, 100 px wide, for `top-right --margin 0`. Code: `overlay.on_grid()`.
  Tests: `test_an_overlay_lands_where_its_position_says_in_luma`,
  `test_an_image_layer_with_non_square_pixels_is_placed_at_its_displayed_size`.
- **`fit.py --fit crop` keeps its crop offset even by widening the scaled frame, not with
  `crop=exact=1`.** `crop` floored the computed offset `(in_w-out_w)*crop_x` to the chroma grid,
  so over an odd margin `--crop-x 1` kept one column of the margin and lost the source's last
  column, and a centred crop sat a pixel left of / above the centre. The scaled frame is now the
  size `force_original_aspect_ratio=increase` gives, with the margin on each axis rounded up to a
  multiple of 4 (at most 3 px more on the cropped axis, a scale off the source's aspect by under a
  pixel), and the offset is computed in the tool, to even: `--crop-x/-y` 0, 0.5 and 1 land on the
  edge or the centre exactly, any other anchor on the even offset nearest it, with a `notes` line
  naming the axis, the offset asked and the one applied (`--crop-x 0.25` over a 36 px margin: 10
  px, not 9). This is
  `straighten.py --fit crop`'s rule (A235). `exact=1` keeps the scale but puts the chroma half a
  sample off the luma on an odd offset. A dry run whose input does not exist yet plans the old
  expressions. Code: `fit.main()`. Test:
  `test_fit_crop_anchor_lands_on_the_edge_or_the_centre_it_names`.
- **A one-clip `--export-timeline` sequence takes the `fit` object first, by the render's rule.**
  The render's fit stage gives fit.py the `fit` object's aspect, mode, width, height and fps and
  the frame's only where the object has none (`setdefault`), so the export does the same before it
  sizes the sequence: frame 16:9 with `fit` 1:1 rendered a square and exported 16:9, and a frame
  aspect `16/9` replaced by `fit.aspect` exported the source's size (#506). A `fit.aspect` or
  `fit.fit` fit.py would refuse is refused under its own name. Several clips are unchanged: their
  join is sized from the frame before fit.py reframes it, and the three render gaps listed under
  "The sequence is the project's frame" (one side and no aspect, padding before a crop, a `fit`
  object over the join) are still open there (after 3.9.1 the first and the third are closed,
  #526). Code: `render.export_timeline()`. Test:
  `test_a_one_clip_sequence_takes_the_fit_objects_frame`.

## After 3.8.16 — shared code and the MCP server (#465)

- **A file with an image name that ffmpeg cannot decode as one is refused by `probe()`** (A184).
  ffprobe lists a text file named `.png` as a png stream of 0x0 through the image demuxer; that was
  reported as a measured picture (`probe.py` exit 0) and divided by in `check.py` and `insert.py`.
  `probe()` now refuses a still (read by `image2` or an `*_pipe` demuxer) whose stream has no frame
  size, `kind: input`, `reason: still_unreadable`, for every tool that probes the file, which is
  every input of every tool except `sequence.py`'s frames after the first (it probes the first
  only; since 3.8.18's follow-up every frame is decoded once before the encode, and a later one
  that does not decode is refused there, with the same reason: "After 3.8.18" below). A stream with no size in a video container is not refused there: such a file can
  still carry a readable track, and the tool that reads it decides. Code: `_common.probe.probe()`.
  Test: `test_a_file_named_as_an_image_that_is_not_one_is_refused`.
- **A sibling script past its outer ceiling is sent SIGTERM and killed only if it has not exited
  15 s later** (A183, `STOP_GRACE`). Its own SIGTERM handler stops its ffmpeg (up to 5 s each),
  removes the partial output and releases the output lock; the SIGKILL that `run_tool()` sent left
  both. The document is still `kind: timeout`, exit 124, and says "stopped" or "killed".
  `verify.py`'s per-step `--timeout` stops its step the same way; `subprocess.run()`'s SIGKILL left
  each timed-out step's partial output and output lock in `--out`. A SIGTERM or Ctrl-C to
  `verify.py` itself stops the step it is running the same way (`stop_children()`); through the
  review of #530 the step was not tracked and ran on, writing, after `verify.py` had exited.
  A signal that arrives while the tool makes or removes an output lock, or between a child's start
  and the moment it is tracked, is handled when that step ends (`runner._signals_held()`), and the
  handler removes every lock the process holds itself: through 4.26.0 one inside the lock's
  creation came out of `__enter__`, so no `__exit__` ran and the lock stayed (a macOS CI run of the
  test below, whose 1 s limit reached `export.py` as it made its lock), and a child started but not
  yet tracked was not stopped and wrote on. **On Windows** no SIGTERM handler can run (`terminate()` is TerminateProcess on the tool's own
  Python), so the tool and every process it started, its ffmpeg included, are killed at once with
  `%SystemRoot%\System32\taskkill.exe /T /F` (`terminate_tree()`), and the call returns once
  taskkill has. Nothing of the tool's own cleanup runs: its output lock stays, naming a process
  that no longer runs, which the next run to that output takes over (`stale_lock_taken_over`), and
  its partial output stays under the final name, which the next run refuses as `output_exists`
  unless `--overwrite` is given. Without taskkill, or when it fails or takes more than 30 s, only
  the tool is killed and its ffmpeg can run on. This branch runs on the Windows CI job only; here
  the choice of branch is tested with the kill call replaced. Code: `_common.runner._stop_child()`,
  `terminate_tree()`, `_signals_held()`. Tests: `test_a_child_past_its_ceiling_is_stopped_and_cleans_up`,
  `test_a_stop_inside_a_lock_s_making_or_a_child_s_start_leaves_nothing`,
  `test_a_sigterm_to_verify_stops_its_running_step`,
  `test_stopping_a_tool_picks_the_tree_kill_on_windows_only`,
  `test_on_windows_a_stopped_tool_takes_its_ffmpeg_with_it`.
- **A colour name is checked against ffmpeg's own table** (A189). `validate_color()` took any word,
  and an unknown one (`grey`; ffmpeg has `gray` and `lightgrey`) failed inside ffmpeg as kind
  ffmpeg after a dry run that completed. The table is the `ffmpeg -colors` list (the same in 6.1
  through 8), plus `random` and `bikeshed`; a word that is not a name passes only as six or eight
  bare hex digits, which is how ffmpeg reads it (whatever the first digit is: "After 3.8.19"). The test compares the table with the installed
  ffmpeg's list, so a later FFmpeg that adds a name fails it rather than refusing the name. Code:
  `_common.color.FFMPEG_COLOR_NAMES`. Test: `test_an_unknown_colour_name_is_refused_before_ffmpeg`.
- **`run()` and `run_analysis()` add `-pattern_type none` to every still input with a `%` in its
  name** (A7), the #408 guard, which only the tools that called `still_input_args()` had: the emoji
  overlay PNGs, `grid.py`'s and `broll.py`'s stills and `join.py`'s reached image2, which read
  `st%d.png` as a sequence and opened `st1.png`. An input that sets its own `-pattern_type` or `-f`
  is left alone (no tool here reads an image sequence through a pattern; `sequence.py` writes a
  concat list). The ffprobe stream checks inside `run()` and the frame readers of `_common.alpha` and
  `_common.probe`, which start their own process, add it too. Code: `_common.runner.guard_input_formats()`. Test:
  `test_a_percent_in_a_still_path_never_opens_another_file`.
- **Read RIFF/WAVE inputs as WAV (#518).** FFmpeg 9.0.2 can misidentify ordinary
  PCM audio as MPEG-TS. The same input-format helper now uses the file header
  for probes, edits and measurements. Explicit input formats take precedence.
  Since #558 the guard is `-f image2 -pattern_type none` ("After 3.13.2 — file names"): the option alone failed
  for a name that is not a pattern.
- **Two paths are one file when they resolve alike or when the file is the same (device and
  inode)** (A5). `run()`'s output-is-input guard compared resolved strings, so a hard link to the
  input and, on a case-insensitive volume, the input's name in another case were written over.
  With a hard link the staged `--overwrite` would have left the source's data in place, but the
  name the caller gave is still the input, as `refuse_output_is_input()` already treated it. The
  same comparison now serves the side-file guards, `silence.py --timemap` and `--plan`.
  `caption.py` refuses an `-o` that is its input (by name or as another name for it) before it
  writes the SRT or the ASS; it used to write the sidecar beside the source first (review of
  #530). Not measured here: a case-insensitive volume (the CI runners on macOS and Windows have one). Code:
  `_common.runner.same_file()`. Tests: `test_a_second_name_for_the_input_is_refused`,
  `test_caption_refuses_the_input_as_output_before_writing_a_sidecar`.
- **A stale output lock is taken over inside a section the operating system holds** (A186). Two
  runs that both found the same stale lock used to both remove "it": the second removal took the
  first run's new lock, and both wrote the output. A run that judges the lock stale now takes the
  section first: `<lock>.takeover`, locked through the OS (`flock` on POSIX, `msvcrt.locking` on
  Windows). Inside it the run judges the lock again, removes it only if it is still stale, and
  creates its own lock before it leaves; a lock found gone there is not removed, and its own
  create decides. A run that cannot get the section within 2 s (`SECTION_WAIT`) is refused as
  `output_locked`, `why: takeover_in_progress`. A run also removes its own lock at its end inside
  the section, and on POSIX only while the file at that name is still its own; when a takeover of
  its lock is under way it leaves the lock to that run. The section belongs to the run while it
  lives and is released by the kernel when the run closes it or ends, killed included, so a run
  paused inside it for any length of time still keeps every other run out, and nothing is left
  for another run to judge or recover. Through the review of #530 the section was a file whose
  existence was the lock, recovered by others once it was older than 60 s: a run paused past that
  lost it without knowing, a contender took the lock over, and the paused run then removed the
  contender's fresh lock, so both held one; three rounds each closed one window of that and left
  another. The section's file means nothing by itself: its name is removed when the section is
  left. On POSIX that happens while the lock is still held, and a run that had opened the old file
  finds, once it has the lock, that the name is another file or none, and starts again. On
  Windows a file another run has open cannot be removed, so the holder closes it first and a
  failed removal leaves the empty file for the next run to use. Where the filesystem gives no OS
  file lock (some network filesystems), no weaker scheme stands in: a stale lock is not taken over
  (`why: takeover_unavailable`, and the refusal says to delete the lock by hand), while a run that
  finds no lock is unaffected. The lock itself appears with its holder's pid and deadline already
  in it: they are written to a file of the run's own, which is hard-linked to the lock's name
  (atomic, and refused when the name exists, as O_EXCL is). A lock created empty and written after
  read as `unreadable`, which is stale, to a run that looked in between; where no hard link can be
  made (FAT, some network shares) it still is. On Windows a process that has exited is dead even
  while a handle to it is open (its exit code is read): the Windows CI judged such a child alive
  and refused its stale lock as held. Not measured here: the Windows branch (`msvcrt.locking`,
  the removal of an open file) runs on the Windows CI job only, and a filesystem without `flock`.
  Code: `_common.runner._TakeoverSection`, `_OutputLock._take_over()`, `__exit__()`, `_create()`,
  `_pid_dead()`. Tests: `test_two_runs_taking_over_one_stale_lock_do_not_both_hold_it`,
  `test_a_run_paused_in_a_takeover_keeps_every_other_run_out`,
  `test_a_run_that_opened_the_section_before_its_name_went_starts_again`,
  `test_a_killed_holder_releases_the_takeover_section`,
  `test_without_an_os_file_lock_a_stale_lock_is_left_for_a_person`,
  `test_an_output_lock_is_never_seen_without_its_pid`,
  `test_a_finished_process_is_dead_while_its_handle_is_open`.
- **`batch.py` removes the directories it created when no item started** (A187): a refusal before
  the first item (`--jobs`, an output collision, a final path that is an input) and a glob that
  matches nothing leave no empty `out/` and `out/.work`, as a dry run already did. Once an item has
  started they stay, as before. `verify.py` makes a new `--out` folder before its `--report` guard
  (so a report inside it passes) and removes it again, with the parents it made, when that guard
  refuses the run; once a step has run the folder stays. Code: `batch.main()` (`item_started`),
  `verify.main()` (`started`). Test:
  `test_a_refused_batch_leaves_no_directories`.
- **A plan does not record `--json-brief`, and executing a plan drops it** (A181): `render.py`
  runs the planned tool with `--json` and reads the full document, whose `commands` the brief one
  replaces with a count. A plan written by 3.8.11 or earlier with the flag runs. Code:
  `_common.emit.is_output_shape_flag()`. Test: `test_a_plan_made_with_json_brief_executes`.
- **`render.py` still reads a stage's commands from its stderr, and joins a command whose quoted
  argument holds a line break** (A4). render's `commands` have always been read from there, the
  `[dry-run]` lines included, so the stderr stays the source and a `$` line whose quote is still
  open at its end takes the next line. Code: `_common.emit.stderr_records()`. Test:
  `test_a_command_with_a_line_break_in_an_argument_stays_one_command`.
- **A failed MCP call carries its failure document in `content` too** (A22): as the last text
  block, after the `<tool> failed (exit N)` lines. The server negotiates protocol 2024-11-05, which
  has no `structuredContent`; a client of that revision read only stderr lines. `structuredContent`
  stays. Code: `mcp/server.call_tool()`. Test: `test_mcp_failure_document_reaches_a_2024_11_05_client`.
- **The MCP server runs `tools/call` on one worker thread, in order** (A24). The loop that reads
  requests answers `ping`, `tools/list` and the prompts while a tool runs, and
  `notifications/cancelled` stops the call it names: its tool gets SIGTERM (stops its ffmpeg,
  removes the partial output) and no response is sent for it, as the protocol asks; a queued call
  that is cancelled never starts. Only a JSON-RPC 2.0 notification (`"jsonrpc": "2.0"`, no `id`)
  cancels; any other is ignored. Calls still run one at a time and answer in the order they came,
  and the next call starts only once a cancelled one's stop is done: on POSIX that is when its
  tool has exited, its handler having stopped its ffmpeg; on Windows its whole process tree is
  killed (see A183 above) and the worker waits for taskkill, up to 35 s. So a client sees no new
  interleaving between tool results and no two encodes at once, except on Windows when taskkill is
  missing or fails, where the cancelled tool's ffmpeg can run on beside the next call. The tool
  specs are built once, before the worker starts and under a lock: building them swaps argparse's
  `parse_args` and `sys.argv` process-wide, and a `tools/call` and a `tools/list` on a fresh server
  built them at once and ran a tool's `main()` for real (SystemExit). Every response, the -32700
  parse error included, is written under one lock. Code: `mcp/server.py` (`_call_worker`,
  `cancel`, `specs`, `_write`). Tests: `test_mcp_answers_a_ping_and_cancels_a_call_while_a_tool_runs`,
  `test_mcp_starts_the_next_call_only_once_a_cancelled_one_is_stopped`,
  `test_mcp_cancels_only_on_a_json_rpc_2_notification`,
  `test_mcp_tool_specs_are_built_once_when_first_used_from_two_threads`,
  `test_mcp_parse_error_goes_through_the_one_writer`.
- **The `hdr` prompt's `strip_dovi` picks the recipe** (A23): `true`, `1` or `yes` gives the
  `color.py --strip-dovi` message, `false`, `0`, `no` or nothing the `--to-sdr` one, and any other
  value is a JSON-RPC error naming it. Code: `_contract.mcp_prompt_get()` (`flags`). Test:
  `test_mcp_hdr_prompt_strip_dovi_changes_the_recipe`.
- **Cutting a word wider than the line takes time linear in its length** (A11). `_slice_atom()`
  measured every prefix of the remaining word for each piece, so a 4 KB hyphenated cue ran for
  minutes inside `caption.py`, where `--timeout` (a limit on each ffmpeg call) does not reach. It
  cuts the same pieces (compared on 20000 random strings of Latin, kana, Thai, combining marks,
  ZWJ emoji and flags) and measures only up to the first prefix that is too wide. Code:
  `_common.wrap._slice_atom()`. Test: `test_slicing_a_long_hyphenated_word_measures_linearly`.

## After 3.8.17 — leftovers of the old grouped issues (#510)

- **A still picture given where a clip is taken is shown for as long as the clip would be.** Read
  with a plain `-i`, an image demuxer gives one frame: `broll.py --insert logo.png --from 0.5` showed
  none of it (the trim starts past its one frame; with `--from 0` it was one frame through 3.8.11,
  and 3.8.12's `eof_action=repeat` holds it), and `grid.py CLIP logo.png` counted the cell as
  0 s long, so the grid was 0 s and the run ended in a traceback on the empty file. The still is opened with
  `-loop 1` and a `-t` that bounds it (the grid's length; for a cutaway, two of the loop's frames
  past the end of the trim, which starts at B's first frame at or after `--from` on the loop's own
  25 fps: `--from` plus the length cut off the one frame of `--from 0.041 --duration 0.033`), and
  a grid cell that is a still takes no part in choosing the grid's length; a grid of stills
  only is refused (`kind: input`), naming `insert.py`, which makes a clip of a still. A still has
  no material to run out of, so broll.py's check of B's length past `--from` skips it (image2
  gives a TGA a duration of one frame, and that was refused), and a grid whose first cell is a
  still is named `.mp4`, not after the still's extension. Still means
  what `probe._is_still()` means: one picture read by an image demuxer, so a GIF is a clip here
  as it is to `--image` (a one-frame GIF is still one frame). Code: `probe.is_still_input()`,
  `probe.still_loop_args()`, `overlay.main()`. The other way round, a still as `overlay.py`'s main picture under a
  looped `--image` is one picture out: with no duration to bound by `-t`, the overlay filter
  takes `shortest=1` (`-shortest` alone never ended it, and the run went on to its timeout).
  Test: `StillAsClipTests`. Seen and not changed here: `cut.py`, `join.py` and a render clip read a still as one frame
  (`cut.py STILL --start 0 --end 2` writes 0.04 s with `verified: true`, as it clamps any `--end`
  past an input; `join.py --transition none` joins one frame; a render clip with `in`/`out` on a
  still is cut to one frame and then refused by the join's transition). What a still means
  there (refused, naming `insert.py`, or held for the window asked) is a decision of its own:
  for `cut.py` it is refused since #531 ("After 3.8.23"), and for `join.py` since the decision
  recorded in "After 3.9.2".
- **A font file the caller names is refused when it is not there or not a font**, from
  `--font-file` (`overlay.py`, `graphics.py`) and from a brand file's `font_file` (those two and
  `caption.py` when it burns, which hands libass its folder; `--mode mux` draws nothing). On FFmpeg 6.1.1 drawtext that cannot load its
  `fontfile=` asks fontconfig for a default face and exits 0 (a missing file did the same), and
  libass finds no face in the folder and does the same: the run completed with
  `font_used.substituted: false`. The file is read by its first bytes (TrueType, OpenType/CFF,
  collection, WOFF/WOFF2, Type 1, BDF, PCF), not its extension; a `.dfont` and a gzipped PCF pass
  by name, unread. A brand `font_file` is checked only where text is drawn with it, so
  `overlay.py --image --brand`, `graphics.py --template progress` (a bar, no text) and
  `caption.py` with no input video (it writes the SRT only) do not read it. Code: `fonts.require_font_file()`. Test:
  `test_a_font_file_that_is_not_a_font_is_refused`.
- **A brand file key no tool reads is refused** (`kind: input`, with the nearest known key), in
  every block: the top level, `colors`, `caption`, `styles` and `styles.caption` (the last two take
  the same keys, since `brand_caption_style()` merges them). render.py has refused an unknown
  project key since review 9 for the same reason: a misspelt `"safe_margn"` drew the default.
  `colors.accent` is accepted: `BRAND_DEFAULTS` and `examples/brand.json` carry it as a palette
  entry, though no tool draws with it. `loudness` is read by no tool (A107) but the example
  carried it until 3.8.8, so it is not refused: it gets a note. Code: `decision.BRAND_KEYS`,
  `check_brand_keys()`. Test: `test_a_brand_key_no_tool_reads_is_refused`.
- **`report.py --pack` takes the table `render.py --template all` writes, and nothing else.** The
  first table's header must be that table's five columns in its order, the line under it its
  five-column delimiter row, and every later line of the table is a row that must have five
  cells (a row of empty cells, `| | |`, is a row, not a second delimiter); a later table in the
  file ends the pack instead of joining it. Any Markdown with a
  table was rendered and reported `verified: true` (the step only says the HTML was written).
  Code: `report.PACK_HEADER`, `pack_report()`. Test: `test_report_pack_takes_only_the_pack_table`.
- **A silent output's loudness step is pinned by a test.** `loudness.py` has reported it not ok
  with `reason: not_measured: ...` and no `lufs` since 3.6.7. No real input reaches it (a silent
  or too-short input is refused before the encode), so the test replaces only the output's
  measurement, in a child process. Test: `SilentOutputLoudnessTests`.
- **Left for a product decision then:** the render filter check, look.py's HDR path, the cut
  dry run and the four #429 items. All seven were decided after 3.8.20 (below).

## After 3.8.18 — side inputs as outputs, the blurred pad's chroma and sequence's frames (#522, #527, #529)

- **An output named like a file the run reads but does not hand to ffmpeg as `-i` is refused**
  (#522), `kind: input`, `reason: output_is_input`, before anything is written and in a dry run
  too. `run()`'s guard compares the output with the command's `-i` inputs only, and
  `sync.py REF SECOND --trim-second` writes from SECOND alone: REF named `SECOND_synced.mp4` (the
  default output name) or given as `-o` was replaced with `--overwrite`. The sweep of that class
  (each side-file flag given again as `-o`, with `--overwrite`) found the same in
  `cut.py --snap-source`, `metadata.py --chapters`, `graphics.py` and `overlay.py` `--brand` and
  `--font-file` (a brand file's `font_file` too), `silence.py --words` and `--filler-words`, and
  `join.py --list`; each tool now compares its output with those files once it is known
  (`refuse_output_is_input()`, the tool-level twin of the guard). Already refused, and not changed:
  `caption.py`'s cue, SRT, ASS and brand files, `audio.py --music`, `--effects` and `--replace`,
  `waveform.py --srt`/`--text`, `render.py --template`'s side files, `sync.py --replace-audio`.
  A LUT (`color.py --lut`) is not replaced: ffmpeg picks no muxer for a LUT's extension (`.cube`,
  `.3dl`, `.dat`, `.m3d`, `.csp`) and `lut3d` does not read a LUT named like media, so both fail
  as `kind: ffmpeg` with the LUT unchanged. Not measured here: another case of the name on a
  case-insensitive volume when the output does not exist yet (`same_file()` compares resolved
  names until both files exist). Test: `test_an_output_named_like_a_file_the_run_reads_is_refused`.
- **A side file is never written over a file a brand file names** (review of #534). The side-file
  guards compared a side output with the brand file but not with its `font_file` and `logo`:
  `graphics.py --write-ass`, `caption.py --write-srt` and `--write-ass`, and
  `render.py --template --write-project` with `--overwrite` replaced the brand's font (or logo)
  with the text they write. graphics.py now guards with the font it draws with, caption.py with
  the brand's font_file and logo, and render.py's `--write-project` with every file the project
  reads (`project_input_files()`, which already followed the brand to them). `load_brand()`
  adds the font_file and logo to the files a `--plan` binds, so a plan is not written over them
  either; caption.py hands libass the font's folder, so its plan named no font. The sweep (each
  side output named like each side input, brand-named files included, with `--overwrite`) found
  every other guard holding: graphics and overlay `--plan`, cut, metadata, join, silence and sync
  `--plan`, silence `--edl` and `--timemap`. Seen and not changed here (fixed by #535, "After
  3.8.19"): `waveform.py --brand` failed on every brand file, the default one included, because
  the brand background `101418` is a bare hex colour starting with a digit, which
  `validate_color()` refused although "After 3.8.16" says six bare hex digits pass. Test: `test_a_side_file_never_replaces_a_brand_files_font_or_logo`.
- **`verify.py` never replaces a cue file without `--overwrite`, and the caption step fails on it
  instead of the run being refused** (#522). Through 3.8.18 the `<stem>_cues.txt` it writes in
  `--out` was replaced unasked. Without `--overwrite` an existing one is left as it is and the
  caption step is a failure `kind: input`, `reason: output_exists`, with the other steps run: a
  rerun into the same `--out` already fails each step on its own existing output ("After 3.8.13"),
  and the cue file belongs to the caption step. A link or a folder at the name is never written
  through, `--overwrite` or not (a folder was a traceback). A `--report` that names a file the
  steps write (`OUT/clip_cut.mp4`, the cue file, a caption sidecar) is refused before any step
  runs, `reason: output_path_taken`; it replaced that step's output once the steps had read it.
  Test: `test_verify_leaves_an_existing_cue_file_and_keeps_its_report_off_its_own_names`.
- **A blur's chroma radius is evaluated by boxblur on the chroma planes' own size** (#527).
  `pad_filters()` (`fit.py --fit blur`, `--pad-fill blur`, `waveform.py --image-fit blur`;
  `export.py --pad-fill blur` too, though its presets' frames are 720 px or more and never meet
  it) clamped the radius to the luma plane and gave chroma the same one: a 160x120 source to 9:16
  (a 68x120 frame, 34x60 chroma) failed inside ffmpeg. `redact.py` had its own chroma bound,
  written for 4:2:0, and a 4:1:1 or 4:1:0 source (DV) failed a 30x30 region. Both now hand
  boxblur an expression on `cw`/`ch`: the radius asked for (the luma one for a pad, half of it, at
  least 1, for redact), or the largest the plane holds, `floor((min(cw, ch) - 1) / 2)`, or 0. On
  a frame large enough nothing changes: the pad's chroma radius is still the luma one, and
  redact's output on 4:2:0 and 4:4:4 is the same pictures (compared frame by frame on odd and even
  regions). Not verified here: FFmpeg 7.1, which refuses a radius 6.1 took; the bound is the one
  redact.py's 4:2:0 numbers already passed there. Code: `_common.decision.boxblur_chroma_radius()`.
  Test: `test_a_blur_holds_every_plane_on_a_small_or_subsampled_frame`.
- **`fit.py --smooth interpolate` makes its frames at `--fps` when given** (#527): made at the
  source's rate and then put on `--fps 60` by the fps filter, every other frame of a 2x slow
  motion was a repeat (117 distinct pictures of 240; 232 now). `--smooth blend` is not changed:
  blending two neighbours makes one new picture per gap whatever the rate (119 distinct pictures
  of 240 with the blend at 30 or at 60). A VFR source whose speed change puts the picture on the
  grid now says "source looks variable-frame-rate" as one conformed by the fps filter does.
  Test: `test_fit_interpolates_slow_motion_at_the_rate_it_delivers`.
- **`sequence.py` decodes every frame once before the encode and refuses one that does not
  decode** (#529), `kind: input`, `reason: still_unreadable`, naming the frames (`frames`,
  `frames_unreadable`, `frames_total`). Only the first frame was probed, and a later text file
  named `.png` or a truncated PNG was dropped by the decoder while the fps filter showed the frame
  before it: the run completed with a picture missing. The check is one ffprobe over the concat
  list the encode reads, so it costs one more decode of every frame, and it runs under `--dry-run`
  too (ffprobe, not ffmpeg: the contract's dry-run note says so). When ffprobe fails or reads
  nothing back, the frames are not called bad: a note says they could not be checked and the
  encode runs as before; the contract's dry-run note and the reason's text say so too. Code:
  `sequence.undecodable_frames()`. Tests: `test_sequence_refuses_a_frame_that_does_not_decode`,
  `test_sequence_frame_check_that_cannot_be_made_calls_no_frame_bad`.
- **Checked and not changed:** `speedramp.py` with a sound whose sample rate reads 0 skips the
  per-segment sample count, but no run reaches a written file: a Matroska file patched to rate 0
  probes as 0 and its sound does not decode (FFmpeg 6.1.1: "Value inf for parameter
  'time_base'"), so the run fails in ffmpeg. `verify.py`'s caption step stopped at its
  `--timeout` leaves the `.srt` and `.ass` it had written: they are deliverables, not partial
  files ("Outputs and files": caption.py leaves its sidecar by design); removing them on a failed
  burn would be a decision of its own. The colour-name table is compared with the installed
  ffmpeg's `-colors` by `test_an_unknown_colour_name_is_refused_before_ffmpeg` on every CI job, so
  on 6.1, 7.1, 8.x and 9.x (all fifteen test jobs of #530 passed).

## After 3.8.19 — a brand colour that starts with a digit (#535)

- **Six or eight hex digits are a colour whatever the first digit is, bare or after `0x` or `#`,
  and seven are refused** (#535). `validate_color()` took a bare word only when it started with a
  letter, so `0B1D2A` (the example brand's background) and `101418` (the default one) were
  refused by every flag it checks, while `FF6A00` passed. FFmpeg 6.1.1 reads them all:
  `color=c=0B1D2A`, drawtext `fontcolor=0B1D2A` and `drawbox=c=0B1D2A` draw that colour (to
  within the YUV round trip's one step), as they do `0B1D2AFF` and `0B1D2A@0.5`, and the same
  commands with `0B1D2` or with seven digits fail ("Invalid 0xRRGGBB[AA] color string"), with or
  without `0x` or `#`. The prefixed forms took six
  to eight digits, so seven passed the check and failed inside ffmpeg as kind `ffmpeg` after a dry
  run that had completed; they now take six or eight, as the bare form does. The check is still
  the filter-graph guard: what passes is a name (a word that starts with a letter and is in
  ffmpeg's table), six or eight hex digits, optionally `@` and an alpha from 0 to 1, and nothing
  else (`0B1D2A,drawtext=...`, `0B1D2A:x=1`, `0B1D2AZ` are refused, `kind: input`). The refusal
  says the digits may be bare. The test asks the installed ffmpeg first, so a version that reads
  these otherwise fails it on that CI job; only 6.1.1 was run here. Code:
  `_common.color._COLOR_TOKEN_RE`, `validate_color()`. Test:
  `test_six_or_eight_hex_digits_pass_whatever_the_first_digit`, which also runs a dry run of every
  flag `validate_color()` checks (the table is compared with the calls in `scripts/`).
- **`waveform.py` reads a brand colour as the other brand tools do** (#535): through
  `color_hex()`, as `caption.py` and `graphics.py` read theirs (`overlay.py` reads no brand
  colour), so `#0B1D2A`, `0x0B1D2A` and `0B1D2A` in a brand file give the same `--color` or
  `--background`. Before, the brand's value was copied as written, and `waveform.py --brand`
  failed on `examples/brand.json`, on a brand that leaves its colours to the defaults, and in
  `render.py`'s audiogram stage with a brand. A brand colour that is a name or eight digits is now
  refused there, `kind: input`, as `graphics.py` and `caption.py` already refused it; `--color`
  and `--background` given on the command line still take any colour `validate_color()` takes.
  The sweep ran every tool that takes `--brand` (waveform, caption, graphics, overlay,
  `render.py --template` and a `render.py` project with an audiogram) with `examples/brand.json`
  and with a brand whose every colour starts with a digit, dry run and real run: only waveform
  and the audiogram project failed before, all complete now, and waveform's picture is the brand
  background. Test: `test_every_brand_tool_runs_with_the_example_brand`.
