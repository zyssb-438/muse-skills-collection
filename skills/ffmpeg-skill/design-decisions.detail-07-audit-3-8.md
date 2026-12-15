# Design decisions — detail 07: After 3.8.5 — a flag value the tool cannot honour is refused (audit group: out of range, contradictory, ignored) … After 3.8.12 — issue #459: audio, sync, multicam, scenes and waveform

Detail for [docs/design-decisions.md](docs/design-decisions.md). The 3.8.5–3.8.12 audit groups: unhonourable flag values, dry-run contract, render/batch/sequence, grouped issues, captions/text, compositing/time/edges, frame/sample windows, cut points, audio/sync/multicam/scenes/waveform.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 3.8.5 — a flag value the tool cannot honour is refused (audit group: out of range, contradictory, ignored)

- **`--timeout` is 0 (no limit) or a number of seconds a run can wait for; anything else is
  refused.** A negative `--timeout` used to be read as 0, which silently removed the limit, and a
  value whose wait did not fit `poll()`'s C int of milliseconds (2147483 s; `1e8` and `1e300`
  both did not) raised OverflowError once the child was running. The flag is a request, so it is
  refused (`kind: input`); `FFMPEG_SKILL_TIMEOUT` is ambient, so a negative or too-long value
  there keeps being read as 0 with the `timeout_env_invalid` warning. The bound is `MAX_TIMEOUT`,
  500000 s (about 5.8 days), so that the outer ceiling of 4x plus 60 s a sibling run or an MCP
  dispatch gets stays inside that wait; a job longer than that passes 0. Measured on Linux with
  Python 3.11 only. `child_limit()` gives no ceiling for a
  per-call value outside it (the MCP `timeout` key): the child refuses that `--timeout` itself.
  Code: `_common.runner.MAX_TIMEOUT`, `apply_common()`, `_read_env_timeout()`, `child_limit()`.
  Test: `test_a_timeout_no_run_can_wait_for_is_never_an_overflow`.
- **A numeric flag's range is checked in the tool that owns the flag, with `die()` in prose.**
  There is no shared range table: the bound is the filter's or the layout's, and the message
  names it (`-I/--lufs must be -70..-5 LUFS (loudnorm's range), got 5`). Values that still mean
  something are kept: `fit.py --aspect 0:9` is "no aspect" (decided under 2.1.0, above),
  `graphics.py --from 0` counts down from 0, `silence.py --min-silence 0` and `caption.py --gap 0`
  run. Not range-checked here, and left as found: `silence.py --threshold` and `scenes.py
  --threshold/--ratio/--min-scene` with any sign, `overlay.py --margin` below 0, `sync.py
  --step-ms/--fine-ms` of 0 or less, `metadata.py --scene-threshold` outside 0..100.
  Test: `test_a_number_outside_its_range_is_refused_before_ffmpeg_runs`.
- **A parameter of a switch that is off is refused by comparing it with its default.** This is
  the rule `audio.py --duck-*` already had, extended to `--music-*`, `--effects-volume`,
  `--denoise-strength`, `scenes.py --max-scene` and `waveform.py --color/--waveform-mode`. A
  caller who passes the default value explicitly is not refused; argparse cannot tell the two
  apart without a sentinel default, and the value asked for is then the value used.
- **`audio.py --voice` and `--denoise` combine.** The synopsis listed them as alternatives and
  the code let `--voice` win. `light` gets the denoise after its highpass; `medium` and `strong`
  run their own stage at `--denoise-strength`. `--voice medium --denoise` at the default strength
  writes the chain `--voice medium` writes. Code: `audio.voice_chain()`. Test:
  `test_voice_with_denoise_denoises_at_the_strength_asked`.
