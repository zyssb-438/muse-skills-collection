# Design decisions — detail 09: After 3.8.20 — the decided items of #510 … After 3.9.1 — a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#538)

Detail for [docs/design-decisions.md](docs/design-decisions.md). Decided items of #510, variable-frame-rate sources and multi-clip timelines, streams kept, stills/RGB stabilize/fit placement, caches, and VFR cut grids.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 3.8.20 — the decided items of #510

- **A real `render.py` run checks every stage's filters and encoders before the first stage, by
  running its own dry run.** A stage finds a filter or an encoder the build lacks when it runs
  (`_check_build_components()` reads the command that stage builds), so a real render cut and fit
  the footage and then failed at the graphics stage of a build without drawtext, while its
  `--dry-run`, which runs every stage's own dry run, was refused before anything encoded. The
  project is known before the first stage, but what each stage needs is decided inside the stage
  (graphics' text route, an HDR source's tone map, a preset's encoder), so the check is not a
  second list of filters per stage kept in render.py: the real run runs the same command line with
  `--dry-run`, and when that is refused with `filter_missing` or `encoder_missing`, the real run is
  refused with the same kind, message, `reason`, `details`, hint and `stage`, its `commands`
  empty. Any other outcome of the dry run (a refusal for another reason, a timeout) is left to the
  real run, which decides on the files as they then are: a dry run plans on stubs for pending
  intermediates and is refused in cases a real run completes (the `.ogg` batch join under "Dry run"
  above). The cost is one dry run, measured at about 1 s for a template render of a 60 s clip on
  FFmpeg 6.1.1, against 59-78 s for the render; a project whose dry run measures (a silence stage,
  a `--snap beats` clip) measures twice. A filter a stage chooses on a measurement of an
  intermediate the dry run does not have yet (it is pending) is still found at that stage. A pack
  (`--template all`) is a render per destination, and each checks itself; the pack renders the
  other destinations as before. `waveform.py` with `--title`, `--srt` or `--text` is the same
  shape (it encoded the visualisation, then its title stage was refused) and does the same. Code:
  `runner.refuse_missing_components_first()`, `render.main()`, `waveform.main()`. Test:
  `MissingComponentFirstTests`. Siblings seen and not changed: a `batch.py` recipe of steps runs
  every item's earlier steps before the step that needs the filter, item after item (a `project`
  recipe is a render and checks itself); a batch dry run per item, or of the whole folder, before
  the first real step is a cost per item, and whether one item's missing filter refuses the batch
  or only that item is a decision of its own. `export.py --normalize` runs `loudness.py` after the
  encode, but loudnorm is part of every build. `report.py` records a contact sheet that could not
  be drawn and goes on ("`report.py` accounts for every section" above).
- **`look.py` on an HDR source without zscale is refused, dry and real (`filter_missing`).** Its
  tone map is `hdr_to_sdr_chain()`, the one `color.py --to-sdr` uses, and on a build without
  zscale the only other filters that read PQ or HLG are GPU ones (libplacebo, `tonemap_opencl`,
  `tonemap_vaapi`), which need a device this skill does not set up and cannot count on;
  `colorspace` has no PQ or HLG transfer. A sheet drawn from the HDR frames as they are would show
  colours the source does not have, so the refusal stands, and `report.py` records it for its
  contact sheet. Code: `look.py` (the tone-map chain), `_common/color.py`. Test:
  `test_an_hdr_contact_sheet_without_zscale_is_refused`.
- **`cut.py --dry-run` does not read packets for a single segment, and says what a real run may
  still change.** Where a single stream copy lands is measured from the written file
  (`cut_one()` judges its length against `--tolerance`); reading the packets in the dry run would
  make every plan as slow as a cut's own measurement, and the plan would still not know a copy that
  fails or loses a stream. So a plan of `mode: copy` names in `possible_reencode_reason` the
  `reencode_reason` values a real run may add, which turn it into `hybrid`: `tolerance` when a
  copied part, video or audio-only, is judged by its written length (an audio-only copy was left
  out until the review of #537; not under `--tolerance -1`, and not for a
  `--segments` part whose end is snapped to a keyframe: the `--segments` dry run reads the packets
  and judges those parts as a real run does), `copy_failed` and `stream_lost` on every copy, and
  `concat_fallback` on a `--segments` copy join; a plan of `mode: smart` names `smart_fallback`,
  since its checks run on the written cut (`smart.checks` is null). A `notes` line says the same in
  words. It is `[]` in a real run and for a plan that already re-encodes. `batch.py --dry-run`
  counts the plans in `cut_stream_copy` and its summary line says they are planned stream copies a
  real run may still re-encode, not that they stayed lossless. Code: `cut.possible_reencode_reason()`,
  `cut.possible_reencode_note()`, `batch.main()`. Tests:
  `test_a_planned_copy_says_a_real_run_may_re_encode_it`,
  `test_smart_cut_copies_the_whole_gops_and_reencodes_only_the_ends`,
  `test_batch_reports_cuts_stream_copy_vs_hybrid_rate_across_the_folder`. Sibling seen and not
  changed: `color.py --retag --dry-run` reports `reencoded: false`, and a real run re-encodes when
  the copy fails or ffprobe still reads the old tags on the written file; its plan names no such
  possibility.
- **A batch step that writes without naming `{out}` stops the batch (#429 item 1).** Every step
  runs with `--json`, and its document's `output` is the file it wrote (or, under `--dry-run`,
  would write): null for a step that only reads (`check.py`, `probe.py`, `cropdetect.py`,
  `scenes.py`, `verify.py`), a path for every writing tool with no `-o` (its default output beside
  its input). A step that names neither `{out}` nor an `-o` of its own and reports one is refused
  (`kind: input`, `reason: step_writes_without_out`, `details.file`) and no later item starts
  (`skipped: "recipe_refused"`): its file is not what the next step reads (that is still this step's
  input) nor what is delivered, and the next pass took `<stem>_meta.mp4` beside the source for a new
  item. The tool's own document is the rule, not a list of which tools write under which flags
  (`loudness.py --measure-only` writes nothing; `loudness.py` does). A dry run finds it with nothing
  written; a real run has written that one file (items in flight under `--jobs` one each) and the
  refusal names it; it is left where the tool put it. A step that names `-o` itself
  (`look.py {in} -o {in}.png`, a contact sheet beside each source) placed its file on purpose and is
  not refused. Code: `batch.wrote_without_out()`, `names_output()`, `process()`, `main()`. Test:
  `test_a_batch_step_that_writes_without_out_stops_the_batch`.
