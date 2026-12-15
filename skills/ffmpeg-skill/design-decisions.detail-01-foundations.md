# Design decisions — detail 01: Time limits … External review, 2026-09-13

Detail for [docs/design-decisions.md](docs/design-decisions.md). Time limits, dry run, colour, outputs, arguments, packaging, the 2.0/3.0 decisions, and the 2026-09-13/14 external reviews.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## Time limits

- **`FFMPEG_SKILL_TIMEOUT=0` (or `--timeout 0`) means no limit on any encode or tool run**, including
  the outer ceiling on sibling-script runs and the MCP dispatch, and ffprobe calls through `run()`;
  the short read-only queries outside `run()` (the version, stream-list and encoder/filter-list
  reads) keep their 120 s ceiling, since a hang there is a stall, not a long job. 0 is the documented "off" value, chosen so
  a genuinely multi-hour job can opt out; the default (1800 s) is what protects an unattended
  agent. Code: `_common.child_limit()`, `_common._limit_for()`, `mcp/server.py` `timeout_from_call()`
  (a raw `argv` list's `--timeout` sets the same ceiling as the structured `timeout` key). Test:
  `test_timeout_kills_a_hung_ffmpeg_and_reports_kind_timeout` (the `--timeout 0` case) and
  `test_mcp_argv_timeout_zero_clears_the_outer_ceiling`.
- **The outer ceiling is 4x the per-call limit plus 60 s, not the per-call limit itself.** A tool
  runs several ffmpeg/ffprobe calls (two-pass loudness, copy-then-re-encode fallbacks), each under
  its own limit; the outer ceiling only exists to end a child hung for a non-ffmpeg reason. Code:
  `_common.child_limit()`. Test: `test_sibling_scripts_run_under_an_outer_ceiling`.

## Dry run

- **Measurement passes run under `--dry-run`; only writes are skipped.** `probe`, `check`, `sync`,
  `multicam`, `scenes`, `cropdetect`, `report`, `silence`, `loudness` and `stabilize` run
  ffmpeg/ffprobe to measure, because a plan built on a fake measurement is not a plan. So does
  `overlay` for a multi-line `--text` on FFmpeg 8.0, 8.0.1 and 8.1.0 (one drawtext on a generated
  frame; see "a multi-line `overlay.py --text`" below), `metadata --auto-chapters`, `cut --snap
  beats`, and `render`/`batch`, whose stages run as their own dry runs (audit A236/A193: the
  contract said `none` for these four; a test now derives the list from what each dry run
  decodes, `test_every_tool_that_decodes_under_dry_run_is_in_dry_run_analysis`). The contract lists them as
  `analysis_only`, `probe` included since "After 3.8.11" below (it was `none` with the note that
  ffprobe still runs, while `--analyze` decodes with ffmpeg); every other tool runs nothing. Code:
  `_contract.DRY_RUN_ANALYSIS`. Tests: `test_dry_run_never_runs_ffmpeg_and_writes_nothing`,
  `test_dry_run_plans_rest_on_real_measurements`.
- **When a measured input is an intermediate an earlier dry-run stage would have written**
  (render/batch plans), the measurement is skipped rather than failing the plan, and the skip is
  recorded: a `diagnostics.skipped` entry (`measurement_input_pending`, once per path) beside the
  stderr line, which until the "nothing happens silently" work was the only "note" there was.
  Code: `_common.dry_run_input_pending()`. Test:
  `test_a_measurement_skipped_for_a_pending_input_reaches_the_document`.
- **`join.py --dry-run` plans on an input that does not exist yet, whatever `--on-missing`
  says.** The file is taken for an earlier step's output (render's cut clips, a TTS line): it
  stays in the planned command and is named under `pending` and in `notes`, never under
  `skipped`, which in a dry run as in a real run holds only what the join left out. A real run
  decides on the file as it then is: refused under `fail`, skipped under `skip` -- and refused
  under `skip` too when skipping leaves fewer than two inputs, which the note then says. Its
  probe is the dry-run stub, whose video stream means nothing, so its extension stands in: an
  audio extension -- any this skill reads (`_common.AUDIO_MEDIA_EXT`: `.wav`, `.m4a`, `.aiff`,
  `.caf`, ...), not only the ones it writes -- is taken for a file with no picture, any other
  for one with a picture, and the measured and pending inputs meet the rules a real run applies
  (all without a picture: an audio join; a mix: refused, naming a measured picture before a
  pending one). The guess can be wrong -- an `.mp4` holding only audio is refused as a mix a
  real run would have joined as audio, and batch.py names every intermediate of a `.ogg`,
  `.opus`, `.aac`, `.aif`/`.aiff`, `.caf` or `.wma` source `.mp4`, so a dry run of a batch join
  step over those sources is refused where the real batch completes (batch.py keeps the
  source's extension only for `.wav`, `.mp3`, `.m4a` and `.flac`; widening that changes the
  container a real run writes, and waits for a minor release) -- but a plan that completes and
  a real run that then refuses the mix, after the earlier steps ran, is the worse error. A
  join's audio rate and layout come from the inputs that exist, and `expected_duration` is null
  while any input is pending: the stub's 0 s would count the clip as nothing. The video join's
  planned frame and rate still come from the first input and its xfade offsets from every
  input's length: a pending first input's frame and rate, and the offsets after a pending
  input, are the stub's unmeasured 0x0 / 0 s, and the plan's `notes` say they are placeholders
  rather than borrowing another clip's (#77 made the stub honest instead of plausible). Code:
  `join.preflight()`, `join.main()`, `join.unpending_length()`.
  Tests: `test_join_dry_run_plans_on_pending_segments`,
  `test_render_dry_run_joins_a_trimmed_and_an_untrimmed_audio_clip`.
- **`join.py --on-silent` defaults to `warn`, not `fail`, at a -50 dBFS peak.** Deliberate
  silence exists: a beat of room tone between lines, a music bed's silent intro, a clip whose
  camera audio is to be replaced later. Refusing those by default would break joins that worked
  in 2.2.5, so the default only names the input (`silent`, `notes`, stderr) and a pipeline that
  knows every segment must speak -- TTS lines -- opts into `fail` or `skip`. The measure is the
  whole-file peak, not the mean or loudness: a failed TTS file is digital silence (volumedetect
  reports -91 dBFS) and any real speech peaks far above -50 dBFS even when quiet, while a noisy
  room-tone take can still peak above it and is then (correctly) not called silent; a mean or
  LUFS gate would flag quiet but real narration. An input with no audio stream is never silent
  (the join adds silence for it on purpose), and an unmeasurable level is left to the join.
  Code: `join.find_silent()`, `join.main()`. Test: `test_join_on_silent_names_a_silent_segment`.
- **`verify` accepts `--dry-run` and ignores it.** Its job is to run the tools for real.
  Contract: `_contract.DRY_RUN_NOTES["verify"]`. Since the flag is ignored, the document says
  `dry_run: false` and a `notes` line says the flag was ignored (audit A240: it said `dry_run: true`
  over outputs it had written). Test: `test_verify_ignores_dry_run_and_says_so`.

## Colour

- **A BT.2020-primaries stream is routed through the HDR (10-bit HEVC, tags preserved) path even
  when its transfer is SDR.** `probe` reports it as `hdr: false`, `bt2020_or_hdr: true`,
  `hdr_format: "BT.2020 SDR"` (see "`hdr` is a real HDR signal" below); the editing tools route
  on `bt2020_or_hdr`. The alternative -- 8-bit BT.709 x264 -- would clip the wide gamut without a
  conversion. Code: `_common.probe()`, `_common.video_args()` docstring.