- **`overlay.py --video --fade` is refused, not implemented.** The image layer's fade is
  `fade=alpha=1` on an RGBA still; the video layer is composited in YUV with its own conversion
  rules (#333, #496), and a fade there is a feature with its own colour tests, not a fix. The same
  holds for a `render.py` overlay entry with `video` and `fade`.
- **A template pack refuses the flags of one render and forwards `--audit-log`.** `--stop-after`,
  `--cache`, `--from`, `--work`, `--keep` and `--export-timeline` name one render's stages, work
  folder or timeline; a pack is several full renders, and sharing them was never built.
- **In a multi-track `--mode mux`, `--offset` is every track's and `--min-duration` is the first
  track's.** An offset corrects the sync of the file, so it shifts each added `--srt`;
  `--min-duration` lengthens the first track's cues only, so the others keep their own lengths and
  the result says so in a note. (As written for 3.8.6 this said wrapping and `--max-lines` were
  computed for the first track at the burn-in size; after 3.8.7 no muxed track is wrapped or split,
  see the next section.) Test: `test_offset_shifts_every_track_of_a_multi_track_mux`.
- **`cropdetect.py --limit 1` is written as the top pixel code of the source's bit depth**, since
  FFmpeg reads a limit of 1 or more as a code. Test: `test_cropdetect_limit_1_is_the_top_of_its_range`.
- **A `batch.py` recipe's unknown key is refused**, as `render.py` refuses a project's
  (`check_keys()`): a recipe has no comment key. Test:
  `test_a_project_or_recipe_value_no_stage_reads_as_written_is_refused`.

## After 3.8.6 — the contract says what a dry run decodes, and a pending input has no length (#466)

- **`probe` is `analysis_only` under `--dry-run`.** It was `none`, with the note that ffprobe
  still runs, because it writes nothing either way; but `none` is the promise that no ffmpeg runs,
  and `--analyze` decodes the first 20 s of each video input with ffmpeg to sample picture levels,
  under `--dry-run` too (audit A193). The levels are measured, not skipped: a dry run of a
  read-only tool that measures is the measurement, as for `check`. Without `--analyze` only
  ffprobe runs, and the fake-ffmpeg test still checks that. Code: `_contract.DRY_RUN_ANALYSIS`.
  Tests: `test_every_tool_that_decodes_under_dry_run_is_in_dry_run_analysis` (a `probe
  --analyze` case, and no exemption for `probe`), `test_dry_run_never_runs_ffmpeg_and_writes_nothing`.
- **`graphics.py --dry-run` on an input an earlier step writes plans to a stated placeholder
  end.** With no `--end`, a graphic ends at the clip's end, and a pending input's probe stub says
  0 s, so the plan refused "--end must be after --start" where `overlay.py` (whose default end is
  open, `gte(t,start)`) plans the same input (audit A202). Its templates animate towards the end
  (fades, the lower third's slide-out, the progress bar, the countdown's steps), so the plan needs
  a number: `--start` plus `PENDING_PLACEHOLDER_SECONDS` (10 s), with a `notes` line saying the
  length is unknown and a real run ends the graphic at the clip's end. An `--end` the caller gives
  is used as given. Not changed here: the same 0 s stub still makes `silence`, `crop`, `freeze`,
  `loop`, `redact`, `speedramp` and `multicam` refuse a dry run on a pending input (swept on
  FFmpeg 6.1.1 and left for a fix of their own). Code: `graphics.main()`. Test:
  `test_graphics_dry_run_plans_on_an_input_an_earlier_step_writes`.

## After 3.8.7 — render.py, batch.py and sequence.py, the audit's remaining findings (#458)

- **A cache key reads a file's modification time in nanoseconds, not its every byte.**
  `batch.file_key()` (render.py's `--cache` uses it too) is the name, size, mtime and first and
  last MiB. The mtime was whole seconds, so a same-size rewrite of the middle within one second
  kept the key and the old output was served as cached (A277). It is `st_mtime_ns` now, the
  identity "An output is identified by size and modification time" already settled on (2.24).
  Still not seen: a rewrite whose mtime is set back (`touch -r`, a copy that keeps it) and a
  filesystem that stores whole seconds (FAT two). A full hash would read every source on every run
  and `--watch` pass; `--force` is the answer for those. Every key written before changes once, so
  the first run after the change runs every item and stage again. A project recipe's key also
  covers every file the project names (render.py's `project_input_files()`, the clip each item
  replaces left out: A80), read on every pass of `--watch` (A81). The chapters file an inline
  chapters list writes is keyed by its content (`render.CONTENT_KEYED`), since a new run writes it
  anew (A100); the chapters stage then hits when the delivery under it came from the cache (a
  hardlink keeps the artifact's mtime) and misses when it was copied without an export stage.
  Code: `batch.file_key()`, `recipe_key()`, `project_files_key()`, `render._content_hash()`.
  Test: `Issue458Tests.test_a_cache_key_changes_with_every_file_the_output_depends_on`.
- **render.py's work directory belongs to one run; an explicit `--work` replaces only render's own
  unchanged stage files.** The default directory is `mkdtemp()` beside the output
  (`<output>_work_<pid>_<random>`): named by the PID alone and reused with `exist_ok`, a later run
  that drew the same PID adopted and then deleted an earlier run's kept preview (A77). With
  `--work DIR`, the stage files a render wrote are recorded with their identity (size, mtime_ns,
  inode, device) in `DIR/.ffskill-render-stages.json`; a later render with the same `--work`
  passes `--overwrite` to the stage whose output is one of them and still that file, so a re-run
  is not refused on its own intermediates (A98). That is the overwrite rule's "a path this same
  run wrote" extended to an earlier render of the same directory; a file edited, replaced or not
  written by render there is refused as before, and nothing in `DIR` is ever deleted. A stage's
  sidecar (caption.py's `.ass`) is replaced with it under that `--overwrite`. A `--dry-run` writes
  its chapters list to a temporary directory and removes a `--work` it had to create, `--keep` or
  not (A99). Code: `render.own_stage_files()`, `_earlier_own_stage_file()`. Test:
  `Issue458Tests.test_the_work_directory_belongs_to_one_run`.
- **An output is named for the container that is written into it.** batch.py names a `.webm`
  source's output `.mp4` unless the recipe sets `ext`, the #415 `default_output()` rule: every WebM
  item of a re-encoding recipe was refused `output_container_codecs` (A83). A recipe whose last
  step keeps WebM (a stream copy, `export.py --preset vp9-alpha`) sets `"ext": "webm"`. render.py
  without an export stage copies the last stage's file, so an output named for another container
  than that file's (`.webm`, `.mkv` for an MP4 intermediate) is refused, `kind: input`: before the
  first stage when the last file is certainly an intermediate, at the copy when it may be the
  source itself (one uncut clip); the MP4 family (`.mp4`, `.mov`, `.m4v`, `.m4a`, `.3gp`) counts as
  one container (A84). It is not converted: an export stage is the conversion. `sequence.py --dir .`
  (or `..`) names its default output after the folder's resolved name, beside it (A108).
  Code: `batch.final_path()`, `render.refuse_copied_container()`. Test:
  `Issue458Tests.test_an_output_is_named_for_the_container_it_holds`.
- **Caller text is made to fit the file it is written into, or refused where the change would be
  silent.** A chapter title in an inline `chapters` list that holds a line feed, carriage return or
  NUL is refused (`kind: input`): metadata.py's chapters file is one `TIME TITLE` per line, read as
  text (a CR ends a line), and FFmpeg ends a title at NUL, so `"Intro\n0:01 Evil"` was two
  chapters, verified (A260); metadata.py refuses a NUL in a `--chapters` file too. Other control
  characters and U+2028 reach the chapter as they are, as metadata.py keeps them. In an EDL, every
  name (the title, clip names, SOURCE FILE, LOC titles) has each line break and control character
  replaced by a space, since CMX 3600 has no escape (A261); FCPXML replaces the characters XML 1.0
  cannot hold. In the pack table a file name is one line with `|` escaped as `\|` (GFM), which
  `report.py --pack` reads back (A263). A JSON file with a lone UTF-16 surrogate escape is refused
  where it is read (`parse_json()`: every project, recipe, brand, plan and transcript), since no
  file, argument or stdout can encode it (A264). Code: `render.validate_project()`,
  `timeline._edl_text()`, `timeline._xml_text()`, `render.md_cell()`, `report.md_cells()`,
  `runner.parse_json()`. Test: `Issue458Tests.test_caller_text_cannot_add_lines_to_a_file_render_writes`.
- **An EDL refuses what CMX 3600 cannot number, and its source timecode wraps at 24 h.** More than
  999 events (the three-digit field: A265), or a record that would run past 24:00:00:00 from its
  01:00:00:00 start, is a `kind: input` refusal naming `.fcpxml`/`.otio`. A source timecode wraps
  at midnight as the media's own does (`_tc_label()`, the day `output_timecode_args()` counts):
  23:59:59:00 plus 2 s is 00:00:01:00, not 24:00:01:00 (A266). Code: `timeline.to_edl()`. Test:
  `Issue458Tests.test_an_edl_refuses_what_cmx_3600_cannot_number`.
- **`batch.py`'s glob matches without regard to case, on every platform.** `"*.mp4"` found
  `GOPR0001.MP4` on macOS and Windows and nothing on Linux, where the batch completed with
  `total: 0` and no note (A82). Each letter outside a `[...]` class is matched in either case
  (`caseless_glob()`; `pathlib`'s `case_sensitive=` needs 3.12); a class keeps its letters, and
  two sources that then reach one output name are refused by the case-folded collision check that
  already existed. A glob that matches nothing is a note. Test:
  `Issue458Tests.test_render_and_batch_do_what_their_flags_say`.
- **The rest, in the same test.** `--stop-after export` stops after the delivery (the chapters and
  check stages do not run, and a `check` it never reads is not read: A87). An executed plan reports
  its output as an absolute path (A96). `--export-timeline` probes each file once (A267).
  `--list-templates` and `--init` print a JSON document under `--json` (A102). The audiogram
  template takes `$BRAND` and draws `$TITLE` as the youtube template does, a lower third from 1 s
  to 6 s; `$TITLE` is not put inside the audiogram block, since a block whose placeholder has no
  value is dropped whole (A90). A pack writes into the directory of `-o`, which the reference now
  says (A86), and the reference lists the ten presets that turn `normalize` on and no `--codec`
  (A103); `examples/brand.json` lost a `loudness` block no tool reads (A107).

## After 3.8.8 — four old grouped issues, item by item (#402, #403, #404, #429)

- **A command that names an encoder or a filter the build lacks is refused in `run()`, not tool
  by tool.** #402 listed some twenty tools; the cause they share is that nothing looked at the
  command before ffmpeg did, so the dry run completed. `_check_build_components()` reads each
  ffmpeg command `run()` is given, as built: `-c:v`/`-c:a`/`-c:s` values after the last `-i` (one
  before an input picks a decoder), each only for a stream kind the output keeps (ffmpeg opens an
  encoder per output stream, after selection: `-an`/`-vn`/`-sn` drops the kind, and `_an_input_has()`
  finds an input file without it, so `cut.py --accurate`'s `-c:a aac` on a video-only source needs
  no AAC; a `-filter_complex` graph, a lavfi or unreadable input counts as carrying it, and explicit `-map`s
  are not read), and the filter names of `-vf`, `-af`, `-filter:v`, `-filter:a`,
  `-filter_complex` and `-lavfi` (`graph_filter_names()`: split at `,` and `;` outside quotes and
  escapes, labels dropped). It is `kind: ffmpeg` with `reason: encoder_missing` /
  `filter_missing` and `details: {name}`, what the failed run already carried, so a caller keyed
  on those sees the same refusal earlier; `--codec av1`/`prores` keep their own `missing_tool`
  refusal, which is decided before a command exists. Left out on purpose: a `*_videotoolbox`
  or `*_nvenc` encoder (`--hw` has its own platform check and CPU retry), `copy`, a lavfi input and a
  `-filter_complex_script`, every `run_analysis()` measurement (`loudness.measure()`'s loudnorm
  pass among them, which still fails in ffmpeg on a build without the filter; several callers take a failed
  reading as "no reading": cropdetect's windows, `probe.py --analyze`; the others now carry the
  cause through `ffmpeg_failure_extra()`), and any list that could not be read (an empty list
  proves nothing; the read for this check is quiet and records no `ffmpeg_list_unreadable`).
  `stabilize.py` asks for its two filters with `require_filter()` because its first pass is a
  measurement. Not done: `render.py` still finds a missing drawtext at the stage that needs it,
  after the earlier stages ran (its `--dry-run` finds it); `look.py` has no fallback for an HDR
  source without zscale, so `report.py` has no HDR sheet there; `caption.py --mode mux` is still
  listed as needing the subtitles filter and libx264, because `required` describes the default
  mode and moving them would make doctor call a build usable on which the default fails. Tests:
  `BuildComponentPreflightTests`.
- **`audio_tracks_dropped` stays unreported under `--dry-run` outside `cut.py`.** It is the
  comparison of the first input with the written file ("Not compared: ... a dry run", above);
  `cut.py` reports its own from the plan.
- **Under `--dry-run`, `probe(role="output")` is the stub whether or not a file is at the path.**
  With `--overwrite` and an earlier run's file there, a dry run read that file as its result. `cut.py`'s `output_duration` is `null` in a dry run, as the contract said. Not done:
  `cut.py --dry-run` still plans `mode: copy` for a copy the real run re-encodes when it lands
  past `--tolerance`; where a copy lands is only known by making it. Tests: `DryRunOutputTests`.
- **`cropdetect.py` measures at `round=2` and rounds a detected crop itself** (`round_rect()`,
  the filter's own arithmetic, `--round 1` read as 16 and an odd value doubled as the filter
  reads them), so a picture that reaches every edge is the frame, unrounded.
  Test: `test_cropdetect_reports_a_bar_free_frame_as_the_frame_whatever_round_is`.
- **`probe.py --analyze` makes no Log guess about an HDR stream**: `looks_like_log: null`,
  `reason: not_measured: ...`; the numbers stay. Test:
  `test_probe_analyze_does_not_call_an_hdr_stream_sdr`.
- **A verification step with no expected value carries no `provenance`.** The field says where an
  expected value came from; the `decode` step (does every stream decode) and export's
  `key_fill_pair` (the two written files against each other) have none, and wrote `measurement`
  and `output_measurement`, values the schema's enum does not have. Dropping the field, not adding
  a value, keeps the enum's meaning. Test: `test_every_provenance_a_tool_writes_is_one_the_schema_lists`.
- **`--emoji mono` on a build whose libass draws colour reports `mode: color` on the libass
  route.** `mono` and `color` build the same text, so nothing makes the glyph monochrome there; the
  result says what is drawn and warns (`emoji_mono_drawn_in_colour`). `graphics.py` sends `color`
  through libass as it sent `mono`; with `--text-render drawtext` nothing draws them, so the mode is
  `none`, they are stripped with `emoji_not_drawn`, and no colour warning is given. Tests:
  `EmojiClaimTests`.
- **`caption.py --text` refuses a file that starts as WebVTT, ASS or JSON**, naming `--srt` for
  WebVTT and `--ass` for ASS/SSA. The JSON refused is an object, or a non-empty array whose first
  element is an object or an array; an array of plain values (`["hello"]`) is cue text, as is a
  first line in brackets that is not JSON (`[Music]`). `metadata.py --chapters` drops one
  separator (`-`, a dash, `|`, `:`) followed by a space from the start of a title. `join.py
  --list` refuses concat directives rather than applying them (the argument-free `stream` too; a
  line that names a file that is there is a path): a trim is `cut.py`'s job, and a
  list that trims would otherwise join untrimmed files. `color.py --lut` checks a `.cube` for
  what lut3d needs (`LUT_3D_SIZE`, size^3 rows starting with three numbers) and leaves the other
  LUT formats to ffmpeg. `--image` (overlay, waveform) takes what the image demuxers read; a
  video or a GIF (one frame or many) is refused, as `-loop 1` always refused it, and `waveform.py` reads the plate under `--dry-run` too. `silence.py --words`
  warns about timings past the input rather than refusing: a transcript longer than a trimmed
  input is a caller's choice. Tests: `WrongFormatFileTests`, `WordsFileTests`.
- **Seen, verified and left for their own change** (the first four are fixed in the #510 section
  below): `broll.py --insert` with a still shows it for
  one frame (the input has no `-loop 1`); `--font-file` given a file that is not a font draws a
  fontconfig fallback with `font_used.substituted: false` (FFmpeg 6.1.1); unknown keys in a
  `--brand` file are ignored; `report.py --pack` takes any Markdown with a table;
  `independent_measurement` is in the provenance enum and no step writes it; and the four items of #429 (a step that writes without `{out}`, caption sidecars in
  a batch, placeholder side inputs in the cache key, Ctrl-C during a render stage), each of
  which changes the contract.

## After 3.8.9 — captions and text drawing (audit #457, #505)

- **A muxed subtitle track is neither wrapped nor split, and `--max-lines`/`--wrap` are refused
  with `--mode mux`** (A55). A soft track is drawn by the player at a size this run does not know;
  wrapping it at the burn-in size (24 of 288 lines) turned one cue on a 360x640 video into three
  consecutive cues of two words each. `--offset` and `--min-duration` still apply. A layout flag is
  recognised by its default (`--max-lines 2` and `--wrap phrase` given explicitly are accepted), as
  the 3.8.5 section's flags are. Code: `caption.main()` (`lay_out`). Test:
  `test_a_soft_subtitle_is_not_wrapped_at_the_burn_in_size`.
- **Word timings move with `--offset`** (#505). `--offset` exists because a transcript runs early or
  late against the sound, and the word timings come from the same transcript, so they are shifted
  by the same amount, for an `--srt` sidecar and for `--transcribe`. Word timings that are absolute
  to the media and must not move are not supported; a caller who has them passes no `--offset`.
  Code: `caption.shift_words()`. Test: `test_caption_karaoke_keeps_source_word_timings_after_srt_layout`.
- **The karaoke highlight waits for the first word** (A59). With real word timings the silence
  between the cue's start and its first word is an empty `\k` syllable (`sweep`) or an event with
  no active word (`word`); the energy and even splits have no lead and share the cue from its
  start, as before. Code: `caption.word_durations_from_timings()`. Test:
  `test_karaoke_waits_for_the_first_word_and_moves_with_offset`.
- **Under `--karaoke-style word`, `--animate` is one envelope spread over the word events** (A57).
  Each event gets the part of the cue's fade that falls inside it, as a `\fade` started at the
  alpha the event before ended on; a pop and a slide are carried on from where they are at the
  event's start (`\fscx` at the interpolated scale, `\move` from the interpolated point, `\pos`
  once the slide is over). A whole-cue event keeps the exact override it had, so `sweep`, a
  one-word cue and a run without karaoke write the ASS they wrote. The issue's simpler proposal
  (`\fad(in,0)` on the first event, `\fad(0,out)` on the last) left a step in the alpha when the
  first word is shorter than the fade-in, which this does not. Code: `caption.animate_fx()`. Test:
  `test_word_karaoke_takes_one_envelope_across_its_word_events`.
- **`--animate slide` ends on the line's own anchor** (A56): `--position`, a cue's `{\anN}` and the
  Style's MarginL/MarginR/MarginV, which is where libass draws the line without the slide; it
  rises 30 script lines into place for every position, as it did at the bottom. The bottom-centre
  slide with symmetric margins writes the `\move` it wrote. Code: `caption.line_anchor()`. Test:
  `test_animate_slide_ends_where_the_line_is_drawn_without_it`.
- **An SRT burn whose cue text holds `{...}` goes through the generated ASS** (A68). ffmpeg's SRT
  reader removes `{\...}` blocks itself and passes `{curly}` on to libass, where it is an override
  block and nothing of it is drawn; the generated-ASS route draws the braces and their text, so
  that route is taken, as an emoji overlay takes it, and a note says so. A cue with only `{\...}`
  blocks or a MicroDVD `{y:i}` code stays on the SRT route (ffmpeg removes those as markup, which
  `text_unchanged` does not count), and on the generated-ASS route a `{\...}` block in the same cue
  is drawn as text, as the 1.15.0 entry decided. Code: `caption.SRT_HIDDEN_BRACES_RE`. Test:
  `test_an_srt_burn_draws_the_text_in_braces`.
- **The kinsoku joins are phrase mode's** (A54). The first fill joins a no-line-start character
  (now including the fullwidth `，；：．`) to the atom before it and a no-line-end one to the atom
  after it, so the greedy fill can no longer open a line with `、` or `，` where no later pass
  reconsidered the break, and the orphan and weak-line passes move such a mark down only with the
  character it closes. A break after `，；：` is preferred as one after `、` is (it also settles the
  case where the other break would open a line with a particle). `--wrap measured` keeps 1.15's
  fill, so an older split still reproduces, and `phrase_breaks` still counts against it. Where no
  allowed break fits, a forbidden one is still taken: a bracketed run wider than the line, a line
  of about 3 em, two such characters in a row (`。ょ`). Measured on random kana and Han strings at
  4 to 12 em, not on a corpus. Code: `_common.wrap._kinsoku_atoms()`. Test:
  `test_no_line_opens_with_punctuation_that_may_not_start_one`.
- **`font_used.file` under `--bold` is the face `fc-match FAMILY:bold` names** (A70): what libass
  asks fontconfig for, the bold face where the family has one and the regular face (emboldened by
  libass) where it does not. Not measured from libass itself, and not on Windows, where nothing is
  resolved for libass. `graphics.py --template meme` draws its lines bold on the ASS route and
  reports the regular face; that is left for its own change. Code: `_common.fonts.font_choice()`.
  Test: `test_font_used_names_the_bold_face_libass_draws`.
- **In a burn, `--language` is a hint and is not checked as a track tag** (A71). It picks the
  script's font and the wrap's rules, both of which read `ja_JP` as `ja` (the wrap split on `-`
  only until now); a value neither knows changes nothing, as an absent one does. Only `--mode mux`
  writes it into the file, so only there is it refused when it is not a language code, under its
  own name, for an `--srt` track and a `--text`/`--transcribe` one alike. Code: `caption.main()`
  (`tagged_by_language`). Test: `test_language_is_a_track_tag_only_where_there_is_a_track`.
- **The emoji placeholder restores what it changed, not the Style** (A69): the four alphas (the box
  colour's at the Style's own value) and a letter spacing of 0. `{\r}` also dropped the pop, a
  per-cue `\fs` and a cue's `<i>`/`<b>`/colour for the text after an emoji. Code:
  `_ass_overlay.emoji_placeholder()`. Test: `test_the_emoji_placeholder_keeps_the_lines_own_animation`.

## After 3.8.10 — compositing, time and edge inputs (#460, #461)

- **A printed command that names a file the tool removed is a record, not a rerunnable line.**
  A concat list, an ffmetadata file, a drawtext text file, a two-pass log or a render stage's
  intermediate is written for the run and removed when the tool exits, so the line in `commands`
  that names it cannot be pasted and run again (audit A238). Keeping those files would leave a
  temporary directory behind every run; the README and the contract's `commands` description say
  which lines are records instead. Code: the tools' temp directories (`tempfile.mkdtemp`). Test:
  `test_printed_commands_say_which_name_a_removed_temp_file`.
- **A rectangle at an odd `--x`/`--y` is exact in luma; the chroma pair on its odd edge is
  shared.** `redact.py` takes its patch with `crop=...:exact=1`, gives it a transparent first
  column/row where x/y is odd and puts it at the even position before it (`overlay` places a 4:2:0
  input on the chroma grid), so no luma sample outside the rectangle changes and every one inside
  it is redacted (audit A170). A 4:2:0 chroma sample on that edge covers a pixel inside and one
  outside, and is half mixed: there is no exact answer at that resolution. `crop.py` cuts with
  `exact=1`, so the rectangle written is the one asked for. `overlay.py --position X,Y` and
  `fit.py`'s computed crop offset still landed on the even position before an odd one (10,12 for
  11,13, measured on 6.1.1); both are exact since #512 (the "After 3.8.11" section). Code: `redact.main()`, `crop.main()`.
  Test: `test_an_odd_rectangle_is_taken_and_redacted_where_it_was_asked`.
- **A hold of the last frame keeps the subtitle track.** `freeze.py` with no `--at` (or an `--at`
  at the clip's end) appends frames past the end and moves no cue, so it keeps the track as
  `--mode extend` does; a hold inside the clip or at its start still drops it (its cues would fire
  early) and says so (audit A180). Code: `freeze.main()`. Test:
  `test_freeze_of_the_last_frame_keeps_the_subtitle_track`.
- **Matroska attachments travel only into Matroska, and a second picture is reported, not
  kept.** A subtitle track's fonts are attachments, which no `-map 0:s?`/`0:d?` selects; a tool
  that keeps the subtitles into `.mkv`/`.mka`/`.mks` now maps `0:t?` as well. MP4, MOV and WebM
  hold none, so there `source_carry` lists `attachments` dropped with the warning (audit A256). A
  second playable video stream is left out by every tool that writes one picture (they write the
  one `probe()` describes, `V:0`); `source_carry` lists `video_streams` dropped (audit A258).
  Neither is a refusal: the output is what was asked for, minus what the container or the tool
  cannot carry, said. An MP4/MOV chapter text track (read by FFmpeg as a data stream with the tag
  `text`) is never copied: the muxer writes one from the chapters it is given, and the copy was a
  stray data track with the old titles (audit A173). Code: `runner.carried_stream_maps()`,
  `emit.source_carry()`. Tests: `test_attachments_and_a_second_picture_are_kept_or_reported`,
  `test_a_chapter_track_is_not_copied_as_a_data_stream`.
- **`render.py` compares its output with a project's one source only.** Its stages run as their
  own tools, so it probes the source itself before it reports: a project whose clips are all one
  file, with no music, replacement or effects track, no video layer and no audiogram, gets
  `source_carry`; any other mixes sources, and is not compared, as for any tool with two (audit
  A255). The start timecode counts as kept when every stage that compared it kept it (a cut from
  1 s writes the label of the frame it starts on, not the source's), as dropped when one dropped
  it; a stage served from `--cache` replays the verdict its entry recorded. Code: `render.emit()`,
  `render.project_source()`. Test: `test_a_one_source_render_says_what_its_output_lost`.
- **`background.py --gradient` runs corner to corner at every angle.** C1 is on the corner the
  direction starts from, C2 on the opposite one; the `gradients` source is drawn on a square as
  wide as the frame's diagonal and the frame cropped from its middle, since `gradients` takes its
  two points only inside its own frame (a point below -1 is refused, one past the edge replaced by
  a seeded random one). Every angle outside 0-90 failed as `kind: ffmpeg` (audit A169), and inside
  it the far point lay past the frame, so the picture of `--angle 0`/`90` changes too. Code:
  `background.gradient_source()`. Test: `test_background_gradient_runs_corner_to_corner_at_any_angle`.
- **`memory_heavy` is keyed on the decoded frames held, about 2 GiB.** `reverse.py` and
  `loop.py --boomerang` hold every decoded frame; the estimate is width x height x the chroma
  planes (4:2:0 1.5, 4:2:2 2, 4:4:4 3, plus an alpha plane) x 2 bytes above 8 bits x the frames.
  reverse.py warned on a length above 60 s, so 30 s of 4K60 (about 21 GiB) went unwarned and 61 s
  of 320x180 was warned (audit A174). It is an estimate for a warning, not a limit: nothing is
  refused. Code: `decision.held_frames_bytes()`. Test:
  `test_reverse_warns_from_what_it_holds_not_from_the_length`.

## After 3.8.11 — a window, a start or a length on the frame or the sample it names (#470's open items)

- **A window on the picture is bounded half a frame from the frames it selects.** `overlay.py
  --start/--end`, `graphics.py`'s windows and `broll.py`'s cutaway wrote `between(t,{:.3f},{:.3f})`.
  At 30000/1001 frame 37 starts at 1.2345667 s, which `{:.3f}` writes as 1.235, past it, and `t`
  is a double that is not always the number the text reads as (the frame at 1.4 s of a 25 fps MP4
  is not `<= 1.400`). `window_expr(start, end, meta)` writes the bounds half a frame before the
  first frame at or after `start` and half a frame after the last frame at or before `end`, on the
  grid `grid_at_or_after()` counts on (`half_open` for an end that is the next window's start:
  the countdown's digits). A window of frames 37-67 (`--start 1.2345666 --end 2.2356666`) is on
  37-67; the text drawn by `drawtext` was on 38-67 and 31-59 for 31-60. With no grid (a dry run's
  pending input, a picture probe() suspects of a variable rate) the millisecond text stays. The
  bounds change for a window in whole milliseconds as well (`between(t,1.980000,8.020000)` for
  `--start 2 --end 8` at 25 fps): written at the frame's own time the text was the one that could
  go either way.
- **An overlay's window is in the layer's position, not in `enable`.** overlay's `enable` is
  evaluated on each frame either input hands over, the layer's next frame included, so a still
  looped at 25 fps or a 25 fps `--video` over a 30000/1001 picture was drawn on frames 36, 38-65
  and 67 for 37-67 (FFmpeg 6.1.1). `windowed_overlay_x(x, window)` writes `x='if(WINDOW,X,-w)'`,
  evaluated once per output frame with the main picture's `t`: the layer is off the picture
  outside the window. `overlay.py --image/--video` and every `graphics.py` layer (`overlay`
  boxes, the lower-third bar, the progress bar) are written this way; `drawtext` and `drawbox`
  see the main picture's frames only and keep `enable`. A fade's `alpha` keeps its millisecond:
  a fade-in is at 0 on its first frame either way. Not changed: `_common/emoji.py`'s PNG windows
  follow the cue of the line libass draws (`caption.py`, `graphics.py`'s ASS route), whose times
  are libass's own; bounding the PNG alone would split it from its line. Not measured.
- **`broll.py`'s cutaway is whole frames of the A-roll, and its sound starts with them.** The
  window is the A-roll's frames from its first at or after `--at` to the last before `--at` plus
  the length; B is cut from its first frame at or after `--from`, half a frame of its own early,
  for that many frames, and put on the A-roll's exact rate (`fps=30000/1001`, not `fps=29.97`).
  `--at 1.2345666 --from 1.2345666 --duration 1.0343666` at 30000/1001 was on frames 38-67
  showing B's 39-68 and is on 37-67 showing 37-67. B's last frame is held (`eof_action=repeat`)
  and the position takes it off: with `eof_action=pass` the last frame depended on where B's end
  fell against the window, and a window between two frames gained or lost one (`--at 0.5
  --duration 0.5` at 25 fps was 13 frames, 12 now, the frames that start in [0.5, 1.0)). This
  replaces the 3.8.3 entry's "delays a cutaway's sound by `--at`": the picture never started at
  an `--at` between two frames, the next frame did, and the sound ran ahead of it (`--at 1.001`
  at 25 fps: sound from 1.001 s, picture from 1.04 s). The sound is delayed by the window's first
  frame now (`adelay=1040|1040`), as both streams of a clip shift by one constant (#409); an
  `--at` on a frame writes the delay it did. A cutaway in which no frame of the A-roll starts
  (`--at 1.01 --duration 0.02` at 25 fps) is refused as `kind: input`: it would show nothing.
  Without a grid for the A-roll: the old text.
- **`broll.py --audio b` mutes the A-roll per sample.** `volume=0:enable='between(t,...)'` is
  evaluated once per audio frame: a window of samples 48000-95999 was muted over 48128-96255
  (1024-sample frames). `aeval='val(ch)*not(between(t,LO,HI))'` is evaluated per sample on the
  A-roll's clock, the bounds half a sample outside the window's first and last sample, and B's
  layer is padded or cut to the same count, so the A-roll is muted exactly where B sounds.
- **`fit.py --method trim` without sound counts frames.** It kept `-t {:.3f}`: 37 frames of a
  30000/1001 source were written as 38 under `-t 1.235`, and `--duration 1.0014` as 30 for 31
  under `-t 1.001`. `picture_output_t()` keeps the millisecond when it keeps the same frames as
  the target and writes half a frame before the first frame left out when it does not (`-t
  1.217883`). Not from the centre (the output's clock starts at the seek, between two frames) and
  not with `--fps`: the millisecond stays there. `--method speed` without sound is a sibling not
  changed: its retimed picture is regridded by the output's own frame-rate handling, which reads
  the graph's frame rate, and FFmpeg 7.0 changed what a `setpts` leaves of it
  (`frame_durations`); 6.1.1 writes 38 frames for a 37-frame target (3 s to 1.2345666 s at
  30000/1001), and 7.1 and 8 were not measured.
- **An SMPTE time at an NTSC rate is counted at the exact rate.** `parse_time()` divided the
  frame count by `fps` as probe() reports it, 29.97: `00:00:01:07` was 1.2345679 s, 1.2
  microseconds past frame 37, and a start read from it was the frame after. `ntsc_rate()` reads
  23.976, 29.97, 47.952, 59.94 and 119.88 (probe()'s three decimals, or an `@29.97` suffix) as
  N * 1000 / 1001, as `timeline.exact_rate()` does; every other rate is used as it is. Every tool
  that takes a time through `time_arg()` reads it so.
- **`fit.py --method speed` leaves a retimed track at the length `atempo` gives it.** Its output
  is laid down in windows placed by the content and comes out short or long (3 s of bursts to
  1.23425 s: 58368 samples for 59244; to 2.0 s: 95360 for 96000; a sine: 59232 for 59244;
  FFmpeg 6.1.1). Following the `atempo` chain with `conform_to_length(target, rate)` in `-af`,
  as `audio.py` does in its graph, ended the track on the sample on 6.1.1, 7.1 and 9.0.2 and
  never ended on FFmpeg 8.0.1 (`atempo=...,aformat,apad=whole_len=N,atrim=end_sample=N,atrim=end=T`
  with `-t`: every such run in CI was killed at the 1800 s limit, #514). It is not shipped; the
  3.8.3 behaviour stays and the item stays open on #470. `audio.py --tempo` is a different graph
  (the same chain inside `-filter_complex`, after `amix`) and ends on 8.0.1: see "After 4.19.0".
- **`sync.py --trim-second` delays to the sample.** The 3.8.3 entry kept `adelay=<ms>` because
  "its `-af` reaches every audio track the second file has". That sentence is wrong: the command
  maps the default selection, or with several streams the probed picture and sound
  (`default_selection_maps`), so one track is written, the one `sec_sr` is the rate of (a second
  file with a 48 kHz and a 44.1 kHz track: one 48 kHz track written, before and after). With
  `--fine-ms 0.25` an offset of 0.2343 s started the sound at sample 11232; it is
  `aformat=sample_rates=48000,adelay=11246S:all=1` now (`silence_filter`). At the default
  `--fine-ms 1` without `--fix-drift` the command is the one it was. Not changed: the picture's
  `tpad=start_duration={:.4f}` is whole frames; the sound is placed on the offset measured
  against the reference, and moving it to the frame would undo that alignment.
- **A silence ahead of a clip is as long as the frames put ahead of its picture.** `pad.py
  --start` and `freeze.py --at 0 --mode insert` delayed the sound by the amount asked, which the
  3.8.1 entry counted in samples, while `tpad` puts whole frames ahead of the picture: `--start
  0.23425` at 25 fps is 6 frames (0.240 s) of picture and was 0.23425 s of silence, the clip's
  sound 5.75 ms ahead of its picture; `--start 0.05` at 30 fps was 2 frames and 0.050 s.
  `tpad_length(seconds, meta)` is the length tpad makes of the `{:.3f}` text it is given (the
  nearest frame count, a half rounding up), and the sound is delayed by it: 11520 samples for
  the 0.23425 s, `adelay=240:all=1`, and `--start 1.001` is 25 frames and `adelay=1000:all=1`.
  `pad.py` says so in a note when the two differ. The silence after a clip (`--end`, `freeze.py`'s
  hold at the end) moves nothing and is the amount asked, counted as the 3.8.1 entry says. No
  rate (a dry run's pending input) or a variable one: the amount asked.
- **`loop.py` fills the gap a long sound leaves at each repeat on the clip's rate.** A repeat is
  as long as the file, so where the sound outlasts the picture the next repeat starts after a
  gap, and what stood in it was left to the output's frame-rate handling: FFmpeg 6.1.1 repeated
  the last frame and showed the next repeat's first frame twice, from 1.20 s where its sound
  starts at 1.23425 s (a 1 s 25 fps clip with 1.23425 s of sound); FFmpeg 7.1 and 8 held the
  last frame (50 packets for 6.1's 56; seen in CI). The graph now ends on `fps=<clip's rate>`
  when the file outlasts the picture by more than half a frame: the last frame is repeated in the
  graph and each later repeat's frames sit on the grid once (its first on 1.24 s). `fps` rounds
  to the nearest tick, so a repeat's first frame is within half a frame of its sound on either
  side (1.20 s for sound at 1.21 s); rounding up would never be early and could be a whole frame
  late, and half a frame is the bound the other time tools hold. The number of
  frames is then the graph's, not the FFmpeg version's default; that is measured on 6.1.1 only,
  and 7.1 and 8 are expected, not seen, to write the same 56. A clip whose repeats meet, a
  `--crossfade` repeat and a variable-rate source (conformed by `-fps_mode cfr -r`) write the
  command they did.
  All of it measured on FFmpeg 6.1.1 only. Code: `decision.window_expr()`,
  `decision.windowed_overlay_x()`, `decision.ntsc_rate()`, `decision.tpad_length()`,
  `fit.picture_output_t()`. Tests: `test_a_window_or_a_length_on_a_frame_time_keeps_that_frame`,
  `test_a_start_a_gate_or_a_retimed_length_is_written_to_the_sample`,
  `test_a_loop_whose_sound_outlasts_its_picture_repeats_the_last_frame_on_the_grid`.

## After 3.8.12 — audit #462: where cut.py, the smart cut and silence.py cut

Eleven items of the 2026-11 audit of `cut.py`, `_smartcut.py` and `silence.py` that were still real
on 3.8.5 (A50 and A52 are fixed in their own change). Each was reproduced on FFmpeg 6.1.1 first.

- **A silence with no speech on one side keeps no margin on that side (A40).** A silence that starts
  where the sound starts is removed from the file's start, and one that runs to where the sound ends
  is removed to the file's end. `--margin` is air kept beside speech. At the file's edges it kept a
  piece of dead air of its own (`keep [0, 0.2]` before the first word) with a jump cut after it.
  FFmpeg 6.1 closes a silence that runs to the end at the file's end (`silence_end: 7.50933` for a
  7.5 s file), so the `inf` end the code tested for never came. "Where the sound starts and ends" is
  the audio stream's start and its start plus its own length, within `SOUND_EDGE` (50 ms):
  silencedetect closes a silence at its last decoded block, and an AAC stream's stated start sits a
  priming frame off its samples; a sound shorter than that before a leading silence (or after a
  trailing one) is no word to keep air beside. Code: `silence.inside_margin()`, `silence.sound_span()`. Test:
  `test_silence_keeps_no_margin_where_there_is_no_speech`.
- **An EDL is written once the cut it describes exists (A41).** This is the `--timemap` rule
  ("written only after the cut", 2.22). It now holds for `silence.py --edl`, `scenes.py --highlights
  --edl` (after its `--sheet`) and `multicam.py --edl`/`--write-project` (after the render). Before,
  a refused run (an existing `-o`, `-o` the input, nothing kept, an existing `--sheet`) left an EDL
  of media never made, and the corrected retry was refused for that EDL. `--list` writes it as
  before. The path checks still run up front (`guard_sidecar`), so a dry run predicts them. Test:
  `test_silence_writes_its_cut_lists_only_once_the_media_exists`.
- **The level at each cut is read on the file's clock (A42).** `cut_levels()` decoded the sound to
  PCM from its first sample and read each window at `t x rate`. A sound 0.5 s late was read 0.5 s
  after every cut, giving -24 dB at a cut in digital silence. The decode ends in
  `aresample=async=1:first_pts=0`, as `decode_pcm_mono` does ("both streams on one clock", above).
  It was the one PCM decode indexed by time that did not; the others (`decode_pcm_mono`,
  `caption.py`'s level read) already pad. Test: `test_silence_measures_each_cut_on_the_files_clock`.
- **A kept bound never lies before the file's start (A43).** `rendered_ranges()` moves each bound
  to the nearest frame time, on the grid that runs from the picture's first frame. With a picture
  that starts 0.29 s after its sound, the nearest grid point to 0 was -0.011. A bound that rounds
  below 0 now takes the first grid point at or after 0 (0.022), which is where `cut.py`'s re-cut
  starts that range anyway (`grid_at_or_after`). So `keep`, `--edl` and `--timemap` agree with the
  render, and `cut.py --segments` takes the EDL. Test:
  `test_silence_never_keeps_a_range_before_the_files_start`.
- **`--list` and `--filler-list` take the picture from the `-o` they are given (A48).** A list
  writes no media, and the picture test read that media path as none, so with an audio `-o` it
  reported frame-snapped ranges (1.2, 1.833) that the audio run cuts at 1.213 and 1.817. Test:
  `test_silence_list_for_an_audio_output_reports_the_ranges_the_audio_run_cuts`.
- **`--max-cuts` counts removal ranges, refuses only a render, and gives a reason that holds
  (A49).** The help says removal ranges, and the check counted keep
  ranges. One pause (two kept pieces) was refused at `--max-cuts 1`. It also refused `--list`,
  which is how a caller sees what the limit is about. Its reason was the one-graph filter's size,
  which the chunked re-cut (#409) no longer has. The flag stays, with its default of 400, as a
  guard against an edit chopped by a `--threshold` that catches speech. The count is
  `time_map()["removed"]` (a lead-in and a tail count as cuts too), checked before the render and
  under `--dry-run`. Test: `test_silence_max_cuts_counts_the_removal_ranges_and_never_refuses_a_list`.
- **The time map's documentation says what #409 made it (A47).** `docs/contract.md` and
  `references/scripts.md` still said the map advanced by millisecond-rounded bounds and drifted over
  many cuts. Since #409 it is the sum of the rendered ranges' exact lengths (2.22's `--timemap`
  entry, above). Documentation only.
- **`--smart` copies the last GOP of a cut that runs to the end of the video (A44).** The copy
  stopped at the last keyframe and re-encoded the GOP after it as a tail (30 frames of a cut from
  1.5 s of a 4 s source). The module docstring says that part is left out, and a GOP that ends with
  the video is whole. Code: `_smartcut.plan_segment()`. Test:
  `test_smart_cut_to_the_end_copies_the_last_gop`.
- **A Matroska smart cut is checked against Matroska's time base (A45).** A `.mkv` output always
  reads 1/1000 (the muxer's millisecond timestamps), and the check compared it with an MP4 source's
  1/15360. Every such cut fell back, and only after it had been built and verified. The frame-grid,
  packet and decode checks are what show a join gone wrong. The time base check is there to see
  the MP4 time scale `execute()` sets. Code: `_smartcut.expected_time_base()`. Test:
  `test_smart_cut_into_matroska_from_an_mp4_source`.
- **A single-range audio extraction pads a late sound from 0 (A46).** `cut.py --start 0 --end 2 -o
  part.wav` of a source whose sound starts 0.355 s after its picture wrote 1.645 s with the sound
  moved earlier. `--segments ... --accurate` already kept the offset. The re-encode of one range to
  an audio output ends in `aresample=async=1:first_pts=0` instead of `asetpts=PTS-STARTPTS`.
  Not covered: a stream copy of the sound (`-o part.m4a` without `--accurate`) still starts at its
  first packet (`make_zero`). A copy cannot add silence, and leaving the timestamp in place
  (measured without `make_zero`) did not give a decoder a leading gap either. Since #515 the
  result says so (the "After 3.8.20" section). Test:
  `test_an_audio_extraction_keeps_a_late_sounds_offset`.
- **`--remove` does not keep a leftover with no picture (A51).** `--remove 1-6` of a 6 s picture
  with 6.3 s of sound left 6.0-6.3, which was then refused as "segment 6.000-6.300s is shorter than
  one frame", a segment the caller never gave. A cut keeps a picture in every segment, so a
  leftover that holds less than one frame of the picture (sound before its first frame or after its
  last) is left out to a video output, and a note names it. A removal that leaves only such
  sound is refused (`kind: input`) with the way out (an audio `-o`). To an audio output the sound is
  kept, as before. `silence.py` is not changed by this: its last range past the picture is a
  range of the render, which ends the picture there as the source does. Code:
  `cut.keep_ranges_after_removing()`. Test: `test_remove_drops_a_leftover_with_no_picture_and_says_so`.

## After 3.8.12 — issue #459: audio, sync, multicam, scenes and waveform

- **`audio.py --duck-amount` is the depth in dB, made with a gate, not a compressor.** A
  compressor's gain reduction is how far its key rises over the threshold times `1 - 1/ratio`, so
  no ratio gives a stated depth: the ratio `max(2, amount/3)` used through 3.8.8 ducked 0 and 3
  the same 9.7 dB on the test's speech and 60 by 18. The bed is now split: one copy goes through
  `sidechaingate` keyed by the speech (`ratio=9000:range=0:knee=1`: all of the bed above the threshold,
  none below; agate's default soft knee of 2.82843 opened it only about 2 dB over the threshold,
  so a key 1.5 dB over it left the bed unducked), that copy is scaled by `-(1 - 10^(-amount/20))` and added to the other, which
  leaves `10^(-amount/20)` of the bed under speech and all of it in the pauses (measured: 3, 12
  and 30 dB asked, 3.0, 12.0 and 30.1 written). The key gets `dcshift=shift=0.000001` (-120 dBFS):
  agate's detector starts at zero and leaves the gate open while the key is exact zeros, so a
  voice track that begins with digital silence ducked the bed until its first word. The
  threshold, attack and release keep their meaning (the gate opens at the threshold over
  `--duck-attack` and closes over `--duck-release`); the result's `duck.ratio` is the gate's 9000,
  and `amount_db` is the depth. The default command line moved: the "unchanged to the byte" the
  1.13 test pinned was a compressor string, and it now pins the gate's. Code: `audio.duck_graph()`.
  Test: `test_duck_amount_is_the_depth_in_db`, `test_audio_duck_parameters_reach_the_sidechain_filter`,
  `test_a_key_just_over_the_duck_threshold_ducks_the_bed`.
- **A limiter runs on what is delivered.** With `--music` or `--effects`, `--limit` and `--voice
  strong`'s `alimiter` move from the main track to the mix, ahead of the fades and the conform; a
  limiter on the voice let the beds added after it pass the ceiling (`--limit-ceiling -6` wrote 0
  dBFS). The ducking key is the voice before that limiter, which only lowers peaks above the
  ceiling. Without a bed the chain is the one it was. What is limited is the mix before it is
  encoded: a lossy encoder after the limiter can peak over the ceiling in the written file (the
  test writes PCM), and `loudness.py` is the tool that measures and holds a written file's peak. Code: `audio.py` (`post_limit`). Test:
  `test_a_limiter_is_the_ceiling_of_the_mix_it_delivers`.
- **A dynamics knee is 0..18.06 dB.** The filters take a linear knee of 1..8 (default 2.82843); the
  flag converts dB to linear and accepted 1..8 *dB* (linear 1.12..2.51), so nothing from 2.51 up to
  ffmpeg's own default could be asked for. The range is widened to the filter's, in dB, rounded
  down to 18.06 so the linear value stays inside 8; a value that ran before still writes the same
  knee. The help's defaults are ffmpeg's, converted (threshold -18.06, range -24.26, knee 9.03).
  Test: `test_dynamics_help_gives_the_filters_own_defaults_in_the_flags_unit`.
- **`--bitrate` (`loudness.py --audio-bitrate`) given for an audio output replaces that
  extension's own setting; `.wav`/`.flac` refuse it.** `.mp3`'s `-q:a 0` becomes `-b:a`, CBR at
  the rate asked; libopus and libvorbis keep their VBR around it. Not given, every extension keeps
  the setting it had. `loudness.py`'s unpinned `.m4a`/`.aac` starts at the 256k it was always
  written at and reports it (`audio_bitrate_used` said 192k), so its overshoot retry is 320k
  only; a pinned rate is reported for `.mp3`/`.ogg`/`.opus` too, which had no
  `audio_bitrate_used`. Code: `decision.audio_codec_for()`. Test: `test_bitrate_reaches_the_codec_of_an_audio_output`.
- **A filter graph over 100,000 characters (8,000 on Windows) reaches ffmpeg in a file.** Linux
  refuses one argument over 128 KiB and Windows a command line over 32,767 characters; a graph
  built per item (`scenes.py --sheet`'s select, ~50 characters a scene) crossed it between 2,400 and
  3,000 scenes and raised OSError with no JSON. `run()` and `run_analysis()` write the graph to a temp
  file and pass `-/filter_complex`, `-/filter:v` ... on FFmpeg 7.0 and later and
  `-filter_complex_script`, `-filter_script:v` ... before it, removing the file afterwards; the
  command a run records and prints keeps the graph inline. Only the 6.1 spelling was run here.
  Code: `runner.long_filters_in_files()`. Test: `test_scenes_sheet_of_thousands_of_scenes_is_written`.
- **`scenes.py --sheet` has no expression that grows with the scene count.** One `select` summing a
  term a scene reached FFmpeg in the file above and 7.1 and later refused it at 3,000 scenes
  (ENOMEM from the expression parser; 6.1 took 30,000, flat or nested). The scenes are dealt
  round-robin to `split` branches of at most 64 terms (`SHEET_SELECT_TERMS`), each summed as a
  balanced tree (6 nested levels), and `interleave` merges the branches' thumbnails in time order;
  dealt round-robin, the branches stay level and interleave holds about one thumbnail a branch.
  Only 6.1 was run here: that 7.1+ takes 64-term expressions is unverified until CI. Code:
  `scenes.sheet_graph()`. Test: `test_scenes_sheet_select_expressions_do_not_grow_with_the_scene_count`.
- **`decode_pcm_mono()` returns an `array('f')`.** Four bytes a sample instead of a Python
  float's ~32, and every value is the double the list held (an s16 sample over 32768 is exact in
  a float32). It is still the whole decode in memory, now about 0.3 GB an hour at scenes.py's
  22.05 kHz (twice that while the decode is converted); streaming the envelope instead is a
  larger change and was not made. Test: `test_decoded_pcm_takes_a_few_bytes_a_sample`.
- **`sync.py`'s confidence penalises the best other peak.** The runner-up is the highest local
  maximum more than five steps from the winner; the running "previous best" it was took the
  winner's own neighbour, so an exact match read 0.59 and a tie 0.50. A file against itself or a
  shifted copy now reads above 0.95 on the test's bursts; a tie stays at most 0.5 (the formula,
  `min(1, 0.5 + margin)`, is unchanged). The benchmark sentences in references/scripts.md and
  README ("misses flagged below 0.3", "4 of 5 misses flagged") were measured with the old
  runner-up and could not be re-run here (no corpus); both now say so. Test:
  `test_sync_confidence_tells_an_exact_match_from_a_tie`.
- **`multicam.py --switch` ranges that overlap are refused** (`kind: input`) rather than merged or
  resolved by order: which camera a caller meant for the overlap is theirs to say. Ranges that
  touch run. **`--fix-drift` retimes the picture** with `setpts=(PTS-STARTPTS)/ratio`, as
  `sync.py --trim-second` does; `--write-project`'s clip of a retimed camera carries the ratio as
  `speed`, the per-clip rate render.py plays a clip at (fit to its length / speed), so the
  project's clips last what the direct render's do; a camera that is not retimed (camera 0, a
  fallback to it, a ratio of 1) carries no `speed`, as render.py skips 1. Tests: `test_multicam_switch_ranges_that_overlap_are_refused`,
  `test_multicam_fix_drift_retimes_the_picture_with_the_sound`.
- **A `scenes.py --highlights` range lies inside its scene.** Its window starts at the scene's
  start or on the 0.5 s grid after it and ends by the scene's end, and is written to the
  hundredth rounded inward (3.333 is 3.34, not 3.33). A grid point before the cut was a candidate
  and opened up to 0.5 s early. Test: `test_scenes_highlight_never_opens_before_its_scene`.
- **The beat grid's refit is held on a `--beat-range` bound, not discarded.** A fit a hair past the
  bound (90 BPM under 60-90) kept the step-rounded interval (89.76 BPM, 80 ms off by 30 s); the
  tempo still cannot leave the range, and a fit more than an eighth of the interval away is
  still discarded. Shared by `cut.py --snap beats`. Code: `decision._refine_grid()`. Test:
  `test_scenes_beats_keep_their_refit_on_a_range_bound`.
- **`waveform.py` of an audio input writes `<name>_waveform.mp4` by default**, and `-o` with an
  audio extension is refused (`kind: input`): the output always has a picture. Other tools keep an
  audio input's extension, which is right for them (cut, silence, loudness, audio write sound),
  except where a `.wma` input's would be encoded into, refused since #517 ("After 3.9.2"): name `-o`;
  the tools that always write a picture refuse an audio-only input. Test:
  `test_waveform_of_an_audio_input_is_a_video_by_default`.