- **`render.py` delivers its captions stage's SRT; `batch.py` names a side file it loses (#429
  item 2).** A `captions.text` cue file is turned into an SRT by `caption.py`, beside the stage's
  intermediate in the work directory, and was removed with it. It is now `<output>.srt`
  (`caption_srt`), guarded as a side file of the output before the first stage (an existing one
  refused without `--overwrite`, never an input or the output) and placed under the output's lock
  (`place_output()`). Nothing after the captions stage re-times the picture except the export's
  trim to a platform's maximum, so the SRT is not delivered (`caption_srt_not_delivered`, reason
  `timeline_changed`) when the export reports `trimmed` or the delivery is more than 0.25 s shorter
  than the captioned stage; nor when the stage came from `--cache`, which keeps the video only
  (reason `cached`). Captions from `srt` or `ass` are the caller's own files and are not copied. In a
  batch a later step may re-time anything, so a side file a step before the last writes beside its
  intermediate is not delivered: a `batch_side_file_not_delivered` skip names it, and only the last
  step's side files land beside the output, as before. Code: `render.deliver_caption_srt()`,
  `batch.work_files()`. Tests: `test_a_render_delivers_its_captions_srt_beside_the_output`,
  `test_a_batch_records_a_side_file_lost_with_an_intermediate`.