- **`color.py --to-sdr` converts such a stream's gamut without a tone map.** It is already SDR:
  linearised with its own transfer, mapped to BT.709 primaries and re-encoded with the BT.709
  transfer, white and grey stay where they were. The tone map is kept for PQ, HLG, Dolby Vision
  and `--force` on an untagged file; through 2.2.2 it ran on BT.2020 SDR too and darkened white
  from Y 235 to 151. The result says which path ran (`sdr_path`, `notes`). Code:
  `color.is_bt2020_sdr()`. Test: `test_to_sdr_bt2020_sdr_converts_gamut_without_tonemap`.
- **`cut.py --segments --accurate` reads every segment with `-reinit_filter 0`, so a colour-tag change
  inside the source is a label, not a conversion.** The re-cut feeds one `-ss -t -i src` input per
  segment into one concat graph. By default FFmpeg rebuilds the graph at an input's buffer source when
  its frames change colour tags; on 8.1.2 that rebuild at a *later* input deadlocked at 0% CPU (an
  in-band SPS going from untagged to bt470bg/tv, #316), so a 36-segment job sat until `--timeout`.
  With the option the graph keeps the format it was configured with and the retagged frames pass as
  decoded. That is acceptable because no colour conversion in a cut follows the frames' own tags: an
  SDR output is tagged BT.709 explicitly and tag-only (`bt709_tag_args`), and the one conversion a cut
  can carry (a source whose *probed* matrix is BT.601, `bt709_matrix_filter`) takes the source's
  matrix as an explicit input property, so every segment of one source goes through the same one. An
  untagged source (#316's starts untagged) is relabelled, as before, so the BT.601-tagged later
  segment is no different from an untagged one. The rebuild would have converted the retagged side toward the graph's first (unknown)
  tag (the issue's debug log: `csp:bt470bg -> csp:unknown`), not toward BT.709, so it was no closer to
  the output's label. A BT.2020/HDR source
  still takes the HDR path chosen from the first video stream's probe. The cost: a source whose
  frame *size* or pixel format changes mid-stream is no longer refused by concat's own "parameters do
  not match" error; on 6.1 the first-format graph then crashes or stalls the encoder (the stall is
  bounded by `--timeout`). `silence.py` renders through the same `_join_chunk` (#409), so it has
  the flag too. No other tool builds this structure: `join.py`, `multicam.py` and `broll.py` open
  different files without `-ss`; `speedramp.py` and `freeze.py` split one input, and `loop.py`
  reads one concat list. Code: `cut._join_chunk()`. Test:
  `test_every_segment_input_of_an_accurate_join_keeps_the_graph_format` (the planned command, any
  FFmpeg) and `test_an_accurate_join_across_a_colour_tag_change_completes` (the run; it only fails
  where the deadlock reproduces).
- **`escape_drawtext()` drops `'` and `%` from burnt-in text** instead of escaping them. Both
  characters have no reliable escape across the FFmpeg versions in CI; a missing apostrophe is a
  known limitation, a broken filter graph is not. Test: `test_drawtext_semicolon_and_quote_render_as_inert_literal_text`.
- **`grid.py` composites an HDR input into an 8-bit SDR picture without a tone map.** It produces
  a comparison/inspection artefact, not a deliverable; it prints a note when an input is HDR and
  points to `color.py --to-sdr` for a graded conversion. (`look.py` shows an HDR frame through
  `--to-sdr`'s own tone map: "After 3.6.0" below.) `join.py` and `broll.py`, whose output
  is a deliverable, keep the HDR (10-bit HEVC) path. Test: `test_grid_composites_cols_rows_with_labels`.
- **`look.py -o` is used verbatim only for a single `--at` with an image extension**; several frames,
  or `-o` given as a stem, produce `<stem>_<t>s.png` names. Test: `test_hdr_source_stays_hdr_through_reencodes`.
- **`check.py`'s colour row WARNs on a BT.601 matrix and names `export.py`, not `--retag`.** The
  matrix is a tag (#325): a file tagged only `smpte170m`/`bt470bg` is BT.601, not "untagged". Every
  re-encode here converts it to the BT.709 it tags (the entry below; through 2.10.0 nothing did, and
  this fix said to re-export from the master); `color.py --retag bt709` is a stream copy that only
  relabels it, which shifts the colours of BT.601 pixels, so the fix says that too. Untagged 8-bit
  video, or a BT.709 matrix alone, still passes: players assume BT.709. Code: `check.py`, the colour
  row. Test: `test_check_colour_row_reads_the_matrix_tag`.
- **A source with a BT.601 matrix is converted to BT.709 when it is re-encoded; an untagged one is
  not.** Every SDR line but prores is tagged BT.709, and the tags are labels (`bt709_tag_args`), so
  a `smpte170m`/`bt470bg` (or `fcc`/`smpte240m`) source used to come out labelled BT.709 over
  BT.601 pixels: 48.5 dB YUV PSNR against its source on 6.1, every tag-honouring player showing
  shifted colours. `bt709_matrix_filter()` now converts it with the `colorspace` filter (in every
  FFmpeg build, explicit input properties, so no build's tag negotiation decides it). Untagged
  stays a relabel on purpose: players take untagged SDR as BT.709, and converting it is exactly the
  7.1 auto-conversion `bt709_tag_args` avoids. Only the **matrix** is converted; primaries and
  transfer pass through: the matrix is what every decoder applies, SMPTE-C/EBU primaries are
  shown as BT.709 by every player that does not colour-manage, a full conversion moved testsrc2 to
  22.5 dB RGB PSNR from what such a player shows, and a `bt470bg` (gamma 2.8) transfer tag on SD
  material is usually a label, not the camera's curve. The range is left as it is. The filter
  rides on the encoder line as a `-vf` (`video_args()`, `x264_args(source=...)`, export's preset
  line) and `run()` folds it into the
  tool's own graph as its first step (`fold_bt709_matrix()`), so the tools that re-encode one
  source needed no edit of their own; `join`, `multicam`, `broll` and `overlay --video` convert each
  input by its own tags in its own chain (`matrix_chain()`), since one source's tags say nothing
  about another's. Not converted: a stream copy, a prores master, an HDR/BT.2020 source.
  Measured on 5.1.1, 6.1 and a 7.1 development snapshot that predates 7.1's colour
  negotiation (CI runs 8.x): 42.2 dB RGB PSNR between the source decoded
  as BT.601 and the output decoded as BT.709 (24.8 dB for the old relabel), untagged and BT.709
  sources unchanged. Code: `_common/color.py`. Tests:
  `test_a_bt601_source_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_an_untagged_or_bt709_source_is_not_converted`,
  `test_every_reencoding_tool_plans_the_bt601_conversion`,
  `test_fold_bt709_matrix_into_the_tools_graph`.
- **An RGB picture is converted to BT.709 YUV by an explicit `scale`, where it enters; an untagged
  picture that meets a converted one is labelled, not converted.** An RGB picture (PNG/JPEG still,
  logo, emoji PNG, PNG sequence, qtrle clip) has no matrix of its own: FFmpeg gives it one wherever
  the graph first needs YUV, and its default there is BT.601 (5.1.1, 6.1; 7.1+ follows the link's
  tag, "unknown" = BT.601), so through 2.10.1 every such output was BT.601 under a BT.709 tag: pure
  red decoded (255,24,0), green (0,216,0), mean ΔRGB 8.8 / max 38.9, on 5.1.1, 6.1, 7.1.1 and 8.1.3.
  `scale=out_color_matrix=bt709:out_range=tv,format=…` pins the conversion, so no build's default or
  negotiation decides it: a source gets it as the encoder line's `-vf` (`bt709_matrix_filter()`,
  folded like the BT.601 one, `format=yuv444p` so the tool's own scaling still sees full chroma), a
  still a tool made RGBA (`overlay --image`, emoji, `waveform --image`'s composite) at the end of its
  own chain (`rgb_chain_to_bt709()`, `yuva420p` for overlay). Converting the logo there, not letting
  the overlay filter do it, matters for the video too: with an RGBA input `overlay=format=auto`
  composites in RGB, so the whole main picture went to RGB and came back BT.601 (9.04 mean / 40.6
  max on a BT.709 main with 5.1.1/6.1, 7.93 / 37.4 untagged on every build); with a `yuva420p` logo
  it composites in YUV and the main's pixels are not touched. A palette PNG is expanded to RGB first:
  swscale converts a palette with fixed BT.601 whatever `out_color_matrix` says (9.1 → 0.9 mean on
  5.1.1/6.1). A JPEG probes as `yuvj420p`/`bt470bg` and is a BT.601 source like any other.
  `grid.py` converts each cell by its own tags (`matrix_chain()`): it is an inspection sheet, but one
  whose cells are compared with each other, and on 7.1+ `xstack` converted the cells to one
  another's matrix, so a BT.601 cell first took the BT.709 cell with it. FFmpeg 7.1+ negotiates one
  colourspace for all inputs of a mixing filter and converts the rest to it, taking "unknown" as
  BT.601: with a converted logo the *untagged main* shifted (7.08 mean / 25 max on 7.1.1 and 8.1.3,
  already 7.93 / 37.4 before this fix on 8.1), or the converted picture was converted back. So where
  a converted picture meets an untagged one, the untagged one is labelled BT.709 (`setparams`, tags
  only; `label_chain()`), which is what the output's tag says it is: no conversion is left to
  negotiate, and on 5.1/6.1 the label changes nothing. It is applied only there (a still over the
  video, a grid with a converted cell, and since 2.10.3 a `join`/`multicam`/`broll`/`overlay --video`
  with a converted clip, where an untagged clip beside a BT.601 one was shifted on 7.1+: 7.08 mean /
  25.0 max with the BT.601 clip first, 9.12 / 40.1 with it second, on 7.1.1 and 8.1.3), so a
  one-input re-encode and a mix of all-untagged sources keep their commands. An already tagged
  BT.709 clip beside an untagged one needs the same label (#696): in both input orders the second
  picture shifted even when the two inputs held identical samples. Grid, join, broll and multicam
  now share this decision in `mix_color_chains`. Known on FFmpeg 7.0.x only (not in CI): its
  `colorspace` filter does not declare the
  converted link, so a BT.601 clip *first* in `grid`/`join` still takes the others with it; the fix
  would change #332's conversion filter for every tool, so it is left. Code: `_common/color.py`,
  `_common/decision.py`. Tests:
  `test_an_rgb_or_jpeg_source_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_a_still_composited_over_the_video_is_converted_to_bt709`,
  `test_grid_converts_each_cell_by_its_own_tags`,
  `test_mixing_tools_label_an_untagged_clip_beside_a_converted_one`,
  `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_still_and_rgb_tools_plan_the_bt709_conversion`. These tests' "untagged" clips were tagged
  bt709 when the fixtures were made by FFmpeg 7.1+ (the scale that drew them labels its output, and
  x264 wrote that label): they are relabelled unknown before the encode since 2.10.3, so 7.1+ CI runs
  the untagged case too.
- **A colour the skill draws is drawn in the BT.709 its output is tagged with: on FFmpeg 7.1+ by
  labelling an untagged picture, before 7.1 by drawing on an RGB copy and keeping every pixel the
  drawing did not touch.** A pad, `tpad`, `rotate` fill, `drawtext` font/box/border colour or libass
  colour is turned into YUV by the drawing filter itself (`ff_draw`): with BT.601 on 5.1-7.0 whatever
  the picture is tagged, with the link's colourspace from 7.1 on, "unknown" read as BT.601; `drawbox`
  uses BT.601 on every version, the `color`/`gradients` sources and an RGBA layer went through the
  encoder line's BT.601 default. Through 2.10.2 every drawn colour was BT.601 under the BT.709 tag
  (pure red (255,24,0), pure green (0,216,0): 8.80 mean / 38.9 max ΔRGB on 5.1.1, 6.1, 7.1.1 and
  8.1.3; on 7.1+ only a BT.709-tagged or converted source's pads were right). `drawn_chain()` picks
  the cheapest way that is exact on each build. 7.1+: the untagged picture is labelled BT.709
  (`label_chain()`, tags only) and the filters follow the label; generated ASS says `YCbCr Matrix:
  None`, because 8.x's `ass`/`subtitles` read an absent header as BT.601 whatever the link says
  (FFmpeg's own SRT header already says None). Before 7.1 nothing makes `ff_draw` use another matrix,
  so the drawing runs on an RGB copy (`rgb_island()`: in RGB a colour is written as it is, converted
  back with BT.709), and maskedmerge takes the drawn copy only where it differs from the same round
  trip without the colour: the RGB round trip is not lossless, so the untouched pixels come from the
  YUV picture itself (bit-identical, `--quality 0`). The alternatives: a numeric pre-compensation of
  the colour (the RGB that BT.601 maths turns into the BT.709 YUV) is out of gamut for saturated
  colours -- pure red needs G = -27, and clamped it is as wrong as before (22.6 max), 15% of the RGB
  cube cannot be reached; drawing everything in an RGB copy without the mask changes the whole
  picture; the island on every build costs four scales per frame where 7.1+ needs none, and on 8.x
  an RGB link with a non-None ASS header is drawn in limited range. Boxes, bars and backgrounds are
  colour sources made in RGB and converted (`rgb_chain_to_bt709()`, as #333's logos): a `graphics.py`
  template with a box of chroma draws all its boxes as overlaid colour layers, in their order and
  under its text, which also ends drawbox's 4:2:0 quirk of blending chroma four times over (a 0.55
  box was ~0.96 opaque in colour; the layer blends at the stated alpha; a box starting on an odd row
  or column, which overlay cannot place in 4:2:0, gets a transparent first row/column, so it covers
  the drawbox's pixels); `background.py`'s `color`/`gradients` and `waveform.py`'s plate and RGBA waves are
  converted where they are made. Only a colour whose 8-bit YUV differs between the two matrices
  (`is_neutral_color()`: not a grey, not graphics.py's near-black 101418) changes a command, so the
  default black pads, white text and black/grey boxes plan what they did -- except, before 7.1, on a
  full-range picture in a plain format (next entry), where greys were drawn in the wrong range too.
  Not converted: a GIF export (its pad, if a GIF preset ever had one, would be drawn and read back
  with the same BT.601), a prores or HDR line,
  a caller's own `--ass` file (its colours and YCbCr header are the file's, as libass/FFmpeg read
  them), and the drawn marks on the PNG contact sheets of `look.py`/`scenes.py` (RGB outputs, not
  tagged video; since #410 their picture is read as BT.709, so `look.py --safe`'s red shading, drawn
  by drawbox in BT.601, is a few codes off on an untagged source). Code:
  `_common/color.py` (`is_neutral_color`, `rgb_island`), `_common/decision.py` (`drawn_chain`,
  `pad_filters`), and each drawing tool. Tests: `test_a_pad_fill_or_background_lands_in_the_bt709_its_output_is_tagged_with`,
  `test_drawn_text_and_boxes_land_in_the_bt709_their_output_is_tagged_with`,
  `test_a_picture_that_only_passes_through_keeps_its_pixels`, `test_drawn_colours_are_drawn_in_bt709`.
- **Where pictures are mixed, or drawn on before FFmpeg 7.1, a full-range picture is taken to limited
  range first (#410).** Full range comes as a `yuvj` format (H.264/HEVC/JPEG), which every `scale`
  and `format=yuv420p` here converts by name, or as a plain format tagged `pc` (VP9 and AV1 full
  range, any 10-bit full range), which passes through untouched. concat, xfade, xstack and overlay
  mix samples, not colours, so such a clip beside a limited one in `join`, `multicam`, `grid`, `broll`
  or `overlay --video` was shown in the other's range (C03028 came out C9251B on 6.1), and so were the
  limited-range RGB layers #333 converts (graphics.py's boxes and bars, emoji, `overlay --image`)
  over a full-range main (30B050 came out 37A757). Each such picture's chain now ends with
  `scale=out_range=tv` (`range_chain()`, `layer_base_chain()`; a `yuvj` one also gets its plain format
  name), so every picture the filter mixes is limited and the output is limited, tagged so. The input
  range is left to `scale`, which reads it from each frame: 6.1's scale already turns a full-range
  plain-format frame limited at any resize, so a stated `in_range=pc` would convert some frames twice.
  Before 7.1 `ff_draw` also takes the range from the pixel format alone, so black was drawn 101010 and
  white EBEBEB on such a picture, and `rgb_island()` read a picture 6.1 had already made limited (or a
  10-bit one, drawn on as 8-bit) as full range, oversaturating a colour; `drawn_chain()` takes it to
  limited range there and draws in limited range, greys included. 7.1+ draws in the link's range and
  its drawing commands are unchanged. A one-input re-encode with no drawing keeps the range it had
  ("The range is left as it is" above still holds for the matrix conversion). Not done for an HDR or
  prores line, as `matrix_chain()`. Code: `_common/color.py` (`is_full_range`,
  `limited_range_filter`, `as_limited`), `_common/decision.py` (`range_chain`, `layer_base_chain`,
  `drawn_chain`). Tests: `test_mixing_tools_take_a_full_range_clip_to_limited_range`,
  `test_a_colour_drawn_on_a_full_range_picture_lands_in_its_range`,
  `test_converted_layers_on_a_full_range_main_land_in_its_range`, `test_audit_g_colour_plans`,
  `test_drawn_colours_are_drawn_in_bt709`.
- **An untagged SDR source is labelled BT.709 where a tool turns it into RGB for a picture file
  (#410).** `look.py`'s frames, compare images and contact sheet, `scenes.py --sheet` and
  `export.py --preset gif` let FFmpeg convert to RGB, and that conversion reads "unknown" as BT.601
  (C03028 came out B31F28) while every encoder line here takes untagged SDR as BT.709. The frames are
  labelled first (`bt709_label_filter()`, tags only), as #333's mixing filters do; a tagged source is
  read by its own tag, an HDR one is tone-mapped as before. Test:
  `test_rgb_views_of_an_untagged_source_read_it_as_bt709`.
- **`color.py --retag` rewrites the colour description the stream itself carries, and checks it.**
  H.264, HEVC, MPEG-2, AV1 and VP9 keep it in the bitstream (VUI, sequence header, frame header).
  Decoders, ffprobe included, read that before the container's `colr`/Colour. Through 2.10.10 the
  stream copy set only the container's tags (`-colorspace`/`-color_primaries`/`-color_trc`), so a
  source that carried tags in the stream kept them and the run said `completed` (6.1 and 8.0.1
  alike). The copy now also runs the codec's `*_metadata` bitstream filter (`-bsf:v:0`, in every
  FFmpeg from 5.0 and in each captured `tests/fixtures/ffmpeg_bsfs_*`). That filter rewrites
  headers only, so the copy stays lossless. The range flag is written as the probed range, because
  `h264_metadata` sets limited when the VUI had no signal type. A missing filter is a re-encode,
  not a refusal. Every run probes its output twice: ffprobe's stream tags and the first decoded
  frame's. From 8.1, ffprobe's stream tags follow the container's `colr` while the H.264 decoder
  still outputs the VUI's, so the stream tags alone passed a container-only copy there. A frame
  tag may be unspecified (8.1's ProRes decoder leaves frames untagged), but not different. Other
  tags after the copy mean a re-encode, said in
  `reencoded` and `notes`; other tags after the re-encode mean `kind: verification`. ProRes has no
  filter that writes every target (its transfer field has no BT.601), and ffprobe reads its
  container tag, so ProRes is a container retag. Code: `color.retag()`, `color.retag_bsf()`.
  Tests: `test_color_retag_rewrites_the_tags_the_stream_itself_carries`,
  `test_color_retag_fallback_keeps_extra_audio_and_subtitles_when_it_can`.
- **`--retag`'s re-encode puts the tags on the frames (`setparams`), not in output options.** From
  FFmpeg 7.1 `-colorspace` feeds the graph's colourspace negotiation and the encoder takes the
  frames' tags. A bt709 source retagged bt601 came out with a converted matrix and bt709
  primaries/transfer on 8.0.1 and 8.1.3, its pixels changed. setparams labels the frames, which
  every version's encoder writes: identical pixels and the requested tags on 6.1.1, 7.0.2, 8.0.1
  and 8.1.3. The same rule as `bt709_tag_args()`: on 7.1+ a tag is never an output option on a
  frame that does not already carry it. The other users of those options (`_cpu_encoder_args`,
  `_x265_hdr_default`, `_vt_args`) pass an HDR source's own probed tags, which its frames carry,
  so they convert nothing; one whose probe lacks a tag gets a default there, and that path is
  unchanged here. Code: `color.retag()`. Test:
  `test_color_retag_reencode_fallback_labels_the_frames`.
- **`--correct` converts through bt601 on both legs** (not bt709), because on every tested
  FFmpeg the 709 round trip through 8-bit 4:2:0 loses ~5 dB more than 601. Code:
  `color.py _rgb_stage()`. Test: `test_color_correct_identity_holds_on_a_bt709_tagged_source`.
  This is a YUV picture's working space: the pair cancels because the picture comes in as YUV (an
  RGB source too on the H.264 line, which converts it to BT.709 first). An RGB source (neither HDR nor BT.2020) on an alpha
  line (`--keep-alpha`) meets no matrix on the way in (and the way in names none: with
  `scale=in_color_matrix` on RGB frames, FFmpeg 7.1 wrote BT.601 samples whatever the way out
  asked for), so the way out decides what the file holds:
  bt709 on a line that stores YUV, which is then tagged BT.709 (#496, see "the alpha path beyond
  export"), bt601 on one that stores RGB, where FFmpeg converts back with that default. Code:
  `color.py working_matrix()`. Test: `test_an_alpha_line_shows_the_colour_of_its_source`.
  `--temperature` at its default 6500 adds no term: `colortemperature=temperature=6500` is not an
  identity (it tinted grey 808080 to 7E7E7B, #410). Test: `test_color_correct_defaults_leave_grey_grey`.
- **`--lut` converts through BT.709 on both legs, in float RGB** (#410). A LUT maps the RGB the picture
  really shows, so its legs are the picture's own matrix (BT.709, or BT.601/RGB already converted to
  it on the encoder line), not --correct's working space. Left to libavfilter they disagreed (in by
  the frame's tag, out by swscale's BT.601 default) and an identity LUT shifted every colour (2FAE4E
  to 249A4B); with `gbrpf32le` an identity LUT returns what `--lut-strength 0` does on 6.1, 8- and
  10-bit, limited and full range. A blend (`--lut-strength` below 1) is made in that RGB too. Code:
  `color.py lut_legs()`. Test: `test_color_lut_identity_returns_the_picture`. An RGB source on an
  alpha line takes `working_matrix()`'s legs, as `--correct` does: its qtrle/PNG line got BT.709
  legs and FFmpeg's BT.601 conversion back, and an identity LUT wrote 30C050 as 3CD753 (#496).

## Outputs and files

- **An existing output is refused without `--overwrite`, dry runs included** (2.0; 1.x warned,
  with `FFMPEG_SKILL_NO_OVERWRITE=1` as the opt-in). The refusal is `kind: input` before any
  ffmpeg runs, so a dry run predicts it. A path this same run wrote (two-pass tools,
  copy-then-re-encode fallbacks), or a child tool of this run wrote (render.py's stages, 3.1.6), is
  never someone else's file. Code:
  `_common._check_existing_output()`. Test:
  `test_existing_output_is_refused_without_overwrite_and_never_for_its_own_files`.
  Side files count as outputs (2.2.4): caption.py checks the video and every `.srt`/`.ass` it
  will write (`--text`/`--transcribe`/`--write-srt`, generated or `--write-ass` ASS,
  `_offset.ass`) together before speech recognition and the first write; an `_adjusted.srt` or
  emoji-forced ASS, known only once the cues are laid out, is checked where it is written, still
  before that write. Through 2.2.3 a hand-corrected transcript was replaced on a re-run. Code:
  `_common.refuse_existing_outputs()`. Test:
  `test_caption_sidecars_are_refused_like_the_video_without_overwrite`.
- **The output check is made again where the file is replaced** (#470). The check above runs
  before the encode and decides whether an existing target may be replaced (`--overwrite`, this
  run's own file, `batch.py`'s own delivery); the replace runs after it. The check records each
  target's identity (size, mtime, inode, device: `owned_identity()`, none when absent), a write of
  this run records the identity it left, and under the output lock the write already holds, just
  before the replace, `refuse_changed_output()` compares it again: a different file at the path, or
  one at a path that was absent, was put there by another process during the run and is refused
  (`kind: input`, `reason: output_exists`, `details.outputs[].changed_during_run`), the new
  output's temp removed and nothing replaced -- as `batch.py`'s `deliver()` already did. `run()`
  compares before staging and before its `os.replace`, `place_output()` before its rename and
  before the copy's rename, and a file a tool replaces itself goes through `replace_checked()`
  (export.py's fill and `--normalize`, silence.py's `--timemap`). The check is keyed by the path
  as named (its directory resolved, its last component not), so a symlink created at a target
  that was absent is a new file there, not a different path with no check. Files that belong
  together go through `replace_checked_together()`: export.py stages the key as well as the fill
  (its placeholder counted as this run's own, so run()'s check does not refuse it) and puts both
  in place only when both targets passed, moving an earlier file aside and putting it back if the
  second replace fails, so a refused or failed pair never leaves a new file beside an old one. The
  check also records the directory the path resolved to, and is found by the name as well as the
  resolved place (the name first, so a place another checked path also reaches does not stand in
  for it; a write through another spelling of the same path updates every record of that place):
  a directory link switched during the run is refused, not looked up as a place never checked. A process that ignores the lock file can still write the target between the last
  comparison and the replace. Every temp is removed on any way out short of the replace, a held lock included.
  `--overwrite` still replaces
  whatever is at the path, changed or not: it is consent to replace that path, not one file
  (`deliver()` reads it the same way); a path no check recorded is not compared. What remains:
  `run()` stages only an existing target, so a target absent at the check is opened by ffmpeg
  itself, and a file created at that name after the lock's comparison and before ffmpeg opens it
  is truncated by `-y` (staging every output would rename segment and pattern outputs ffmpeg names
  itself); files written with a plain `open()` after their check (EDLs, SRTs, chapter lists) are
  not compared. Code: `runner.refuse_changed_output()`, `replace_checked()`, `run()`,
  `place_output()`. Tests: `OutputChangedDuringRunTests` in `tests/test_contract.py`
  (`test_a_target_replaced_during_the_encode_is_refused_and_an_unchanged_one_replaced`,
  `test_a_target_created_after_the_check_is_refused_unless_overwrite`,
  `test_overwrite_still_replaces_a_target_swapped_during_the_encode`,
  `test_place_output_refuses_a_target_put_there_after_its_check`,
  `test_a_side_file_a_tool_replaces_itself_is_rechecked`, `test_a_link_created_at_an_absent_target_is_refused`,
  `test_files_committed_together_are_both_kept_back_when_one_is_refused`, `test_a_refused_lock_removes_the_staged_file`,
  `test_a_pair_whose_second_replace_fails_leaves_what_was_there`,
  `test_a_directory_link_switched_during_the_run_is_refused`; `test_export_key_fill_without_overwrite_writes_both`
  in `tests/test_delivery.py`).
- **An existing output is written through a hidden sibling temp file and replaced only on
  success**, so a failed run never costs the caller the file that was there (FFmpeg 5.x truncates
  the output before a filter error). The temp name `.<stem>.ffskill-<pid><ext>` is expected in the
  output directory during a run; it is created exclusively (`O_EXCL`), so an entry already at that
  name, a planted symlink included, is never written through, and the next free
  `.<stem>.ffskill-<pid>-<n><ext>` is used instead. A copy the tool makes itself (`place_output`,
  `batch.py`'s cross-filesystem delivery) writes the descriptor that created the temp
  (`copy_to_sibling()`); ffmpeg opens its temp by name, so a process that may delete entries in
  the output directory could still swap the file between the create and that open, which a
  sticky shared directory (`/tmp`) and a directory only the caller can write both rule out. A private
  subdirectory for those temps would not close it either (whoever can rename entries in the output
  directory can swap the subdirectory for a link, and ffmpeg cannot open relative to a directory
  descriptor), so this residual case is accepted (#456). A lock's default audit log beside the output
  is opened without following a symlink; a log named with `--audit-log` is opened as named. Code:
  `_common._stage_existing_output()`, `runner.reserve_sibling()`, `emit.audit()`. Test:
  `test_hidden_temp_names_are_never_written_through_a_planted_link`.
- **A file ffmpeg would read as a playlist is refused whatever it is called.** HLS and ffconcat
  are told by name or their first bytes; a DASH manifest and an IMF composition playlist by name
  or by the strings ffmpeg's own probes look for (`<MPD` with `dash:profile`, `<CompositionPlaylist`
  with `ContentTitle>`), anywhere before the first NUL byte, because ffmpeg probes the whole probe
  buffer: a manifest saved as `clip.mp4` made every tool follow its BaseURL to another local file
  or over HTTP, and FFmpeg 6.1's `-protocol_whitelist file` did not stop the HTTP request. A media
  file has a NUL byte within its first bytes, so the scan stops there. `subfile,<options>:<url>`
  is refused as a URL like any other protocol prefix. A path with a line break is refused where it
  would be written into a concat list (`media_path_has_line_break`): the format has no escape for
  one. Code: `runner._refuse_playlist()`, `runner.looks_like_url()`, `decision.concat_list_line()`.
  Tests: `test_a_playlist_input_and_an_option_shaped_output_are_refused`,
  `test_a_url_never_reaches_ffmpeg_as_an_input_or_an_output`,
  `test_a_path_with_a_line_break_never_reaches_a_concat_list`.
- **Subtitle/data tracks are kept where the picture's timeline is untouched and dropped where
  it is retimed; both cases report `dropped_non_av_streams`.** Tools that re-encode the picture
  or audio in place (`fit`, `color`, `crop`, `stabilize`, `graphics`, `overlay`, `audio`, `loudness`, `proxy`,
  `deinterlace`, `denoise`, `redact`, `sphere`, `straighten`, `freeze` holding the last frame) try
  `run_keeping_subtitles()` first, a text track converted to the container's own format as
  `export` converts it (since #520), and report `false` unless the container refused a stream (since #539 a refused data stream is retried away alone and does not cost the track beside it: "After 3.10.0"). `export` does the same with its own
  ladder (`_run_keeping_non_av()`): a text track is converted to the container's own (mov_text in
  .mp4/.mov, SubRip in .mkv) rather than refused, a data stream the container refuses (a camera's
  timecode in .mp4) is retried away alone so the subtitles survive it, a platform trim cuts the
  track with the picture, and `non_av_streams` lists every stream kept or dropped. Test:
  `test_export_keeps_the_subtitle_track_for_every_preset_whose_container_holds_one`. Tools that move the timeline
  (`cut` re-encode, `pad --start`, `freeze` inside the clip or at its start, `fit --method speed`, `speedramp`,
  `broll`, `join`) do not copy a track whose cues would fire at the wrong time and report
  `true` when the source had one. Code: `_common.run_keeping_subtitles()` and each tool's `emit`.
- **`caption.py` leaves its `.srt`/`.ass` sidecar next to the output by design**; it is a
  deliverable (the subtitle file), not an intermediate.
- **`examples/out/` and `tests/out/` are not tracked**; local demo output can be large. Nothing
  under them is in git (`.gitignore`).

## Arguments

- **A clip `speed` of 0 in a render project means "no speed change"**, the same as omitting the
  key; it is not a division by zero. A negative or non-finite speed is refused. Code:
  `render.py` (`if c.get("speed")`).
- **`--quality` (and `export.py`'s own `--crf`) is range-checked once in `apply_common()` for
  every tool**; a tool's own parser does not repeat the check. A re-encoding tool declares its
  default with `set_defaults(crf=N)`, which `add_common()` turns into `--quality`'s default; 2.0
  removed the `--crf` alias. Code: `_common.add_common()`, `_common.apply_common()`.
- **Colour flags are validated with `validate_color()` at the tool level**, including `overlay`,
  `grid`, `broll`, `join`, `fit`, `pad`, `waveform`, `straighten`, `background`, `export`. A
  review that reads one call site should grep for `validate_color(` before reporting a gap.

## Process and packaging

- **`references/process-pitfalls.md` is a maintainer diary and is not in the npm package**;
  `scripts.md`, `devices.md`, `ci-platform-pitfalls.md` and `docs/contract.md` are. Code:
  `package.json` `files`, `bin/install.js` `PAYLOAD`. Test: `tests/release_check.sh` (the packed
  tarball and the install made from it must not contain the file; that script needs npm) and
  `test_npm_package_omits_the_maintainer_diary` (pins the `files` allow-list, which is what CI
  runs — Windows cannot spawn `npm`, and the debian-trixie job has nodejs without npm).
- **`npm test` calls `python3`**; the Windows CI job gets it from `actions/setup-python`. A
  Windows machine with only `py` should run the test files directly.
- **The release bump commit carries the skip-CI marker in its message**; it is pushed by the
  release workflow with a PAT (the ruleset blocks the built-in token) and must not trigger a
  second run. Never quote that marker in a PR body: a squash merge copies it into the merge
  commit and skips every workflow (`references/process-pitfalls.md`).
- **An ffmpeg failure exits 1, whatever ffmpeg's own exit code was.** ffmpeg's code varies by
  build and by the failing stage (1, 69, 218, 234, a negative signal number), and 124/127/
  130/143 are reserved for timeout, missing tool and interrupts; passing the raw code through
  made the process exit code depend on the ffmpeg build. The raw code is in the JSON failure
  document as `ffmpeg_returncode`. Code: `_common._fail()`.
- **`verified` is what the tool measured itself, not a promise about the user's intent.**
  Every writing tool probes its artifact (that is `verify_output`); tools that measure more
  (`loudness.py` re-measures the file, `export.py` measures against the platform, `render.py`
  runs `check`) add those steps to `verification`, and `verified` is the conjunction. A spec
  miss the tool cannot fix (export's loudness) is `completed` + `verified: false`, not a
  failure: the file is usable, the next step is named in `notes`. Code: `_common.emit()`.
- **A plan is a dry run plus fingerprints, executed only by `render.py`.** `--plan FILE` is
  implemented once in `emit()` (every tool gets it, nothing per tool), inputs are found from the
  `-i` arguments of the planned commands, and the fingerprint is size + sha256 of the first and
  last 8 MiB rather than the whole file, so planning a multi-GB master stays instant while a
  re-export or re-trim is still caught. Execution re-runs the *tool* with the planned argv, not
  the recorded command lines: the tool's own guards, staging and verification stay in force.
  Code: `_common.write_plan()`, `render.execute_plan()`.
- **The flat success document is the 2.0 shape; `result_v2` was withdrawn, not promoted.**
  1.10.0 deprecated the top-level per-tool keys in favour of an opt-in `result_v2` block
  (issue #189). At 2.0 the block turned out to place a key by its value -- a number in `metrics`,
  the same key holding `null` in `details` -- so a caller had to know a value to know where to
  look it up, and promoting it would have rewritten every consumer of every tool's JSON for
  that. The flat keys, typed per tool in `output_schema`, stay; `--json-brief` answers the size
  concern. Test: `test_result_v2_preview_is_gone`.
- **`retryable` is always `false` in failure documents.** No failure kind is distinguishable
  today from a deterministic one that would fail identically on a blind retry, so the field never
  invites a retry loop. Code: `_common.ERROR_RETRYABLE`.

## Decided for 2.0 (issue #189 B), recorded in 1.x so the code moved toward them

- **Time grammar: seconds, `mm:ss(.fff)`, `hh:mm:ss(.fff)` everywhere; four-part `hh:mm:ss:ff`
  is SMPTE at the source's frame rate, and a `@fps` suffix (e.g. `00:01:02:15@29.97`) names the
  rate explicitly.** The ambiguity today is only the four-part form (it needs an fps, and each
  tool found it its own way). 1.x: `time_arg()` is the single parser, every tool uses it, an
  unknown fps for a four-part value is `kind: input` naming `--fps`. 2.0: the `@fps` suffix is
  accepted by `time_arg()` and documented once in `references/scripts.md`; nothing else changes,
  so no CLI is removed. Rejected: "seconds only in single tools, composite input only in
  `render.py`" -- editors quote timecode, and refusing it moves the conversion onto the agent.
  Code: `_common.time_arg()`. 1.9.0 shipped it: `broll`, `cut` and `freeze` (the last three
  callers of the raw parser) go through `time_arg()`, and `@fps` is accepted everywhere, so 2.0
  has nothing left to change here.
- **Encoder abstraction: `--codec h264|hevc|av1|prores` and `--quality N` on every
  re-encoding tool, resolved in one place.** `video_args()` already centralises x264 + the
  HDR/10-bit branch; 2.0 adds the two flags to `add_common()` for tools that re-encode, keeps
  `--crf`/`--preset` as aliases for one major, and maps `--quality` to CRF / `-b:v` / ProRes
  profile per codec. Until then every tool keeps its `x264 medium / crf 18` default; the
  `export.py` presets are the only place a non-x264 codec is chosen. Rejected: a per-tool
  `--codec` added piecemeal in 1.x (the audits found HDR fragility wherever encoder choice was
  duplicated; one more duplication is the wrong direction). Code: `_common.video_args()`.
  1.8.0 shipped the two flags (`add_common()` adds them to every tool that declares `--crf`;
  `encoder_args()` resolves them; `--crf`/`--preset` unchanged); 1.10.0 deprecated `--crf`, and
  2.0 removed it (`--preset` stays: it is x264's speed/size trade, not an alias). Test:
  `test_crf_is_gone_and_quality_keeps_its_default`.
- **`hdr` is a real HDR signal (PQ / HLG / Dolby Vision) since 2.0; the tools route on
  `bt2020_or_hdr`.** 1.x's `hdr` also counted BT.2020 primaries on an SDR transfer; 1.9 added
  `hdr_signal` as the narrow parallel key, and 2.0 gave `hdr` its meaning (`hdr_signal` stays,
  equal to it). The editing tools still route every BT.2020-or-HDR source through the HEVC Main10
  path with its own tags -- a BT.2020 SDR source re-encoded as x264 with BT.709 tags would shift
  its colours -- so that condition got its own key, `bt2020_or_hdr`, and tool behaviour did not
  change. `hdr_format` says "BT.2020 SDR" for the in-between case. Code: `_common.probe()`. Test:
  `test_probe_hdr_is_the_signal_and_bt2020_sdr_keeps_the_10bit_route`.
- **Per-request Context: `STATE` stays process-global; `run()`/`emit()`/`die()` take an
  optional `Context`.** 2.0 did not make it required: the server still spawns one subprocess per
  call, so nothing shares the global, and a required argument would have broken every tool's
  call sites for a risk that does not exist yet. The plan, kept for when a server runs tools
  in-process: thread `ctx` through the three choke points (a signature change, hence a major);
  tools that only call those keep working with a one-line change. Rejected: thread-locals (hides
  the dependency the reviews keep asking about). Code: `_common.Context`.

## 3.0.0 — the floors rise, and the cut defaults decided for 3.0 apply

- **Python 3.10 and FFmpeg 6.1 are the floors (`requirements.python` `>=3.10 (standard library
  only)`, `requirements.ffmpeg`/`ffprobe` `>=6.1`).** The two 2.x deprecations (Python 3.9 in
  2.10.9, FFmpeg 5.x in 2.14.0, both below) moved from `contract --json`'s `deprecated` to
  `removed`, so `deprecated` is empty again. CI's Python floor is 3.10 (plus 3.13), and the 5.1.1
  static job is gone: CI runs 6.1 (Ubuntu 24.04 apt), 7.1 (Debian trixie), 8.x (macOS Homebrew),
  9.x (Windows gyan.dev) and 8.0.1 (Ubuntu 26.04 apt). The 90-day half of the deprecation
  window was waived in writing (`docs/contract.md`, "Deprecation policy"). Code:
  `_contract.REMOVED`, `_contract.MIN_PYTHON`/`MIN_FFMPEG`, `bin/install.js`'s `PYTHON_PROBE`.
  Test: `test_3_0_removed_python_3_9_and_ffmpeg_5_on_every_surface`.
- **An FFmpeg older than 6.1 is refused, not warned about.** 2.x kept the 5.x and 6.0 code paths
  (drawtext's single-value `boxborderw`, among others) and printed a warning; 3.0.0 deleted those
  paths, so an old build would no longer fail cleanly here -- it would fail later in some other,
  worse way (a filter option it rejects halfway through a render). Every tool's first
  `ffmpeg`/`ffprobe` lookup therefore refuses a version it can read as older than 6.1, with
  `kind: missing_tool` (exit 127), `error.reason: ffmpeg_unsupported` and `details: {version,
  required}`; `doctor` lists the line in `unsupported` and reports `ok: false`, and the `npx`
  installer prints the same line. A git or vendor build whose version is not a release number
  (`N-12345-g…`) is **not** refused: its age cannot be read, the same rule as the security
  advisory, and refusing it would lock out exactly the newest builds. Code:
  `runner.require_tool()`, `_contract.ffmpeg_unsupported()`, `_contract.doctor()`. Tests:
  `test_every_tool_refuses_an_ffmpeg_older_than_6_1`,
  `test_doctor_reports_an_unsupported_python_or_ffmpeg_and_fails`.
- **A Python older than 3.10 is not refused by the tools themselves, only reported.** The
  installer skips such an interpreter (and warns when it finds none), and `doctor` lists it in
  `unsupported` with `ok: false`; the scripts do not check their own interpreter version.
  Code: `bin/install.js` `findPython()`/`warnMissingPython()`, `_contract.python_unsupported()`.
- **The "Decided for 3.0" defaults now apply (2.8.0 section below).** `cut.py` keeps the edit list
  on a single `.mp4`/`.mov` stream copy (`--no-edit-list` restores `-avoid_negative_ts make_zero`);
  an SDR HEVC source's re-encode stays HEVC, x265 8-bit BT.709 (`--no-keep-hevc` restores x264);
  `--vfr-guard` defaults to `sampled` (`--vfr-guard average` restores 2.x). `--edit-list` and
  `--keep-hevc` are still accepted, so a 2.x command line runs unchanged. `precision` is the least
  exact segment's (equal to `least_exact_precision`, which stays) and `keyframe_snapped` equals
  `start_snapped`; `contract_version` is `2.0`. Code: `cut.main()` (the `--no-` flags and
  `KEEP_HEVC`), `cut.report_precision()`. Tests: the cut-copy tests in `tests/test_cut_copy.py`
  that pin a default `.mp4` copy keeping its edit list, an SDR HEVC re-encode staying HEVC
  (`test_sdr_hevc_is_encoded_as_hevc_8bit_bt709`, `test_a_reencoded_cut_of_an_sdr_hevc_source_stays_hevc`)
  and the sampled VFR guard by default, and the precision tests in `tests/test_editing.py` that pin
  `precision` as the least exact segment's and `keyframe_snapped` as `start_snapped`.

## External review, 2026-09-14 (1.17.0)

An outside review of the repository at 1.17.0, alongside eval 18. What it raised, and what was
decided. Recorded here so none of it is re-proposed from scratch.

- **P0-1 — run eval 18 before any further feature work.** Accepted, and **done before this
  patch**: eval 18 ran on 1.17.0 (100 prompts, independent grading) and its findings are what
  1.17.1 fixes — the delivery templates never reached `--fit-size`, the project schema refused
  the fit keys, and SKILL.md routed none of the 1.17 features.
- **P0-2 — issue #234, `probe.py` reports `?s | no video | no audio` on a cp932 Windows box.**
  Accepted and **fixed in 1.17.1**: every child capture in `scripts/` passes
  `encoding="utf-8", errors="replace"` instead of decoding with the machine's code page, and a
  probe whose ffprobe printed nothing refuses (`kind: input`) rather than returning a document of
  nulls with exit 0. A source-level test keeps `text=True` without an encoding out of the tree.
- **P0-3 — the roadmap's "released version today" line lagged the bump.** Accepted; the checklist
  half landed in the eval-18 docs PR (`CONTRIBUTING.md`'s release checklist now says to move that
  line in the same PR as the version bump) but the line itself still read 1.16.0 against a
  `package.json` of 1.17.0 until review 17 caught it; **done in 1.17.1**.
- **P1-4 — `scripts/_common/text.py` is the next module too large to review in one pass.**
  Accepted, and deliberately **not mixed into 1.17.1**: it is a behaviour-free split, so it gets
  the same treatment `_common.py` got — its own no-change release after 1.17.1, with the contract
  snapshot, the MCP surface and every `--help` byte-identical.
  **Done in the refactor after 1.17.3.** `text.py` (1,655 lines, 111 top-level definitions) was
  cut along its own section comments into `fonts.py` (font tables, `char_script`/`detect_script`,
  the fontconfig lookups, `script_font_for_text`), `emoji.py` (clusters, assets, the support
  probe, `emoji_filter_chain`), `drawtext.py` (option building, escaping, the shaping probe) and
  `wrap.py` (the advance table, the caption wrapper, `fit_size`); the import graph is acyclic
  (emoji → emit; fonts → emoji; drawtext → runner, decision; wrap → fonts, emoji) and every body
  moved byte-identical, checked by AST source segment. `text.py` stays as a re-export shim that
  mirrors rebinding to the defining part, the way the `_common` facade does, and the facade's
  module list gained the four parts so a `mock.patch("_common.<name>")` still reaches the
  binding the code reads at call time. The release rule held: `contract --json` and every
  script's `--help` were dumped before and after and diffed empty, the contract and MCP
  snapshot tests pass, no behaviour change.
- **P1-5 — reports copy the English boilerplate lines into non-English answers.** Accepted:
  SKILL.md's failure example now shows the Japanese rendering of `Check:`/`Look:`'s filler lines,
  so the rule ("these are sentences, not labels") has an example next to it.
  Since the SKILL.md restructure after 3.1.1 the full Japanese five-line example lives in
  `references/report.md`; SKILL.md keeps the rule with its Japanese `Check:`/`Look:` lines.
- **P1-6 — eval prompt `ml2` tested a refusal, not the mux.** Accepted: `ml2` now ships a German
  SRT and a video and expects `caption|render`.
- **P1-7 — the 42-tool MCP `tools/list` is paid for by every session.** Accepted, and **shipped**:
  `tools/list` defaults to the core 12 (`render`, `look`, `caption`, `export`, `check`, `fit`,
  `cut`, `audio`, `loudness`, `graphics`, `silence`, `probe`), chosen from eval iterations 17-20's
  `expect` frequency, not taste. `FFMPEG_SKILL_MCP_FULL=1` lists all 42; the other 30 stay
  reachable by name through `tools/call` either way, and the contract still describes all 42.
- **P1-8 — at least one routing run on a non-Claude model.** Accepted as an `evals/run.py` task,
  and **shipped**: `run.py` grades any transcript file against `tasks.json` or the fuller
  `agent_prompts_24.json`/`agent_prompts_exec.json` sets with substring and regex checks only
  (`--json` output, an `a|b` alternation in `expect`, and the `grader_expect`/`grader_not`
  regexes), no `claude` CLI or LLM-judge dependency anywhere in the path. `evals/README.md`'s
  "Running this from Cursor, Codex, or another harness" section documents the walkthrough. What
  is still true, and stated rather than fixed: the maintainer has not run another vendor's model
  from this environment, so no cross-vendor number is published here yet -- the harness is ready
  for whoever does.
- **P2-9 — issue #143 (real-device corpus) has no acceptance criteria.** Accepted as written in
  the issue: the corpus run is the criterion, one row per device family.
- **P2-10 — `--cache` has no failure-path tests.** Accepted and **closed in this patch**: the
  existing tests cover hit, miss, invalidation (stage args, ffmpeg build, skill and contract
  version, `--fast`, container) and the atomic cache write; what was missing — a failed stage
  must cache nothing and leave no work directory — is now a test.
- **P2-11 — no accuracy numbers for the beat grid and filler removal.** Accepted: those wait for
  eval-19 data rather than being asserted from the implementation.
- **P2-12 — reorganise SKILL.md's table by intent.** Accepted, and it **stays 1.20.0**: 1.17.1
  spends its byte budget on the missing routing rows, which is the same finding at a smaller
  scale.

## External review, 2026-09-13

An outside review of the repository at 1.13.0 (eval 14). What it raised, and what was decided.
Each item is recorded here so it is not re-proposed from scratch.

- **`scripts/_common.py` is too large to review in one pass.** Accepted, and **done** in the
  behaviour-free refactor release after 1.15.0, not folded into a feature minor: the module is a
  package of six -- `runner` (process execution and timeouts), `probe` (ffprobe and the measured
  facts), `decision` (the pure copy-vs-re-encode and capability choices), `emit` (result
  documents, `die()`, `info()`), `color` (colour tags and the HDR paths) and `text` (fonts,
  scripts, emoji, drawtext) -- and `scripts/_common/__init__.py` is a facade re-exporting all 184
  of their names, so every `from _common import ...` and every `_common.<name>` in the tools and
  tests keeps working and the diff is checkable as "no caller changed": the contract snapshot,
  the MCP tool surface and every `--help` came out byte-identical. `tests/test_all.py` split by
  tool group in the same release. Two things
  the review suggested alongside it were **rejected**: a `MediaInfo` dataclass in place of the
  probe dicts (the dicts are the `--json` payload and the contract's `output_schema`; a
  dataclass would add a conversion layer on the hot path and a second shape to keep in sync),
  and a different overwrite policy (writing to a temp path and renaming into place stays — it is
  what makes a killed or timed-out run leave no partial output, and 2.0's refusal default is
  built on it).
- **The evaluation is Claude-only.** True, and it is stated rather than fixed: the agent runs use
  a Sonnet agent, the independent grader is Opus, and the trigger judge is Sonnet. The maintainer
  cannot run other vendors' models from this environment, so a cross-vendor number would be
  invented, not measured. What is done instead, **shipped**: `evals/run.py` is a regex/substring-
  only grader runnable from Cursor, Codex, or any harness that can produce a transcript file —
  `--prompts` selects `tasks.json` (the 29-prompt routing/refusal set) or the fuller
  `agent_prompts_24.json`/`agent_prompts_exec.json` sets, and `evals/README.md` documents the
  walkthrough. Anyone with access to another model can run it there and publish the result,
  reported as its own number (see that section's "Comparing results across vendors") rather than
  a delta against this repo's own Claude-based iterations. The harness reads transcripts and
  files; nothing in it is Claude-specific by design.
- **`references/` is rarely read during evals.** Measured and expected. The reference files are
  the long-form detail, and SKILL.md's request→script table is what carries a job: iteration 11
  showed that pointing agents at the reference files cost tokens without changing outcomes, and
  1.11.1 reworded step 0 accordingly. The answer is not to make `references/` more attractive but
  to make the table better: the **intent-clustered request table is planned for 1.20.0**.
- **The MCP catalogue costs a client context on every session.** A 42-tool `tools/list` is paid
  for by every session, including the ones that call two tools. Decided and shipped in **1.18.3**:
  the default listing becomes the core 12, the other 30 are reachable lazily through `tools/call`
  or `FFMPEG_SKILL_MCP_FULL=1`. The contract still describes all 42 — the surface does not shrink,
  only the default listing.
- **The roadmap read as though planned work had shipped.** Fixed: `docs/roadmap.md` now marks
  every version up to 2.0.0 shipped + evaluated (naming the iteration), shipped with eval pending, or
  planned, and the reconciliation is against `CHANGELOG.md` and `evals/results/`. It has no entry
  for a release after 2.0.0; `CHANGELOG.md` is the record of those.
- **The README over-claimed platform coverage.** Issue #143 (the full real-device corpus on
  Windows, and an install reproduced by someone other than the maintainer) is still open. The
  README now says what is actually covered: the contract and test suite on Linux, macOS and
  Windows; the real-device media corpus on Linux and macOS; the Windows corpus open.