- **A side input built from `{in}` is keyed per item (#429 item 3).** `side_inputs_key()` keys the
  literal paths a recipe names; a path built from a placeholder was skipped, so an edited
  `{in}.png` served the old output. The first step's `{in}` is the item's source, so its derived
  path is resolved and keyed by content per item (`item_side_inputs_key()`; a recipe with none keeps
  its old key, so existing caches still hit). A later step's `{in}` is an intermediate that does not
  exist before the item runs and cannot be keyed: such an item is never served from the cache nor
  stored (`cache_miss: {reason: side_input_unresolved, step, argument}`). A rerun after the edit
  re-encodes and, as for an edited source, replaces the earlier output only with `--overwrite`
  ("left by an earlier run, is refused as before", above). The sweep found the same class in
  `render.py --cache`: a stage's key hashed the `--brand` file's bytes, not the logo and font file
  it names, so a font replaced under its name was served; those are keyed now
  (`render._brand_files_key()`, only for a stage with `--brand`). Test:
  `test_a_side_input_built_from_in_is_in_the_batch_cache_key`.
- **An interrupted render or batch says what it kept (#429 item 4).** A render stage that writes
  outside the work directory (the export writes the delivery itself) has its destination's
  identity (size, mtime_ns, inode) recorded before it starts (`runner.watch_destination()`); after a
  stop, a file there that is not that file is this run's and is reported kept, unverified, by the
  #415 rule ("kept, without the step that was stopped", `output`), while the caller's own file,
  untouched or restored by the stage's cleanup, is not claimed. Recording the destination as written
  up front would have claimed that file. Ctrl-C during export's `--normalize` loudness pass said
  "nothing was written" with the export's encode at the output. The work directory, removed at exit
  unless `--keep`/`--work`, is in `STATE.temp_dirs`, and its stage files are no longer listed as
  "still on disk". A batch row stopped in its last step carries `kept` for such a file at the
  final path. The output lock and its `.takeover` file left beside a stopped child came from a
  second signal: a Ctrl-C reaches every process of the group and the parent then sends SIGTERM, and
  the handler raised again from inside the lock's `__exit__`; a second signal during the stop is now
  ignored (`runner._on_signal()`), and the parent's SIGKILL after `STOP_GRACE` still ends a cleanup
  that hangs. A process killed outright (SIGKILL, a power cut) still leaves its lock; the next run
  takes it over as stale (its pid is dead). Code: `runner.watch_destination()`,
  `kept_deliverables()`, `written_on_disk()`, `_on_signal()`, `render.sh()`, `batch.process()`.
  Tests: `test_an_interrupted_stage_reports_the_file_it_wrote_and_not_the_work_directory`,
  `test_a_second_signal_during_the_stop_does_not_leave_the_lock`,
  `test_ctrl_c_during_the_export_s_loudness_pass_reports_the_kept_delivery`. Seen and not changed:
  `verify.py` runs its steps for real into its own `--out` directory (its stop was not tried here);
  `multicam.py` and `sequence.py` run one ffmpeg command, whose partial output run() removes.
- **The review of #537: four more places the same decisions reach.**
  - *The flags a parent adds go before a `--`.* The up-front check ran
    `render.py ARGV --dry-run --json`; with the input after `--` the two flags were positionals, the
    child was refused (exit 2, no document) and the check was skipped with only an info line, so
    the stages ran up to the one that lacks the filter. `runner.with_flags()` puts added flags
    before the first `--`; batch's steps (a recipe step with `--` was refused: `unrecognized
    arguments: --dry-run --timeout 1800 --json`), `render.py`'s executed plan and the MCP server's
    raw `argv` use it too. Tests: `test_a_real_run_is_refused_before_its_first_stage_as_its_dry_run_is`
    (the `--` case), `test_a_step_with_a_double_dash_still_gets_the_shared_flags`.
  - *A `FILE:SUFFIX` side input is keyed by FILE.* `caption.py --srt FILE:LANG` reads FILE
    (`split_srt_lang()`); batch's keys (literal and `{in}`-built) hashed the whole token, which is
    no file, so an edited subtitle file kept its key. `batch.side_input_file()` takes the token when
    it is a file, else the part before the last colon when that is one. No other tool takes a
    file with a suffix (multicam's `--cuts` and speedramp's spans are times). Test:
    `test_a_file_lang_side_input_is_keyed_by_its_file`.
  - *An entry stored before the `{out}` check is not served for a recipe that needs it.* A row of
    `["metadata.py", "{in}"]` cached as `written: false` was served, so the recipe never met
    `step_writes_without_out`. An entry now records `output_checked`; for a recipe with a step that
    names no `{out}` an entry without it is a `cache_miss` (`entry_predates_output_check`), runs once
    and is stored again. A QC recipe (`check.py` over a folder) measures again once after the
    upgrade; a recipe whose steps all name `{out}` keeps its entries. Test:
    `test_a_cache_entry_from_before_the_output_check_is_not_served`.
  - *Interrupted reports.* A `project` recipe item is a render that writes the final path, and is
    watched as a last step is (`kept`); batch's own handler ignores a second signal as
    `runner._on_signal()` does (the exit code was the SIGTERM's for a Ctrl-C, and the stop ran
    again); render watches the delivery even when `--work` is the folder that holds it (it was
    taken for an intermediate). verify.py and multicam.py use the runner's handler, and the MCP
    server sets none. Tests: `test_ctrl_c_during_the_export_s_loudness_pass_reports_the_kept_delivery`
    (the project subtest), `test_a_second_signal_to_batch_keeps_the_first_signal_s_report`,
    `test_an_interrupted_stage_reports_the_file_it_wrote_and_not_the_work_directory` (the `--work`
    case).
  - *An audio-only copy names `tolerance` in its plan.* It is judged by its written length like a
    video copy but returned before the dry run recorded that (`cut.cut_one()`); a `--segments`
    audio join's parts go the same way. Test: `test_a_planned_copy_says_a_real_run_may_re_encode_it`.
- **The second review of #537.**
  - *A batch step's brand assets are keyed.* A step's `--brand` file, literal or built from `{in}`,
    was keyed by its own bytes; its `logo` and `font_file` (resolved against the brand file's folder,
    as `load_brand()` does) are keyed now too, through `decision.brand_asset_files()`, which
    `render.py`'s stage key also uses. A project recipe's key already had them
    (`project_input_files()`), and a `--plan` fingerprints them. Test: `test_brand_assets_are_in_the_batch_key`.
  - *The key is made again before an item is stored.* It was made when the pass looked the item up;
    a side input edited while the item waited or ran was stored under that key, and putting the old
    file back (a copy that keeps its mtime) served an output made from the edited one. `store()`
    makes the key again from the files as they are and stores nothing when it differs
    (`batch_cache_inputs_changed`); the next run makes the item again. Test:
    `test_an_item_whose_side_input_changed_while_it_ran_is_not_cached`.
  - *A side delivery is never the stopped run's `output`.* `render.py` marks the SRT it delivers as
    a side delivery (`mark_delivered(side=True)`), so a stop in the chapters or check stage reports
    the video as `output`; the message still names both. Test:
    `test_a_stop_after_the_srt_is_delivered_names_the_video_as_the_output`.
  - *The rows carry what the summary names.* `batch.py --dry-run` rows carry
    `cut_possible_reencode_reason`, per `cut.py` call. The contract's `possible_reencode_reason`
    says the dry run does not write or measure the output cut; a `--segments` dry run does read the
    source's packets.

## After 3.8.21 — variable-frame-rate sources in reverse, speedramp and freeze, and the timeline of several clips (#523, #526)

Measured on `make_vfr_flash_beep()`'s clip (30 fps with two runs of six frames dropped, from 0.1 s
and from 2.1 s, so 27 fps on average; a two-frame flash and a 40 ms beep every second from
0.5 s) and on `make_flash_beep()`'s constant 30 fps one, FFmpeg 6.1.1 only. The 18-19 ms by which
every flash of the VFR clip follows its beep is the 27 fps grid's own (the flash at 0.5 s lands on
the slot at 0.519 s, "After 3.8.14").

- **A VFR picture is conformed before `reverse`, each slot taking the last frame that starts
  before the slot ends** (#523). `reverse` hands its frames the forward timestamps in order, so a
  reversed VFR picture kept its gaps where they were in forward time: every flash came 0.19 s
  after the reversed beep, and 0.23 s late with `--no-audio` (whose picture ran 4.074 s). With
  `fps=R:round=down` ahead of the reversal the reversed picture is the conformed forward one
  mirrored, and the flashes land on the 27 fps slot at or after where they belong (a flash that
  ends at s + 2/30 starts at 4 - s - 2/30 reversed: 0.444 s for 0.433), 14-16 ms before the
  reversed beep (which starts 0.04 s before the end of the source's, so the fixture itself puts
  them 27 ms apart), in a 4.000 s picture, with and without sound. The nearest frame to each slot,
  the forward conform's rule, is not used: the last slot's nearest frame can be the one before a
  real last frame that starts after the slot's middle (1.983 s on a 1/60 grid against a slot at
  1.951 s), and the reversal then opened on it, which
  `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame` pins (the reason this was left
  open in "After 3.8.14"). A `settb=AVTB` follows the conform: its output's time base is one frame,
  and the trim after it rescales its half-frame bound to that base (see freeze.py below). The
  constant-rate path is unchanged. Code: `reverse.main()`. Tests:
  `test_a_reversed_variable_rate_picture_keeps_its_sound`,
  `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame`.
- **Every `atempo` chain is led by a window and a half of silence and cut by a window after;
  a 1x `speedramp.py` segment is not retimed** (#523, #541 review). `atempo` lays its first
  window down without retiming it and sets everything after it about half a window early, the
  window being the power of two at or above sample_rate / 24 (1024 samples at 44.1 and 48 kHz,
  256 at 8 kHz, 2048 at 96 kHz; measured at each): `speedramp.py`'s beeps came 21.3 ms early at
  1x and 40 ms at 0.5x on a constant-rate clip, `fit.py --method speed`'s 17-25 ms (1.11x,
  0.91x), `audio.py --tempo`'s 10-31 ms (1.5, 0.8, 3) and 89-123 ms at 0.3 (two stages), and a
  1x track ended 21 ms short. That is the cause the 3.8.16 entry gave as "atempo" and left.
  `atempo_chain_with_lead()` puts half a window of silence per stage ahead of the first one
  (each stage's half window of its own input is the earlier stages' tempo product times that
  many of the chain's input) and a whole window more, then cuts that window off the output at
  the chain's tempo and moves its timestamps back by it, so a track that starts after 0 keeps its
  start. The extra window is the review's finding: with the half window alone the chain's first
  window, which atempo fades in, lay over the input's first 21 ms, and a 10 ms tone there came out
  7 dB down at 1x and was gone at 1.5x and 2x (`speedramp.py`, `fit.py --method speed` 2x and
  `audio.py --tempo 1.5`); it now keeps its -1.9 dBFS peak at every factor tried (1, 1.5, 2, 0.5,
  0.3), a slowed tone spread over the windows its new length takes. Through a single stage
  (0.5x to 3x) the beeps' mean onset is within 5 ms of where the retiming puts them in every case
  above and a single beep within half a 30 fps frame (12.6 ms at 0.91x; atempo places its
  windows by the content). Through a chain below 0.5x the claim is narrower: a 40 ms beep slowed
  to 0.3x is laid down as several grains, the first of which can sit anywhere in a window that
  holds the beep's start, so its onset is within one window (2048 samples, 43 ms at 48 kHz) of
  its place, no closer: -34 to +26 ms (0.3x on FFmpeg 6.1.1: 0, -24, -34, -14 ms; 0.25x: +26,
  -27, -8, -7; macOS's 9.0.2 at 0.3x: -1, -23, -34, +7, its third beep read as four onsets),
  where the systematic shift was 70-155 ms early. The test takes, for each beep, the first onset
  from 0.25 s before its place to a window after the stretched beep ends, and says "not
  measured" when there is none; a failure prints the onsets, the chain and `ffmpeg -version`.
  The other CI versions (7.1, 8.0.1, Windows' 9.0.2) passed the earlier nearest-onset form. Each
  beep is held to the bound of the segment it is in: the two 3x beeps after `speedramp.py`'s
  0.25x segment are held to half a frame (7 and 8 ms early on 6.1.1), not to the chain's window,
  and the 5 ms mean is read only where all four beeps go through one stage. A 1x `speedramp.py` segment is cut and not retimed, so its
  sound is the source's to the sample; `fit.py --method speed` within 1e-4 of 1x and `audio.py
  --tempo 1` already added no `atempo`. One lead for the chain, not one per stage: an `adelay`
  between two stages made FFmpeg 6.1.1 fail a graph that joins the result with `concat`
  ("Invalid data found when processing input", `speedramp.py --segment 0-2:0.25 --segment
  2-4:3`). `speedramp.py` measures its sound on the VFR clip within half a frame now (its row in
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame` checks the sound too),
  and `test_speedramp_segments_hold_the_frames_between_their_retimed_ends` holds the picture to
  its slot and the sound to its place (within 4 ms) separately: their difference adds the grid's
  18.5 ms to any sound offset. `fit.py --method speed` still ends a retimed track on the
  millisecond `-t` ("After 3.8.11"): 3 s to 1.23425 s still writes 59392 AAC samples. A rate that
  is not known (a dry run's pending input) leaves the chain as it was. The window rule is
  af_atempo's own; it was measured on 6.1.1 only, and the CI jobs on 7.1, 8 and 9 run the tests.
  Code: `decision.atempo_lead()`, `atempo_chain_with_lead()`, `fit.atempo_chain()`,
  `speedramp.main()`, `audio.main()`. Tests: `test_a_tempo_change_keeps_each_sound_where_it_belongs`,
  `test_a_tempo_change_keeps_an_attack_at_its_start`.
- **`freeze.py` conforms a VFR picture as it is decoded when it holds a frame inside the clip,
  and works on the delivered grid** (#523). On the source's own frames the head segment ended at
  its last frame's nominal duration, so with `--at` inside a gap the hold, and everything after
  it, started the rest of the gap early against the sound, which is cut at `--at`: 56 ms at
  `--at 0.15`, 93 ms at `--at 2.2`, with the picture 4.926 and 4.889 s long for 5. With
  `cfr_at_input()` every frame time (the cut, the hold's frame, the hold's count) is on the 27 fps
  grid, the flashes after the hold land within half a frame of their beeps, and the picture holds
  every slot (135 frames). The conformed picture's time base is one frame (1/27 s) and `trim`
  rescales its bound to it, so a half-frame bound written to the microsecond (3.907407 for --at
  3.9) became frame 105 itself: that frame was cut from the head and held in place of frame 106,
  two frames short. A `settb=AVTB` after the conform keeps the bounds between the frames. The
  grid is laid from the picture's start (`setpts` to 0 ahead of the `fps` filter, the picture's
  trims counted from there): the filter lays it from the clock's 0, and every time above is
  counted from the start, so a picture that starts 50 ms after its sound came out a frame early
  after the hold (flash minus beep 68 ms before it, 31 ms after; on 3.8.20 `--at 2.2` moved it
  73 ms). The joined picture's timestamps are then rebuilt from its frame count (`setpts=N*...`
  ahead of the closing `fps`, as `speedramp.py` does): FFmpeg 6.1.1's video `concat` gives a
  one-frame segment no length, so a hold of one frame (`--hold 0.04` at 30 fps, `--hold 0.05` on
  the 27 fps clip, on constant-rate sources too and on 3.8.20) lost its frame and the rest of the
  picture ran a frame before its sound (33 ms on the 30 fps clip; #541 review). The picture is not
  moved back after the conform: a `setpts` there left its frames no
  duration and no rate from FFmpeg 7.0, and the hold's `tpad` after it cloned nothing (109 frames
  for 135 on 7.1, in CI; 6.1.1, 8.0.1 and 9.0.2 wrote 135). A hold at the start or
  the end of the clip already ran through `with_cfr()` and is unchanged. (After 3.9.0 a hold at the start is conformed first,
  #538.) Code: `freeze.main()`,
  `decision.cfr_at_input()` (its `origin`). Tests: the `freeze-gap` rows of
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`,
  `test_a_variable_rate_freeze_keeps_every_frame_of_its_grid`.
- **Swept for the class "a tool that moves time on a VFR source puts its picture more than half a
  frame from its sound"**, and for "a sound retimed by atempo is early". `python3 tests/sweep.py
  VFR --baseline CFR` (the two fixtures above) printed no row that differs, before and after the
  change: the defects are in the output, not in what a tool says, so each tool that moves time
  was also run and measured on both clips (flash against beep, and the picture's length). Within
  half a 27 fps frame and not changed: `join.py` (`--transition none` and `fade`), `broll.py`,
  `silence.py`, `loop.py --times` and `--crossfade`, `pad.py`, `fit.py --method trim`, `cut.py
  --segments` across a gap, and `freeze.py` at the start or the end. Left, each with its own
  cause: `cut.py --start` on a VFR source puts its picture up to a frame after its sound (24 ms at
  `--start 0.45`, 33 ms at 0.2, plain or `--accurate`): the conform's grid is the source clock's,
  and the output-side seek then lands between two of its slots, which the encoder line's rate
  rounds again. `freeze.py --at 0` on the VFR clip writes 134 frames for 135 (the picture ends 37 ms
  before its sound; the same on 3.8.20, cause not looked into). Both fixed after 3.9.0 (#538). `loop.py --boomerang` retimes
  its frames by index and has no sound (decided, its docstring). `insert.py` takes a still. The
  atempo class reaches `speedramp.py`, `fit.py --method speed` (and `render.py`'s speed stage,
  which runs it) and `audio.py --tempo`; all three are changed.
- **Which of `frame` and `fit` sizes a sequence of several clips was not decided here** (#526;
  decided after 3.9.1 for (a), the `fit` object, in that section: the numbers below are 3.9.1's).
  It reproduces as the issue says, and the render itself is not one rule either: over two 160x120
  clips joined without a transition, frame 16:9 with `fit` 1:1 renders 120x120 and exports a 160x90 sequence; frame
  `{aspect 16:9, width 320}` with `fit {aspect 4:5, fit crop}` renders 192x240 and exports
  320x180, where one clip renders and exports 320x400; frame 1:1 with `fit {width 200}` renders
  200x200 and exports 120x120; frame `{width 320, height 180}` with `fit` 1:1 renders 180x180
  and exports 320x180. The two defensible rules: (a) the `fit` object wins, as it
  does for one clip: the sequence is the `fit` object's frame with the frame's values where it
  has none, and the render sizes the join so (join.py would size it from that frame, or fit.py
  get the frame's sides by `setdefault` as the one-clip stage does), which changes the size of
  every such multi-clip render; (b) the frame wins: the sequence stays the frame's, and the
  render would have to stop fitting the `fit` object's aspect inside the joined picture, which
  makes a `fit` object over several clips mean nothing it can be seen to do. The project does not
  decide between them: both are a reading of the same two objects. Recommended: (a), one rule for
  any number of clips, in a minor release because it changes rendered sizes, with the test the
  issue names (the rendered file's size against the exported sequence's) over one and several
  clips and the three render gaps under "The sequence is the project's frame" closed with it. No
  code changes here.

## After 3.8.22 — streams kept: a late-starting sound, audio-only extensions and subtitle tracks (#515, #517, #520)

- **A copied audio extraction that leaves out a late sound's lead is kept as a copy and says so**
  (#515). `cut.py --start 0 --end 2 -o x.m4a` of a source whose sound starts 0.254 s after the
  file's origin wrote 1.765 s that start with the sound: a stream copy begins at the first packet
  and cannot add silence, so the extraction is that much early against the picture. The result
  said only that it was 0.235 s short (`duration_delta_seconds`), which reads as an end that
  landed on a packet. It is not re-encoded: a copy's start that is off by less than `--tolerance`
  is kept and reported (a keyframe snap is, `start_snapped`), and a copy that comes out
  `--tolerance` or more short is re-encoded by the length check, which pads the sound from the
  start (A46). The check judges the written length, not the lead: the copy is short by up to a
  packet less than the lead (0.351 s for a lead of 0.355 s, 0.235 s for 0.254 s), so a
  `--tolerance` between the two keeps the copy and its warning (#542 review). What changed is that the run says it: an `audio_lead_dropped` warning
  (`{seconds, segments: [{index, seconds}]}`, the total and each `--segments` part it happened
  in) and a `notes` line naming `--accurate`, which keeps the lead. A dry run reports it too, from
  the source's stream starts, whatever `--tolerance` is: it cannot know the written length, so
  for a lead of `--tolerance` or more its note says a run re-encodes and pads instead when the
  copy comes out `--tolerance` or more short (`length_unjudged`). It left the warning out
  there, where a run with `--tolerance 0.353` kept the copy and gave it. It is reported from one frame of the source's picture (an offset
  under a frame cannot be seen against it), and for the part a re-cut replaced not at all. Not
  changed, and not decided here: whether the copy should instead re-encode whenever it would drop
  a lead (a lossy re-encode of AAC that `--accurate` already offers). Code: `cut.copied_lead()`,
  `cut.cut_one()`, `cut.main()`. Test: `test_a_copied_audio_extraction_says_it_left_out_a_late_sounds_lead`.
- **A picture edit that keeps the timeline keeps the subtitle track, converted where the container
  needs it** (#520). `crop.py` and `stabilize.py` left subtitles to FFmpeg's default stream
  selection, which in FFmpeg 6.1 picks no subtitle stream for an MP4 output (it has no default MP4
  subtitle encoder), so an MP4's mov_text track was dropped where `fit.py` and `color.py` kept it.
  Both now map the picture and sound `probe()` describes and run through
  `run_keeping_subtitles()`, as the entry "Subtitle/data tracks are kept where the picture's
  timeline is untouched and dropped where it is retimed" says. That helper copied every track,
  so a container change (mov_text into `.mkv`, SubRip into `.mp4`) failed the copy and the retry
  dropped the track; it now converts a text track to the container's own format
  (`subtitle_codec_for()`, export.py's rule and the one a crop of several tracks already used), so
  a track that crosses a container keeps its cues in every tool that uses the helper, unless
  another stream fails the same attempt (below). Crop's
  default selection had written a Matroska output's track as ASS (from mov_text or SubRip); it is
  SubRip now, as in `fit` and `export`, and a SubRip track into MP4, which it dropped, is mov_text. A track no conversion fits (a bitmap track in MPEG-4) or a data
  stream the container refuses (a tmcd track into Matroska, and on FFmpeg 6.1.1 a copied tmcd track
  into MP4 as well: "Could not find tag for codec none") still fails the first attempt, and the
  retry drops every subtitle and data stream, with `non_av_streams_dropped` saying why; so an MP4
  with a start timecode and a mov_text track still loses the track in `crop` as in `color`;
  `export.py`'s own ladder keeps the subtitles past a refused data stream, the helper does not.
  The sweep (`tests/sweep.py` with an MP4 holding one mov_text track against a plain clip) left,
  after the fix, `caption` (a burn), `waveform`, the copy `cut`, `loop`, `reverse` and `silence`
  dropping the track with the `source_items_dropped` warning, and `cut --accurate`, `fit
  --duration`, `freeze` inside the clip and `speedramp` with `dropped_non_av_streams: true`. The
  last four and the copy cut, `loop`, `reverse` and `silence` move the timeline (decided). A burn
  and a waveform keep it, so they fall under the rule too; they are left for a decision of their
  own (#520): a burn may be of the very cues the track holds. Code: `crop.main()`,
  `stabilize.main()`, `runner.run_keeping_subtitles()`, `runner.subtitle_codec_args()`. Tests:
  `test_a_picture_edit_that_keeps_the_timeline_keeps_the_subtitle_track`,
  `test_run_keeping_subtitles_records_the_first_attempts_error`.
- **An overlay's fade-out is cut to the layer's window** (#517). `overlay.py --fade N` with
  `--end E` where `E <= N` left the image layer's fade-out out (it was written only when `E > N`),
  so the layer faded in and vanished at full strength; with a window shorter than `N` the fade-out
  started before the layer was shown. The fade-out is now `min(N, E - start)` and starts that long
  before `E`, for an image and a text layer alike, as `audio.py` caps its fade-outs and `cut.py`
  its declick fades. The fade-in keeps its asked length; where the two overlap, the layer peaks
  below full strength, as before for text. Code: `overlay.fade_out_length()`, `overlay.alpha_expr()`.
  Test: `test_overlay_fade_out_longer_than_its_window_is_cut_to_it`.

## After 3.8.23 — a still where a clip is expected, RGB input to stabilize, and where fit puts the picture (#531, #519)

- **A still picture given where a clip with a length is needed is refused, `kind: input`,
  naming the still and `insert.py`** (#531). `input_length()` lets a still through as 0 s on
  purpose (grid.py and broll.py show one for as long as the clip beside it, "After 3.8.17"), and
  a tool that then computed with that 0 failed in a way that blamed something else: `cut.py`
  wrote 0.04 s with `verified: true` from `--start 0` and wrote nothing past the one frame
  (`kind: output`, "no video or audio stream"); `fit.py --duration` refused "0.00x" with
  `--method speed` and wrote one frame as verified with `--method trim`; `freeze.py --at` past 0,
  `speedramp.py` and `loop.py` were refused with a length of 0.000 or "no measurable duration";
  `metadata.py --chapters` failed inside ffmpeg (a chapter ending before it starts). The cut is the
  decision #510 left open for `cut.py`; `fit.py --method trim` is the same keep-the-first-N-seconds
  and is refused with it, and `metadata.py` is the sibling the sweep found (the same 0 s reaching
  ffmpeg). What a still has is kept: `freeze.py --at 0` still holds its one frame and
  `look.py --at 0` still shows it. Still means `probe._is_still()`: one picture read by an image
  demuxer (PNG, JPEG and TGA tested; a GIF is a clip). A render clip with `in`/`out` on a still
  now meets cut.py's refusal instead of the join's transition refusal. `verify.py STILL` now fails
  its cut steps and the steps built on the cut, where every step passed on a 0.04 s cut before.
  Code: `_common.emit.refuse_still()`, its callers in `cut.py`, `fit.py`, `freeze.py`,
  `speedramp.py`, `loop.py`, `metadata.py`. Test: `test_a_still_where_a_length_is_needed_is_refused_as_an_input`.
- **`look.py --at` past the picture it is taken from is refused, on either side of `--compare`**
  (#531). A still has one picture at 0, and `--at 1.5` on one wrote nothing (`kind: output`), where a
  clip with a time past its end got "--at T is beyond the duration" (`kind: input`); that is the
  refusal a still now gets, saying `--at 0` shows it. `--compare` checked neither picture's length,
  and a clip past its own end there was `kind: output` too. A still is read without `-ss`: image2
  given `-ss 0.000` dropped a TGA's only frame (image2 gives a TGA a length of one frame), so
  `look.py white.tga --at 0` wrote nothing. Code: `look._refuse_past_end()`, `look._seek()`.
  Test: the same one.
- **Decided after 3.9.2 as (a), refused** ("After 3.9.2"); recorded here as it was left. Not
  changed then: `export.py STILL` writes a 0.04 s file with
  `verified: true`, and `join.py --transition none` with a still joins one frame (a transition is
  refused, `kind: input`, by the clip's length). The options: (a) refuse, `kind: input`, naming
  `insert.py STILL --duration T`, as cut.py now does; (b) hold the still for a stated time (a
  `--still-duration` flag, or the join's transition length, or a default such as 3 s, said in a
  note), which is what a caller who joins a title card means. Recommended: (a) for `export.py`
  (a delivery of one frame is never meant, and insert.py already sizes and times a still) and (a)
  for `join.py` too, until (b) has a flag: holding for a time nobody stated is the decision this
  skill leaves to its caller. The same class, also not changed and recorded for the same decision:
  `fit.py STILL --aspect` (no `--duration`), `stabilize.py STILL`, `reverse.py STILL` and
  `scenes.py STILL` write or read one frame and complete; `graphics.py STILL` with no `--end` is
  refused as "--end must be after --start", and `look.py STILL` (a contact sheet) as "without a
  known duration", both `kind: input` but not naming the still.
- **`stabilize.py` takes an RGB source** (#531). vid.stab aborts on an RGB picture: FFmpeg 6.1.1
  with libvidstab 1.1 fails the assertion `fi->planes==1` on rgb24, bgr24, rgba and gbrp alike,
  and runs on yuv444p of the same frames, so a PNG still, a qtrle or RGB `.mov` and a gbrp file
  failed in pass 1 (`kind: ffmpeg`), while a JPEG still (YUV) ran. Both passes now see YUV 4:4:4:
  the BT.709 conversion every other re-encode of an RGB source makes (`bt709_matrix_filter()`; pass
  2 already had it, folded in by run(), pass 1 had none), or FFmpeg's own conversion to yuv444p
  on a line that keeps the source's tags and converts no matrix (`--codec prores`), and for an
  RGB source that probes HDR or BT.2020, which no line converts (below). Converting is
  what the other tools do with RGB input, so it is not refused. A note says the source was RGB;
  the output's pixel format is the encoder line's (yuv420p for H.264, yuv422p10le for ProRes),
  read back in `probe.video.pix_fmt`. Not verified on another libvidstab: one that took RGB would
  still get the YUV copy. Code: `stabilize.main()`. Test: `test_stabilize_takes_an_rgb_source`.
- **`caption.py --fonts-dir DIR --font NAME` names a face of DIR only where libass's pick is
  certain** (#531, #545). DIR's own files are read with `fc-scan` and their name tables.
  A literal directory miss reports `file: null`, `how: fonts_dir`, the family as asked and
  `substituted: false`, with a note that the face is not established. The earlier assumption
  that a miss behaves like no directory was disproved by the #545 alias experiment: fontconfig
  mapped Review545 to the uninstalled Unique Sans in DIR. Global `fc-match` returned installed
  DejaVu Sans, while libass's `fontselect` log selected Unique Sans after alias expansion.
  This conservative reporting also applies to an empty directory; it does not change rendering.
  Only faces whose `%{outline}` is true are candidates: a regular upright bitmap-only BDF was
  reported as selected, but libass rejected it and drew DejaVu Sans. `%{scalable}` is insufficient
  for color bitmap fonts. A missing or unreadable outline field establishes no file either:
  it is unknown, not a confirmed miss, so Vietnamese coverage is not inferred from an installed
  substitute. Alias-selection tests inspect the provider from the same replay: only fontconfig
  expands the private fontconfig alias; unresolved-reporting assertions also run for native providers.
  "That name" is libass 0.17's match, each part checked by drawing on 0.17.1 with fontconfig given
  no fonts, so a face not matched drew nothing: the family is the Microsoft-platform name ID 1 only
  (`Inter` is not a family of `Inter-Black.otf`, whose ID 1 is `Inter Black`; fontconfig also lists
  ID 16), or FreeType's family name when there is no such record (DejaVu Sans with only its
  Macintosh records drew); the full name matches a TrueType outline and the PostScript name a CFF
  or Type 1 one, not the other way (`LiberationMono-Bold` and `Inter Display SemiBold Italic` drew
  nothing); only the folder's own files, not a subfolder and not a dot-file (fc-scan given the
  folder recurses, so it is given the files).
  Which face of the family libass then takes is not repeated here: libass scores the folder's faces
  and the installed ones together (a folder holding only DejaVuSans-Bold.ttf, with DejaVu Sans
  installed, drew the installed regular face for a regular burn; libass's debug log names it), and
  its weight and slant scoring differs between versions. So a `file` is named only for a face in
  exactly the asked style, upright at weight 400 or, with `--bold` (ASS Bold -1, which libass asks
  as 700), 700, or for a face asked by its full or PostScript name: libass scores either 0, the
  best there is, and an installed face that ties is the same family and style, so the face drawn
  may be that installed copy. A folder that holds the family only in other styles reports
  `how: fonts_dir`, `file: null`, `family` as asked and `substituted: false` (libass draws a face of
  that family either way), with a note that libass picks among those and the installed faces;
  `file: null` with a note is what an unreadable folder already reported. An earlier commit of this
  change ranked the faces by distance from the asked weight; a review reported that libass 0.17.4
  takes an italic 700 over an upright 600 for a bold request, where that ranking took the upright
  (not reproduced here: no such pair of one family is installed), and the ranking was dropped
  rather than chased. `font_used`
  names one face: libass draws a glyph that face lacks from another (its log: "Glyph 0x2605 not
  found, selecting one more font"), which is not recorded; drawtext draws its missing-glyph box
  from the same face.
  It is reported, not refused: an installed family found by fontconfig is drawn as asked, and
  `--font NAME` without `--fonts-dir` is not refused either. This differs from the font *file*
  check of 3.8.18 ("After 3.8.17"), which refuses a file the caller names that is not a font: here
  the caller named a family, and only the folder lacked it. When fc-scan
  cannot read the folder (no fontconfig), the family is reported as asked with a note that it was
  not checked. Code: `fonts.fonts_dir_face()`, `fonts._sfnt_names()`, `caption.main()`. Tests:
  `test_a_fonts_dir_miss_reports_no_established_face`, `FontsDir545Tests`,
  `test_a_fonts_dir_face_is_matched_as_libass_matches_it`.
- **`fit.py` reports where the picture sits in the frame it wrote, measured** (#519). After
  `--aspect`, `--width` or `--height` the result has `picture`: `{measured, x, y, width, height,
  frame_width, frame_height, frame_share, scale, cropped}`. The issue proposed computing it from
  the geometry the tool gave ffmpeg, but for a pad or a blur that geometry is ffmpeg's: the scale
  rounds the fitted size (`force_original_aspect_ratio`), pad rounds its offset and the picture's
  rows to the chroma grid of the format it runs in (a 203-row picture is 202 rows in a 4:2:0 pad,
  203 in a 4:2:2 or RGB one), and overlay rounds only the offset (the blur keeps 203). So ffmpeg
  measures it: the frame's own filters (the blur graph with its background drawn black,
  `pad_filters(blank=True)`) run on a white and a black frame of the source's displayed size and
  pixel format, after the conversion the encoder line adds and ending in the written file's pixel
  format, and the picture is the rectangle where the two differ. No frame of the source is
  decoded, and the frame size is the written file's. The narrowest reading of the issue: `scale`
  is the picture's width over the source's displayed width (for a crop, the width scaled to
  before the crop); `cropped` is in source pixels, rounded, each axis at its own scale (the
  scaled frame's margin is widened to a multiple of 4, so a 360x640 source cut to 360x202 is
  scaled to 360x642 and its 220 cut rows a side are 219 source rows); the note is given when
  `scale` is below 1 and no size was asked. A measurement that gives no frame of the written size
  is `{measured: false, reason}` and a note, never a rectangle. Only `fit.py` reports `picture`.
  The issue's sweep, not done here: `crop.py` (the caller gives the rectangle, so where the
  picture sits is known) and `pad.py` (it pads in time, before and after the clip; the picture
  fills its frame) have nothing to measure; `render.py`'s frame stage runs fit.py and does not
  pass its result on, and `export.py`'s presets that reframe (`--fit pad` with any `--pad-fill`,
  `--fit crop`) build the same `pad_filters()` frame but are not measured: both report no
  `picture` in that release. #548 extends the measurement to those export presets and carries each
  fit and export report in the render result. The original fit behavior was tested against
  the written file on a white source (black or red bars, the darkened blur, a 4:2:2 ProRes line, an
  RGB source, three crop anchors, a portrait source's rows cut) on 6.1.1 only. Code: `fit.measure_picture()`. Tests:
  `test_fit_reports_the_picture_rectangle_it_wrote`,
  `test_a_picture_measurement_that_fails_is_reported_as_not_measured`. The two frames are
  compared byte for byte, so they are rendered with `-filter_threads 1`: on FFmpeg 8.0.1 (CI, once
  in three runs of the red-pad case) the white frame's render differed from the black frame's in
  rows 128-217 of the 360x640 frame, one slice of rows above the picture, and `picture` said 293
  rows for the 203 the file held. The cause was not isolated (it did not recur locally on 6.1.1);
  one thread removes the slices. Test: `test_the_picture_measurement_runs_its_filters_on_one_thread`.
- **Seen and not changed** (the RGB sweep, `rgb24.mov` (qtrle, PCM) against the same clip in
  H.264): `audio.py`, `loudness.py` and `metadata.py` to `.mp4` stream-copy the qtrle picture,
  which MP4 cannot hold, and fail inside ffmpeg (`kind: ffmpeg`); to `.mov` they complete. That is
  a stream copy into a container that cannot hold the codec, not RGB (a gbrp H.264 `.mov` gave no
  differing row), and is a class of its own.
- **Seen and not changed: an RGB source that probes HDR or BT.2020 is written with BT.601 YUV
  under BT.2020 tags, or not at all** (found from a review of `stabilize.py`'s RGB path; the class
  is the HDR encoder line, not stabilize). `bt709_matrix_filter()` converts no HDR/BT.2020 source
  and the HDR line tags the source's own matrix, so FFmpeg's default RGB-to-YUV conversion
  (BT.601) makes the YUV. "One that probes HDR or BT.2020 is not converted to BT.709: FFmpeg's own
  conversion makes its YUV, as before" (#496, above) holds for not converting to BT.709, but says
  nothing of the matrix that conversion uses, which is not the one tagged. Measured on 6.1.1 with
  a gbrp10le FFV1 source of C03028 tagged bt2020/smpte2084 and no matrix: `stabilize.py`, `fit.py
  --fps 30`, `denoise.py` and `crop.py` alike write HEVC tagged bt2020nc that decodes, by its tag,
  as 196/52/35, and as 192/47/39 (the source) with BT.601. The same source tagged `gbr` (FFmpeg's
  own tag for RGB) fails every re-encoding tool of `tests/sweep.py` (`kind: ffmpeg`: the line
  passes `-colorspace gbr`, which no encoder option parses). The fix belongs to the HDR line of
  every tool (name the BT.2020 matrix in the conversion and tag `bt2020nc` for an RGB picture),
  with `fold_bt709_matrix()` and the alpha line's #496 rule to change with it; not done in a
  stabilize change, where a matrix of its own would be a second convention.

## After 3.9.0 — caches read in a dry run and stored after the inputs changed (#540)

- **A batch dry run serves a cache hit as the real run does, and its summary says those cuts apart.**
  A dry run without `--force` served an entry a real run had stored: its row (`cached: true`)
  carries that run's measured `cut_reencoded` and no `cut_possible_reencode_reason`, and the
  summary line counted those calls as planned re-encodes and pointed at the field the row lacks.
  Planning the item instead was tried and not kept: its last step meets the output the earlier run
  delivered and is refused `output_exists` without `--overwrite`. Which earlier deliveries a run may
  replace is known per process, so a real `--force` run is refused the same way. The real run serves
  the entry and never meets that refusal, so a planned row would show a failure the real run does
  not have. The dry run therefore reports what the real run does. The line counts the planned calls
  (`cut_possible_reencode_reason` on those rows) apart from the calls of rows a real run serves from
  the cache, as the run that stored them measured them. `cut_stream_copy` counts both, as a real
  run's does. Such a row's `verified` is the stored run's, not false: the contract's "false under
  --dry-run" now names that exception, and the contract's dry-run line for batch says that a served
  item runs no step. `render.py --dry-run` with `--cache` already did the same: a stage it would
  serve is listed in `cache.would_hit` and is not run, and `cache_lookup()` returns before it
  replays the stored result, so nothing a real run measured is shown as planned. Code:
  `batch.main()` (the summary). Test: `test_a_batch_dry_run_says_a_cached_row_s_cuts_apart_from_its_plans`.
- **A render stage is stored only under the key its inputs still have.** `sh()` made the stage's key
  before the child ran and stored the artifact under it after. A `--brand` logo or font, or any
  input file, changed in between was drawn and stored under the old file's key, and putting the old
  file back (a copy that keeps its mtime) served the new one. The key is now made again when the
  stage ends, from the same arguments, hashing the same files it hashed before the stage, so a file
  the stage itself writes beside its output does not count. When it differs, nothing is stored and a
  `cache_inputs_changed` skip names the stage; the next run makes it again. The check is the key
  at the stage's two ends: an input changed and put back before the stage ends, with the same
  fingerprint, is not seen (the child may have read the changed file). This is the rule
  `batch.py`'s `store()` follows since #537. Code: `render.sh()`, `cache_key(files=)`. Test:
  `test_a_render_stage_whose_brand_logo_changed_while_it_ran_is_not_cached` (a hook in
  `run_tool()` rewrites the logo before the real `overlay.py` child starts).
- **The sweep.** The caches that persist between runs are `batch.py`'s item cache and
  `render.py --cache`; both are now read in a dry run as the real run reads them, and both store
  under a key made after the work. Seen and not changed: `verify.py` and `proxy.py` keep no cache.
  The ASR model files under `~/.cache` are downloads, not stored results. The rest are memos that
  live for one process and store no artifact: `cut.py`'s keyframe landings and packet reads (keyed
  by path), the ffprobe banner, the owned-files snapshot, and the font and emoji lookups. A file
  replaced while one process runs is outside what they claim.

## After 3.9.1 — a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#538)

Measured on `make_vfr_flash_beep()`'s clip (30 fps with two runs of six frames dropped, 27 fps on
average; flashes and beeps every second from 0.5 s) and `make_flash_beep()`'s constant 30 fps one,
FFmpeg 6.1.1 only; 7.1, 8.0.1 and 9.0.2 run the tests in CI. The two items "After 3.8.21" left
with their own cause.

- **A conform followed by an output-side seek lays its grid from the seek** (#538). `cut.py`'s
  re-encode (plain and `--accurate`, which a VFR source takes either way) seeks a margin of up to
  a second early and drops it with an output `-ss`, and `fit.py --method trim --from-center` does
  the same. The `fps` filter ahead of that seek laid its grid from the first decoded frame on a
  time base of one frame, so the seek landed between two slots and `-fps_mode cfr -r` rounded the
  picture again: every flash of the VFR clip came 24 ms after its beep at `cut.py --start 0.45`,
  33 ms at `--start 0.2`, and 24 ms (37 ms at `--duration 3`) through `fit.py --method trim
  --from-center`, against 18-19 ms for the uncut clip. `cfr_filter(meta, seek=m)` moves the
  picture so the seek is its 0, conforms it with `start_time=0` (a frame takes the slot its
  time rounds to and is shown until the next frame's slot; the last frame before the seek fills
  the slots up to the first one after it, the earlier ones are dropped), and moves it back on a
  microsecond time base, so the seek lands on a slot and slot k is the source's time start +
  k/27. That is the `fps` filter's rounding of timestamps, not a search for the nearest frame:
  cut at 2.2, inside a gap, slots 0-2 show the frame of 2.067 although 2.3 is nearer slot 2
  (measured with numbered frames, #549 review). From the cut: -13 ms at `--start 0.45` and `--from-center` 3.1, -4 ms at
  `--start 0.2`; `--start 1.45` and `2.2` (a whole second's margin, and a start inside a gap)
  measured -13 and -4 ms before and after. The frame counts are unchanged (96, 103, 69, 49, 84).
  The setpts after the conform leaves its frames no duration from FFmpeg 7.0; the encoder line's
  `-fps_mode cfr`, which cfr_args() always gives with this filter, sets each to one frame (by
  reading FFmpeg's sync code, not run here: CI runs it). A seek of 0 (a cut from the start, `fit.py
  --method trim` from the start) keeps the plain filter. Not changed: `fit.py --method trim
  --from-center --fps R` on a VFR source (24 ms at `--fps 27`, -8 at 24): its rate filter is the
  caller's and the encoder line carries no `-r`, so a setpts after it would leave FFmpeg 7+
  writing a rate it no longer knows; a constant-rate source's cut is not conformed and starts on
  the first frame at or after `--start` (17 ms on the 30 fps clip, decided in `cut_one()`).
  `cut.py --segments` conforms after its concat, from 0, and was already within half a frame.
  Code: `decision.cfr_filter()`, `cut.cut_one()`, `fit.main()`. Test:
  `test_a_variable_rate_cut_lays_its_grid_from_its_start`.
- **A VFR picture is conformed before a hold or a pad at its start, and the hold or padding is
  whole frames of the delivered rate** (#538). `tpad`'s start pad passes its input's end on
  without the pad, and an `fps` filter after it ended the picture at its last frame's start:
  `freeze.py --at 0 --hold 1` and `pad.py --start 1` wrote 134
  frames of the VFR clip's 135, the picture 37 ms short of its sound; a 30 fps clip through
  `tpad,fps=30` writes 149 of 150 the same way, but a constant-rate source is not conformed. A
  stop pad ends on its own clones and was not affected (`pad.py --end`, a hold at the end). The
  conform now comes first, `tpad` clones or pads `round(T * R)` frames of the delivered rate R
  (at least one for a hold), and the sound waits as long as they last (`n / R`, in samples), as a
  hold inside the clip does ("After 3.8.21"): 135 frames for `--hold 1` and `--start 1`, 122 for
  0.5 (14 frames, 0.519 s), 109 for `--hold 0.05`, every flash 18-19 ms after its beep. This
  changes one sentence "After 3.8.14": "`pad.py` conforms right after `tpad` ...: in front of it
  the padding was rounded to the 27 fps grid on top of the frames' own rounding (37 ms late)". The
  37 ms was against a sound delayed by `--start` itself; delayed by the padding's own frames the
  sound moves with the picture, and flash minus beep is the grid's 18-19 ms (it was 0 ms at
  `--start 0.5`, by the rounding, with the last frame lost). The conform is now ahead of the drawn
  chain, so a maskedmerge never meets it (#512's reason for keeping it inside). `--start 0.5` thus
  pads 0.519 s on the 27 fps output, as a constant-rate source pads whole frames of its own rate
  (`tpad_length`), with the same `notes` line. Code: `freeze.main()`, `pad.main()`. Tests:
  `test_a_variable_rate_hold_or_pad_at_the_start_keeps_every_frame`, the `pad` and `pad-colour`
  rows of `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`.
- **Swept for the classes "a conform followed by an output-side seek" and "a conform after a
  filter that passes its input's end on early".** `python3 tests/sweep.py VFR --baseline CFR`
  printed no differing row, before and after (the defects are in the output, not in what a tool
  says). Every output-side `-ss` in `scripts/` was read: `cut.py` and `fit.py` are the two after
  a conform; `sync.py --trim-second` does not conform a VFR second file; `_smartcut.py` does not
  run on a VFR source (reason `vfr`). `tpad`'s start pad is used by `freeze.py`, `pad.py` and
  `sync.py`, which has no conform. Measured on both clips: `pad.py --end` and `--start --end`,
  `freeze.py` at the end, and `fit.py --method trim` from the start were already right.
