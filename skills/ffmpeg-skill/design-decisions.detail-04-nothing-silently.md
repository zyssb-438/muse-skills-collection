# Design decisions — detail 04: 2.11.0–2.12.0 — nothing happens silently … 2.24 — export.py --repair

Detail for [docs/design-decisions.md](docs/design-decisions.md). Nothing happens silently (2.11–2.12), FFmpeg 5.x and intermediate-preset decisions, check.py rows, filler words, yardsticks, silence reporting, join/copy/remove, compare, export limits/repair, incomplete indexed input.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## 2.11.0–2.12.0 — nothing happens silently

The principle: every refusal, rejection, skip, fallback or swallowed error leaves a structured
record a caller can read -- fields in the `--json` document, not only prose in `error.message` --
plus its stderr line. The entries below are the infrastructure and the first decisions taken
under it; the rest of the silent paths are converted onto the same infrastructure in later PRs.

- **A refusal is `refuse(kind, reason, message, **details)`: `error.reason` is a stable code and
  `error.details` the facts.** `kind` keeps its meaning (the failure class, mapped 1:1 to `code`);
  `reason` says *why* within it, from a closed list the contract publishes
  (`json_output.error_reasons`), and `details` carries the values the message is written from
  (paths, expected and actual). Both are absent on a failure that is not a refusal, the way `hint`
  is, so the failure example in `docs/contract.md` keeps its four keys. `reason` lives inside
  `error` because the top-level `reason` is already taken by `caption.py`'s `no_speech` refusal.
  Code: `_common.emit.refuse()`, the runner's output guards. Tests:
  `test_refusals_at_the_runner_choke_points_carry_a_reason_and_details`,
  `test_every_refusal_reason_is_in_the_contract_and_the_runner_guards_use_refuse` (a source
  check: every `refuse()` reason literal is in the contract and the guards never `die()` in prose).
- **The collector's records are under `diagnostics`, not top-level `warnings`/`skipped`.**
  `check.py`'s `warnings` is a count and `join.py`'s `skipped` its left-out inputs, so top-level
  keys of those names would mean two things. `diagnostics: {warnings, fallbacks, skipped}` holds
  `{code, message, ...facts}` entries recorded by `warn()`/`record_fallback()`/`record_skip()`
  (each also prints its line), merged by `emit()` and `die()` as `hw_notes` becomes `hw.notes`,
  present only when an entry exists. `render.py` takes a stage's entries with `absorb_stage()`,
  adding `stage`. Code: `_common.emit._merge_collector()`, `absorb_stage()`. Test:
  `test_a_stale_lock_taken_over_is_recorded_in_the_document_and_the_audit_log`.
- **The audit log is appended only where an event names a place, and never fails the run.**
  JSON lines `{ts, tool, event, pid, plan_sha256, details}`. A refused plan goes to
  `<plan>.audit.jsonl` (the plan is what the reader will look at); a lock event to the hidden
  `.<output>.ffskill-audit.jsonl` beside the lock it concerns; `render.py --audit-log FILE`
  replaces both. An event with neither (an output-is-input refusal without `--audit-log`) is in
  the document only: a log appearing next to arbitrary outputs unasked would contradict "a plan
  leaves nothing behind". A failed write is a `diagnostics.warnings` entry
  (`audit_log_unwritable`), and the refusal's `details.audit_log` says `{path, written}`. Nothing
  is appended under `--dry-run`, even for a refusal the dry run predicts: a dry run writes
  nothing, and `details.audit_log` then says `reason: "dry_run"`. Code: `_common.emit.audit()`,
  `render._reject_plan()`. Tests: `test_a_refused_plan_says_what_changed_and_leaves_an_audit_record`,
  `test_a_failed_audit_write_is_a_warning_not_a_failure`.
- **A refused plan lists every input, not only the bad ones.** `details.inputs` is
  `[{path, status: unchanged|changed|missing, expected, actual}]` so a caller sees the whole
  binding at once; `actual` is the string `"missing"` for a file that is gone. The message keeps
  the per-file prose and the word "changed". Inputs that did not exist when the plan was made are
  recorded in the plan as `unbound_inputs` (additive: `plan_version` stays 1) and reported on
  execution as a warning, not refused: a plan over an earlier step's output is the use case
  `join.py`'s pending inputs exist for. Code: `render.execute_plan()`, `_common.emit._plan_unbound_inputs()`.
  Test: `test_a_plan_names_the_inputs_it_could_not_bind_and_render_reports_them`.
- **A live holder's output lock is taken over only after its own time limit.** Through 2.10 a lock
  older than an hour was taken over even while its pid ran, so a legitimate encode longer than an
  hour (an `--timeout 0` master, a slow AV1 pass) lost its lock to a second writer: the F1 bug the
  lock exists for. A live pid is not proof of a live writer (a pid can be reused), so the takeover
  is kept, but bounded by the holder's own deadline: `child_limit()` from the lock's creation
  (4x `--timeout` + 60 s, which covers every retry `run()` makes under one lock); with
  `--timeout 0`, never. The writer stores the deadline as the lock's mtime minus an hour, so the
  rule every version applies ("older than an hour") means "past the deadline" in both directions
  and the lock file still holds only the pid. A dead pid's lock is taken over at once, as before.
  The cost: a pid reused by an unrelated long-lived process blocks the output until the
  deadline (about two hours by default, forever under `--timeout 0`); the refusal names the pid
  and the lock file to delete. A takeover is a `stale_lock_taken_over` fallback plus a
  `lock_takeover` audit line; running without a lock where none can be created is an
  `output_unlocked` warning plus an audit line. Code: `_common.runner._OutputLock`. Tests:
  `test_a_live_holder_keeps_its_lock_past_an_hour_while_inside_its_own_limit`,
  `test_with_no_time_limit_a_live_holders_lock_is_never_taken_over`,
  `test_a_lock_an_older_version_wrote_is_taken_over_after_an_hour_as_before`,
  `test_running_without_a_lock_is_a_recorded_warning`.

### Part 2: a degraded or partial result is never reported as the asked-for one

- **A stage's verdict is the parent's.** `absorb_stage()` now also carries a stage's `notes`
  (prefixed with its tool: `export: loudness ... is outside x's ...`) and, for a stage that
  completed in a real run, its verification steps tagged with `stage`; `emit()` adds them to the
  parent's own, so `render.py`'s `verified` is the conjunction of every stage's. Through 2.10 an
  export that missed its loudness (`completed`, `verified: false`) made a render that said
  `verified: true`. Carried: every step except a passing `probe`/`exists` of the stage's
  intermediate (a completed stage passed them by definition, and they would only lengthen the
  list); a stage that said `verified: false` without a failing step adds `{step: verified, stage,
  ok: false}`. The same carry applies to an executed plan (its tool's steps used to be copied by
  hand, untagged) and to a pack's renders. The entry "`verified` is what the tool measured itself"
  above still holds: render's stages *are* what it ran. Code: `_common.emit.absorb_stage()`,
  `emit()`. Test: `test_render_verified_is_every_stages_and_carries_their_notes`.
- **A cache hit replays what the stage verified.** A `render.py --cache` sidecar keeps the stage's
  `verified`, `verification`, `notes` and `diagnostics`; a hit feeds them through
  `absorb_stage()` as a live stage would, so a cached unverified export stays unverified.
  `references/scripts.md` said "Any mismatch is a silent miss" (and `cache_lookup()` returned
  False "silently, because a miss is not an error"); a miss is still not an error, but every
  miss is now in `cache.miss_reasons` (`not_cached`, `sidecar_missing`, `artifact_missing`,
  `sidecar_corrupt`, `artifact_truncated`, `no_output_path`); the two that mean something damaged
  a file this tool wrote are also a `cache_entry_damaged` warning and an audit line in the cache
  directory's `.ffskill-audit.jsonl` (the cache directory is the place the event names). A store
  that fails is a `cache_store_failed` warning, an input that cannot be fingerprinted a
  `cache_input_unreadable` warning (it keys as `"missing"`), and an unreadable ffprobe banner a
  `cache_ffmpeg_banner_unreadable` fallback: the sentence "Unreadable falls back to the parsed
  pair" in "The ffmpeg version is inside the render cache key" still describes the key, and the
  fallback is now said. Code: `render.cache_lookup()`, `cache_store()`. Tests:
  `test_render_cache_says_why_a_stage_missed_and_replays_what_a_hit_verified`,
  `test_render_cache_store_failure_banner_fallback_and_unreadable_input_are_recorded`.
- **`"check": {"content": true}` without a platform runs.** A plan's check step already honoured
  `content` alone (`render.execute_plan()`), and `check.py --content` without `--platform` is a
  valid call (youtube assumed, judgement rows WARN), so the project stage now follows the same rule
  rather than refusing a key the schema accepts; a failure is reported as a platform check's is
  (`kind: verification`, "the content check failed"). A check stage the run does not perform is
  recorded: `check_dry_run` under `--dry-run` (a plan's check steps too), `check_nothing_to_check`
  for a stage with neither key. check.py output that does not parse is a failure document
  (`status: failed`, `error.reason: check_output_unparsed`, `exit_code`, `stderr_tail`) where a
  bare string stood. Code: `render.run_check()`, `render.main()`. Tests:
  `test_render_runs_a_content_only_check_and_records_a_dry_run_skip`,
  `test_check_output_that_does_not_parse_is_a_structured_failure`.
- **`export.py` says what it cut and what it could not measure.** A trim to the platform maximum
  is `trimmed: {from, to}` and a `notes` line (it is the preset's promise, so not a warning). A
  loudness measurement that did not parse is `loudness: {lufs: null, tp: null, ok: null,
  measured: false, reason: not_measured, target_*}`, a failing `{step: loudness, ok: false,
  reason: not_measured}` and a `loudness_not_measured` warning -- check.py's WARN row for the same
  case is the model; leaving the block out read as "nothing to check" and kept `verified: true`.
  After `--normalize` a re-measurement that fails is the same record: the earlier measurement no
  longer describes the file, and reusing it (2.10) reported the old level as the new one. A
  platform preset on a source without audio records a `loudness_no_audio` skip. Code:
  `export._loudness_unmeasured()`. Tests: `test_export_says_it_trimmed_to_the_platform_maximum`,
  `test_export_an_unmeasured_loudness_is_a_failing_step_not_an_absence`.
- **`multicam.py`'s `cuts` name the camera on screen.** A range whose camera has not started plays
  camera 0 (unchanged); `cuts` now says 0 for it, as `--write-project` already did, and a
  `camera_not_started` fallback names the camera asked for. Code: `multicam.main()`. Test:
  `test_multicam_names_the_camera_it_rendered_not_the_one_asked_for`.
- **`report.py` accounts for every section.** Each section it tries to build -- loudness of each
  file with audio, the `--platform` compliance table, each contact sheet -- is a verification step;
  one that could not be built is `ok: false` with the child's `reason`/`kind`/`message` and a
  `report_section_missing` warning, so `verified` is false and `check: null` no longer sits beside
  `verified: true`. The compliance step's `ok` means "the table is in the report"; what the table
  says about the file is `passed`. Under `--dry-run` a contact sheet is a `report_section_dry_run`
  skip (look.py draws nothing in a dry run). `--no-sheets` is the caller's request and is not
  recorded. Test: `test_report_records_a_section_it_could_not_build`.
- **`batch.py`: `ok` stays "every step completed"; `verified` is new beside it.** The entry
  "`verified` is what the tool measured itself" decides that a spec miss is `completed` +
  `verified: false`, not a failure, so a step that completed unverified is not counted as failed;
  the row says `verified: false` and `unverified: [{step, tool, failed}]`, the batch's own
  `verification` has one `item` step per row (its `verified` was always false before: it had no
  steps), and a note names the items. A failed row's `error` is the failing step's own
  `{step, tool, kind, message, code, reason, details, hint, exit_code}`; the old string `error`
  (only ever a worker's exception text, or `"1"` -- `str(SystemExit)`) is replaced by that object,
  with `exception` for a worker that raised. A recipe error that is the same for every item (a step
  script outside `scripts/`, no steps) is refused once before any item runs. Code:
  `batch.process()`, `step_error()`. Tests:
  `test_batch_a_failed_item_says_which_step_failed_and_why`,
  `test_batch_counts_a_completed_but_unverified_step_as_ok_and_says_it_is_unverified`,
  `test_batch_a_worker_that_raised_names_its_error_not_its_exit_code`.
- **An interrupted batch reports every item.** The shared signal handler exited with "nothing was
  written" and, inside an item, surfaced as that item's failure while the batch went on. batch.py
  installs its own SIGINT/SIGTERM handler: it stops the running steps (`stop_children()`, the
  shared handler's first half) and raises KeyboardInterrupt, and the table then has one row per
  input -- finished, `interrupted: true` (stopped while running), or `skipped: "interrupted"` (not
  started) -- so `total` is the folder's count; exit 130 (143 for SIGTERM), `kind: interrupted`. A
  `--watch` loop stops after an interrupted pass. Test:
  `test_batch_interrupted_reports_every_item_and_the_right_total`.
- **A batch cache hit is served only while its output is the file the batch wrote.** An entry now
  keeps the output's `{size, mtime_ns}` (a stat, no read: a multi-GB delivery is not re-hashed per
  run); a hit whose output changed is a miss (`cache_miss.reason: output_changed`, a
  `batch_cache_output_changed` warning). An entry written by 2.10.11 or earlier has no identity and is not
  served either (`entry_unverifiable`): one re-run per item is the cost of not serving a replaced
  file as "cached ok". The GPU entry's "older caches still hit" is about the key and still holds; it
  is this identity check that re-runs them once. A cache file that does not parse is a
  `batch_cache_reset` warning plus an audit line in the output folder's `.ffskill-audit.jsonl`,
  and an unreadable `recipe.project` (its content is in the key) a `recipe_project_unreadable`
  warning. Code: `batch.cached_output_changed()`, `recipe_key()`. Tests:
  `test_batch_serves_a_cached_output_only_while_it_is_unchanged_and_records_a_reset_cache`,
  `test_batch_recipe_key_records_an_unreadable_project`.
- **`batch.py --watch` processes a source only once it has settled, and replaces only its own
  earlier output.** A pass took every file that existed, so a file still being copied into the
  folder was delivered as the fraction already written (`ok`, and `verified` for an MKV or TS,
  whose checks compare with the input as read), and once the copy finished every later pass met
  that output as someone else's and refused it (`output_exists`). A source is processed once it
  has the same size and mtime as at the previous poll, or, first seen, was last modified at least
  one interval ago; until then its row is `skipped: "settling"` (`ok: false`, not cached), and a
  watch stopped there fails with that row, since the file was not processed. One poll interval is
  the whole rule: a writer that pauses longer than the interval is read early, and the pass after
  its next write processes the file again. A file an earlier pass of the same watch delivered --
  the final output and every side file a step wrote, such as caption.py's `.srt` beside the
  video -- still with the size, mtime and inode it had then, is this run's own file under the
  overwrite rule above and is replaced without `--overwrite`; one replaced or edited since, or
  left by an earlier run, is refused as before (`output_exists`); so is one another item of the
  same run delivered (two items naming one fixed side file). The permission is per item and per
  path, and is checked where the write happens, not when the item starts: batch.py never hands a step a
  global `--overwrite` for it (that let `caption.py --text` replace a hand-corrected sidecar
  because the video was batch's own), it gives each step a snapshot of the files it delivered
  (`runner.OWNED_ENV`, internal to batch.py), and the step's own output check
  (`refuse_existing_outputs()`) passes an existing target only while it is still that file and
  reports back each path it was allowed to write, with the identity each had when it was written
  (`runner.report_committed()`, called where a write lands); `deliver()` compares the final path's
  identity again under the output lock and records the one it leaves. An SRT edited while the same
  item's video was still encoding no longer matches what was written and is refused next pass. A file another process puts there between that check and the
  write itself is refused there too: the step compares the identity its check recorded under the
  output lock before it replaces (see "The output check is made again where the file is
  replaced"). A side file a step
  writes without that check, or one of an item that failed, is not recorded, so the next pass
  refuses it. A plain batch (no `--watch`) has no previous poll and processes what is there.
  Code: `batch.settle_poll()`, `is_own_output()`, `deliver()`, `owned_config()`,
  `runner.owned_replaceable()`. Tests:
  `test_batch_watch_waits_for_a_source_to_settle_and_replaces_only_its_own_output`,
  `test_batch_watch_rechecks_its_own_output_where_it_replaces_it`,
  `test_batch_watch_step_refuses_its_own_output_replaced_before_its_check`,
  `test_batch_watch_replaces_its_own_side_files_but_not_an_edited_one`,
  `test_batch_watch_does_not_adopt_a_side_file_edited_while_the_step_ran`,
  `test_batch_item_never_replaces_a_side_file_another_item_delivered`,
  `test_a_step_replaces_only_the_files_batch_delivered_unchanged`,
  `test_batch_watch_reports_a_source_still_settling_when_it_stops`.
- **`verify.py` keeps each tool's own failure.** Steps run with `--json`; a failed step keeps the
  tool's `kind`, `reason`, `message`, `details` and `exit_code` (`step_timeout`,
  `step_output_unparsed` where the tool printed none), and the probe of an unreadable file keeps
  probe's own message instead of "ffprobe failed". `error` stays the one-line table cell. A step
  that does not apply is listed under the file's `skipped` (`quick`, `no_video`, `no_audio`,
  `not_hdr`, `not_multichannel`, `input_unreadable`) and as a SKIP row in the report; `total` and
  `failed` count only steps that ran, as before. Test:
  `test_verify_keeps_the_tools_own_failure_and_lists_the_steps_it_skipped`.

Part 3 converts the remaining fallbacks, skips and stderr-only warnings onto that infrastructure.
What was decided there:

- **A record is kept once per run; its stderr line is printed each time.** `_record()` does not
  append an entry identical to one already there, so a decision taken for every encode of a job
  (the libaom fallback, a CRF clamp, an odd-dimension retry) is one record. Code:
  `_common.emit._record()`. Test: `test_the_libaom_fallback_and_a_clamped_crf_are_recorded`.
- **Every code is a contract enum, and no tool prints a `warning:` line with `info()`.**
  `json_output.diagnostic_codes` lists each code with its bucket (warnings / fallbacks / skipped)
  and meaning; a source test reads every `warn()`/`record_fallback()`/`record_skip()` call against
  it in both directions, and another refuses `info("warning ...")` (or `print`/`stderr.write`) under
  `scripts/`, with no exception: part 2 converted `export.py`'s four (`colour_not_converted`,
  `output_audio_silent`, `loudness_outside_spec` twice) and `multicam.py`'s low-confidence line
  (`sync_low_confidence`, as `sync.py` records it), and the allowance the test held for them is gone. Code: `_contract.DIAGNOSTIC_CODES`. Tests:
  `test_every_diagnostic_code_is_in_the_contract_under_its_bucket`,
  `test_no_stderr_only_warning_is_left_in_the_sources`.
- **Which bucket.** A fallback is another route the run took and went on with, whose result
  differs from the asked one: an odd-sized frame scaled to even (`odd_dimensions_scaled_even`; the
  output is a row or column smaller), subtitle/data streams dropped on a retry
  (`non_av_streams_dropped`, with the first attempt's last stderr lines; `dropped_non_av_streams`
  stays the boolean it was), libaom for a missing SVT-AV1 (`av1_encoder_libaom`), a substituted
  font (`font_substituted`). A skip is a step that would normally run and did not: a dry-run
  measurement of a pending input, a `--fix-drift` correction (`drift_correction_skipped`). The rest
  are warnings, including `render.py`'s two defaults (`frame_from_export_preset`,
  `normalize_on_by_default`): they are choices made for the caller, and the stderr wording is
  kept (tests read `frame: 1920x1080 from the youtube export preset`). Tests:
  `test_an_odd_sized_source_scaled_to_even_is_a_recorded_fallback`,
  `test_run_keeping_subtitles_records_the_first_attempts_error`,
  `test_stderr_only_warnings_reach_the_document`.
- **An encoder list that could not be read is named, not taken for a missing encoder.**
  `ffmpeg_encoders()`/`ffmpeg_bsfs()` still return an empty set (every caller's membership test
  keeps working), but keep why (`ffmpeg_list_error()`: did not run, timed out, exited non-zero,
  listed nothing) and record it once (`ffmpeg_list_unreadable`). `--codec av1`/`prores` then refuse
  under their own reason, `kind: ffmpeg`, `error.reason: encoder_list_unreadable` -- not
  `missing_tool`, which a build that was never read cannot be said to be -- while a list that was
  read and lacks the encoder is `missing_tool`/`encoder_missing` as before. They still refuse
  rather than guess an encoder: the encode would run on the binary that could not even list its
  encoders. `--hw`'s CPU note says the VideoToolbox encoder "could not be confirmed". Code:
  `_common.runner._read_ff_list()`, `_common.decision._refuse_missing_encoder()`, `_vt_args()`.
  Test: `test_an_unreadable_encoder_list_is_named_not_taken_for_a_missing_encoder`.
- **The CRF clamp is reported where it bites, which is the HEVC HDR line.** It asks x265 for
  CRF+2, so `--quality 50`/`51` is encoded at 51 (`crf_clamped`, with requested, asked and used);
  the AV1 cap at 63 is checked the same way but `apply_common()` already refuses a higher
  `--quality`. Code: `_common.decision._clamped_crf()`.
- **`FFMPEG_SKILL_TIMEOUT` keeps its meaning and gains a record.** Not a number (or NaN): the
  default 1800 s, as before; negative: 0, i.e. no limit, as before (`max(0, value)`); each is a
  `timeout_env_invalid` warning, recorded only when no `--timeout` overrides the variable. Blank
  is unset. Changing a negative value to the default was considered and left: it would change what
  a running deployment's setting does in a patch. Code: `_common.runner._read_env_timeout()`.
  Test: `test_an_invalid_ffmpeg_skill_timeout_is_a_recorded_warning`.
- **`font_used` says which font file drew the text, as far as this process can know it.**
  `how` is `font_file`, `script`, `resolved` (fc-match, or the Windows Fonts folder), `by_name` (no
  file: ffmpeg or libass resolve the name themselves, so the file is not claimed), `fonts_dir` or
  `ass_styles` (`caption.py`). A resolved file is a substitute when none of the families
  fontconfig lists for it is the asked one, compared without case, spaces or punctuation and as a
  prefix either way ("DejaVu Sans Bold" is DejaVu Sans); a generic alias (`sans-serif`, `mono`,
  ...) is never a substitute. On Windows a family that is not in the Fonts folder is a substitute
  (Arial, or a CJK system font for a CJK-looking request). For libass on Windows nothing is
  resolved (`by_name`): libass may find the family itself, and claiming Arial there would be the
  same unverified guess this work removes. The script-coverage lines in `script_font_for_text()`
  became records too (`font_lacks_script`, `font_coverage_unverified`, `fonts_dir_lacks_script`).
  Code: `_common.fonts.resolve_font()`, `font_choice()`, `record_font_choice()`. Test:
  `test_the_font_drawn_with_is_reported_and_a_substitute_recorded`.
- **Counted skips get a field as well as a record.** `cropdetect.py` `windows`/`windows_failed`;
  `sync.py --fix-drift` `drift_skipped_reason` (`too_short` / `low_confidence` / null, also in each
  `sources` entry); `caption.py --ass` `caption.ass_shifted`/`ass_unshifted` (with `--offset`) and
  `ass_malformed`; `silence.py --filler` `filler.matched_untimed` and `matched_too_long`. The
  filler reader used to drop an untimed word before `filler_spans()` saw it, so it now hands them
  over to be counted; `word_timings` still counts only timed words. `sync.py` printed the
  single-source low-confidence warning twice (once per source, once overall); it is one
  `sync_low_confidence` record. Tests: `test_cropdetect_counts_the_windows_it_could_not_decode`,
  `test_a_skipped_drift_correction_says_why`, `test_caption_counts_ass_lines_it_could_not_shift_or_read`,
  `test_filler_words_with_no_timing_are_counted`.
- **A timeline that does not read back keeps its reason in a warning, not in the step.** The
  `parse` verification step stays `{step, ok}` (`render.py` is not touched here);
  `timeline.parses()` records `timeline_parse_failed` with the exception or what was read instead.
  A JSON value that is not an object is now a reason, not an `AttributeError`. Code:
  `_common.timeline.parses()`, `parse_error()`. Test: `test_a_timeline_that_does_not_parse_keeps_the_reason`.
- **The MCP server answers a line that is not JSON with `-32700`, id null.** A JSON value that is
  not an object and a notification still get no response (`test_mcp_server_survives_a_non_object_json_line`
  pins that): JSON-RPC answers an invalid request with `-32600`, but a scalar on stdin is no request
  this server can name, and replying to one was not asked for. Code: `mcp/server.py` `main()`. Test:
  `test_mcp_server_error_paths_raw_argv_and_call_helper`.

## 2.14.0 — the FFmpeg 5.x deprecation

- **FFmpeg 5.x is deprecated, not dropped.** The 5.x branches date from 2022. Debian 12 still
  ships 5.1, so raising `requirements.ffmpeg` is a break and waits for 3.0, which requires 6.1
  (Ubuntu 24.04's). Until then 5.0 keeps working, CI keeps its 5.1.1 job, and the version-specific
  workarounds stay. It follows the Python 3.9 route above: an entry in `contract --json`'s
  `deprecated`, and one stderr line from `doctor` and the `npx` installer when `ffmpeg -version`
  reads 5.x, never a key in `doctor --json` and never a failure. A git snapshot's version is not a
  release number and gets no line, the same rule as the security advisory. 3.0.0 removed
  the support and these tests; the refusal is pinned by `test_3_0_removed_python_3_9_and_ffmpeg_5_on_every_surface`
  and `test_every_tool_refuses_an_ffmpeg_older_than_6_1`.

## 2.15.0 — render.py's intermediate stages encode with veryfast

- **Only a stage whose output an encoding export re-encodes gets the faster preset.** (x265 on
  the HDR path takes the same `--preset` and the same reasoning.) What a
  caller keeps is export.py's encode, at its own preset; an x264 stage before it at `medium`
  spent about twice the time for detail the export re-encodes anyway. Measured on a 30 s 1080p
  reels render: 51.8 s → 41.7 s on FFmpeg 8.0.1, SSIM 0.997 between the two deliveries. Without
  an export stage, with `--stop-after` before it, or with a `copy` export, a stage's output is
  what the caller keeps, so it stays at the stage's own default. `--fast` (veryfast everywhere)
  and a stage's own `--preset` still win, and `--intermediate-preset medium` turns it off. The
  preset is part of each stage's arguments, so a `--cache` entry made at `medium` is not reused
  for a `veryfast` run. Code: `render.sh()`, `INTERMEDIATE`. Test:
  `test_render_intermediate_stages_use_veryfast_only_before_an_encoding_export`.

## 2.16.0 — intermediates at superfast, not ultrafast

- **`superfast` is the default intermediate preset; `ultrafast` is not.** Measured on a 30 s
  1080p reels render, with SSIM against a lossless reference of the same frame and captions:
  veryfast 33 s / 0.9863, superfast 30 s / 0.9868, ultrafast 26 s / 0.9814 (FFmpeg 8.0.1; on 6.1
  veryfast and superfast took the same time). superfast loses nothing the export keeps.
  ultrafast's last 4 s cost a visible step in quality, which the export cannot win back.
  Test: `test_render_intermediate_stages_use_veryfast_only_before_an_encoding_export` (its name
  is from 2.15; it asserts the current default).

## 2.17.0 — check.py --content's dropouts row

- **A dropout is a short gap of digital silence with sound on both sides, and it only WARNs.**
  The silence row measures a share of the running time, so 0.2 s of lost audio at a join (3%
  of a 6 s clip) passed. The new row counts gaps at or below -80 dBFS lasting 20 ms to 1 s,
  more than 50 ms from either end. -80 dB, far below the silence row's -50 dB, keeps a
  recording's own pauses (room tone at around -60 dB) out. A gap still open at the end is a
  tail, and one at the very start is a lead-in. The pass pads the audio with 2 s of zeros
  first, because audio that ends before the video would otherwise close its silent tail at
  its own EOF, inside the container's duration, and count as a dropout. A noise gate does make such gaps on purpose,
  which is why the row never FAILs and its fix says so. It costs one audio-only decode, because
  a second silencedetect in the main pass logs under the same name as the silence row's, and
  their lines could not be told apart. Code: `_common.probe._detect_dropouts()`. Test:
  `test_check_content_dropouts_row`.

## 2.17.2 — cut.py fades the sound at every --segments join it re-encodes

- **A re-encoded `--segments` join fades the sound 20 ms on each side, by default.** Two cuts
  butted together leave a step in the waveform wherever the sound was not at zero on both sides,
  and a step plays as a click. Measured on a 440 Hz tone, the step at the join was 14x the tone's
  own largest sample-to-sample change. 20 ms is too short to hear as a dip and long enough to
  remove the step. Only the sides that meet another segment are faded: the file's own start and
  end stay as cut. A stream-copy join copies the sound and cannot fade it without re-encoding the
  sound, which would make a lossless join lossy, so it is left as it was. The result's
  `declick_ms` reports the fade (null when no join was re-encoded), and `--no-declick` restores
  the butt join. `silence.py` is not changed: it cuts inside silence, where the sound is already
  near zero on both sides. Code: `cut._join_chunk()`, `DECLICK_S`. Test:
  `test_cut_segments_join_is_faded_so_it_does_not_click`.

## 2.17.4 — a non-ASCII font path on Windows

- **drawtext gets an ASCII font path on Windows, by short name or by copy.** FreeType opens
  `fontfile=` with the C runtime's ANSI `fopen`, so on Windows a font under a folder with a
  non-ASCII name does not load. On PR #365's runner (gyan.dev 9.0.2) the same font failed under
  `compat dir ünïcode` and loaded under an ASCII folder, with or without a space in the name and
  whatever the working directory. The 8.3 short form names the same file and is used when the
  drive keeps short names. Otherwise the font is copied into the run's private drawtext folder
  under a hashed ASCII name, recorded as `font_path_copied`, and removed with that folder when the
  run ends. A plan binds the user's font, not the copy. libass (`subtitles=`, `ass=`, `fontsdir=`)
  opens its files through FFmpeg and is not affected. Code: `drawtext.drawtext_fontfile()`.
  Tests: `WindowsFontPathTests`, `test_filter_paths_with_drive_colon_spaces_and_unicode`.

## 2.18 — results carry the VDC paper's co-reported items

- **A missing stream is a failed check, not a note.** The paper's seeded-defect run found that
  `cut.py` measured duration and start skew but not the output's stream composition, so an MPEG-TS
  cut that lost its whole video said `verified: true` (#367). The expected composition comes from
  the input's own probe and the tool's arguments (provenance `input_premeasurement`): a stream the
  input had and the operation was not told to drop must be there. `cut.py`, `join.py` and
  `export.py` check it through `emit(expect_streams=...)`. A missing stream fails the step rather
  than adding a warning, because the paper's three escapes all happened under a `verified: true`
  that the consumer believed. Code: `emit.stream_inventory_step()`. Test:
  `test_a_cut_that_loses_its_video_is_not_verified`, which seeds the defect and runs an unseeded
  control.
- **A failed step says its cause is unresolved.** A failed check asserts that one of the
  artifact, the reference, the measuring instrument or the expected value's provenance is wrong.
  No tool knows which yet, so every `ok: false` step carries `attribution: unresolved` unless the
  tool sets one. Re-running on an unresolved failure can destroy the evidence, so a caller should
  not.
- **`unverified` is a fixed list per tool, beside `emit()`.** The properties a tool does not
  measure are a property of the tool, not of the run, so they are a table (`UNVERIFIED`) that
  `emit()` attaches and the contract republishes as `unverified_properties`. A table outside
  `emit()` could drift from what the results say. The list names what a caller might assume was
  checked (caption placement, lip sync, the look of a grade), not everything in the world.
- **One true-peak tolerance, 0.1 dB.** The three tools used 0.1, 0.05 and 0.0 dB, so "verified"
  meant a different scale in each, and export could fail a file check passed. 0.1 dB is
  `loudness.py`'s existing margin: two loudnorm passes on the same encode differ by about that
  much. A tighter rule would fail files on measurement noise and send `loudness.py` round its
  re-encode loop for nothing. Code: `_platforms.TP_TOLERANCE_DB`. Test:
  `test_one_true_peak_tolerance_is_applied_and_reported`.

## 2.19.0 — filler words in Korean, Chinese, Russian, Dutch, Polish and Turkish

- **The new lists hold disfluencies only.** `ko` is 음/어/에/흠 and their doubled forms; `zh` is
  嗯/呃/唔 and their doubled forms; `ru`, `nl`, `pl` and `tr` are the hesitation sounds of each
  language. Words that are fillers as often as they are content stay out of the defaults and are
  named as discourse markers for `--filler-extra`, the same line `like` and `tipo` already sit
  behind: 그/저/뭐/이제 (저 is also "I"), 那个/这个/就是, ну/типа, şey/yani. `额` is a common
  filler spelling in Chinese chat, but it is also an ordinary character (金额, 额外), so it is in
  neither list. The lists are seeds with no measured accuracy, like the 1.17 ones (P2-11). Code:
  `FILLER_WORDS`, `FILLER_DISCOURSE_MARKERS`. Test:
  `test_every_new_language_list_holds_disfluencies_only`.
- **A filler may span several engine tokens, and in an unspaced script it needs a word boundary
  on each side.** Whisper splits Chinese, Japanese and Thai into tokens, not words: its own
  vocabulary turns えーと into えー + と and 金额 into 金 + 额. Before 2.19 only a single token
  could match, so the `ja` list's えーと and えっと never matched and えー was cut with と left
  behind. Now a run of up to `FILLER_MAX_TOKENS` tokens that joins to a listed word is that word,
  and the longest run wins. Matching runs of tokens can also join the middle of a real word
  (あの + 人 is "that person"), so in those scripts a run is cut only when punctuation, a pause of
  `FILLER_BOUNDARY_GAP` (0.1 s), the transcript's edge or a spaced-script word sits on each side.
  A filler spoken straight into the next word with no pause is kept: a missed "um" costs less than
  a cut word. Spaced languages keep the old whole-word rule, and a two-word marker such as
  `you know` now matches too; `--help` offered it, but it could never match one engine word. Code:
  `filler_spans()`, `_unspaced_script()`. Tests:
  `test_a_filler_split_across_whisper_tokens_is_one_word`,
  `test_an_unspaced_filler_needs_a_word_boundary_on_each_side`,
  `test_a_two_word_discourse_marker_added_with_filler_extra_matches`.
- **whisper.cpp tokens in an unspaced script are not glued.** whisper.cpp marks a word start with a
  leading space, so in Japanese or Chinese every token "continued" the one before and a whole
  segment became one word, which no filler could match. Between two whole characters of such a
  script the tokens now stay apart, as openai-whisper and faster-whisper split them. A token that
  is part of a character (U+FFFD) is still glued. Code: `_words_from_whisper_cpp_json()`. Test:
  `test_whisper_cpp_json_becomes_word_timings`.
- **Traditional Chinese is a font choice, not a script.** Simplified and Traditional Chinese share
  most code points but draw some differently, so the characters cannot tell them apart; only the
  caller's `--lang` can. `zh-TW`, `zh-HK`, `zh-MO`, `zh-Hant` and `yue` look the font up under
  `zh-hant` while the script stays `zh`, so line breaking and `doctor`'s `fonts.scripts` are
  unchanged. A machine with no Traditional face draws with the Simplified one and records
  `font_variant_missing` rather than refusing: the characters are there, in the other form, and a
  caption in a slightly different glyph form is a delivery where a refusal is not. Code:
  `fonts.font_key()`, `HANT_TAGS`. Test: `TraditionalChineseFontTests`.

## 2.20 — a length or a silence is checked against a yardstick the tool did not make

- **export.py holds the written length to the preset's maximum, as check.py does.** The paper's
  baseline experiment shipped a 90.10 s Reels file under `verified: true` while `check.py` failed it.
  The step measures the container's duration with no tolerance, because that is the number and the
  rule `check.py` applies. Any other margin would bring back two verdicts on one file. The source of
  the extra 0.1 s, `loudness.py` lengthening the sound, is fixed too, but the step does not depend on
  that fix. Code: `export.py`. Test: `test_export_measures_the_length_its_preset_promises`. Since #485
  `check.py` reports the table's length limit as guidance (WARN), so the two no longer give the same
  severity: the export step verifies the trim `export.py` itself made, with the same number and no
  tolerance, and stays a failing step.
- **loudness.py trims the sound to the input's length.** loudnorm's last block and the AAC encoder
  made the output run 0.015 s long on 6 s and 0.1 s on 90 s. A levels pass should change no timing,
  so `atrim=duration=` keeps the input's audio length, counted from the first sample. `end=` is a
  timestamp, and it cut the tail off sound that starts late. atrim follows loudnorm directly: an
  `aresample` between the two fails channel-layout negotiation on FFmpeg 5.1. A `duration` step
  allows one AAC frame of difference, at least 0.03 s. Test:
  `test_a_levels_pass_keeps_the_input_length_and_says_so`.
- **join.py reports the clips' total beside the joined length, and does not fail on the
  difference.** The expected length comes from the transition the join applied (provenance
  `input_premeasurement`), so on its own it cannot show that a fade took time out of the material:
  15 s of clips played as 14 s. The shortening is what a fade does, so it is not a failure. It is
  reported (`inputs_duration`, `transition_shortening`, a note) so the caller can hold it against
  the user's own expectation. Test: `test_join_reports_the_clips_total_next_to_the_joined_length`.
- **silence.py labels each removed span `digital` or `below_threshold`, and removes both as
  before.** Quiet sound under `--threshold` is what the user asked to remove, so the cut is
  unchanged. Reporting room tone and digital silence as the same "silence" hid that the cut took
  audible material, so each span is labelled. A span is digital when at least 99% of it sits at or
  below -90 dBFS, measured by one more silencedetect pass. That is near the 16-bit dither floor and
  far below any speech. Test: `test_silence_says_which_removed_spans_were_digital_silence`.

## 2.21.1 — a stream that ends early or decodes nothing fails the check

- **The streams check counts streams, compares where they end, and decodes both ends.** 2.18's
  `streams` step only asked whether a video and an audio stream were there. A report on X described
  a filename with a space that lost 40 s of sound with no error, and the container's length could
  not show that, because it is the longest stream's. `stream_lengths` compares where the picture and
  the sound end. It allows the gap the inputs already had (summed over join's clips) plus 0.25 s, so
  a source whose sound is shorter by design is not a failure. It compares ends, not lengths: a
  stream that only starts late is the start skew that cut.py reports in a note and does not fail
  (2.8.0, above). `decode` decodes the first and last second of every kept stream. A header can list a
  stream whose payload no decoder accepts, and only reading the payload shows that. The tail read
  starts 10 s earlier, because an MPEG-TS seek can land past the last keyframe. A length that cannot
  be read fails the step, as in 2.20. Code: `emit.stream_lengths_step()`, `emit.decode_step()`.
  Test: `test_a_damaged_ts_cut_names_the_stream_that_broke`, which writes three damaged files over
  a real cut's output (video removed, sound cut to 0.8 s, payload zeroed) and runs an undamaged
  control.
- **A TS stream copy that wrote no video is redone as a re-encode, not only reported.** The
  defect behind #367 is not random: the TS demuxer does not seek back to a keyframe as the MP4 one
  does, so a copy whose window holds no video keyframe writes no video packets, and ffmpeg exits
  0. The tool can tell which streams are missing and has a correct route, so it re-encodes that
  segment (`reencode_reason: stream_lost`), as it already does when a copy fails or lands past
  `--tolerance`. Test: the control in `test_a_damaged_ts_cut_names_the_stream_that_broke`, whose
  TS source has one keyframe at 0.
- **A printed command is quoted for a shell by an allow-list.** ffmpeg always receives an argv
  list (no shell, pinned by `test_every_tool_help_and_no_shell_paths`). The printed `commands`,
  though, are meant to be pasted and run again, and a deny-list of characters missed the backtick,
  a leading `#` and `~`, and `!`. Any argument outside `[A-Za-z0-9_@%+=:,./-]` is single-quoted now.
  Test: `test_printed_commands_run_unchanged_in_a_posix_shell`, which runs the quoted line in `sh`.

## 2.22 — silence.py says where it cut, and where to listen

- **A cut near sound is a warning, not a failed check.** `cut_points` measures the RMS 50 ms
  either side of every cut on the source, and `cut_warnings` lists those within 10 dB of
  `--threshold` (`CUT_SOUND_MARGIN_DB`). Room tone sits well below the threshold; a breath or a
  word's weak tail sits just under it. A level is not a judgement of speech: a quiet word and a
  loud breath can read the same, and a cut the user asked for at -25 dB is still what they asked
  for. So `verified` is unchanged, the warning says where to listen, and `removed_span_content`
  stays in `unverified`. Filler-word cuts sit in sound by design and are measured but not
  flagged. Code: `silence.cut_levels()`. Test:
  `test_silence_reports_the_level_at_every_cut_and_warns_near_speech`, where the default
  threshold cuts in digital silence (no warning) and -25 dB cuts into a -29 dB tail (a warning).
  The level is the loudest channel, not a mono mix (antiphase stereo would read as silence);
  `filler` is set per edge, so a filler merged into a silence leaves the silence's other edge
  checked; a decode that fails gives `cut_points: null` and `cut_levels_unmeasured`, never a
  silent reading. The `--timemap` file is checked up front (path, existing file) and written
  only after the cut: a map beside a refused or failed encode would describe media never made.
  Test: `test_silence_time_map_and_cut_levels_hold_at_the_edges`.
- **No second padding flag; `--margin` goes from 0.15 s to 0.2 s.** A request asked for
  100-300 ms of padding around cuts, with a safe default. `--margin` is that setting already, and
  `--speech-aware` keeps breaths inside a sentence. A `--padding` alias would be a second name for
  one setting in the contract and every surface that lists flags, so the docs point at `--margin`.
  The default moves to 0.2 s, still inside the asked range: weak word endings were the complaint,
  and 50 ms more air per side costs a little tightness, which `--margin 0.15` gives back. A
  template that sets its own margin (`templates/podcast.json`, 0.15) keeps it. Test: the default
  check in `test_silence_reports_the_level_at_every_cut_and_warns_near_speech`.
- **`--timemap` is an artifact, like `--edl`.** It is written beside the cut and not under
  `--dry-run`. Its output times are the sums of the ranges the render holds: with a picture, each
  kept range with its bounds moved to the nearest frame time (the bounds the re-cut is given,
  #409), with sound alone the kept range as asked. Tests:
  `test_silence_writes_a_map_from_source_to_output_times`,
  `test_silence_keeps_sync_and_its_time_map_over_many_ranges`.

## 2.23 — check.py --content's flashes and first-frame rows

- **A flash is one frame unlike both neighbours that match each other, and it only WARNs.** The
  rule is a step of at least 12/255 mean luma into the frame and out of it (on 64x36 grey
  frames, where moving footage stays at a few units and a cut moves tens), with the frames on
  either side within a quarter of the smaller step of each other. The return test is what
  separates a flash from fast motion: a whip pan steps as far on every frame, but its frames
  never come back, and with the test switched off it reported 58 flashes in 6 s. A hard cut steps once,
  and a cut away and back holds more than one frame; neither is a flash. A camera flash in the
  footage or a deliberate strobe is real, which is why the row never FAILs and its fix says
  so. Code: `_common.probe.detect_flashes()`. Test:
  `test_check_content_flashes_and_first_frame_rows`.
- **The flash pass reduces each frame to three numbers inside ffmpeg.** `tblend` gives
  |f[n] - f[n-1]|; two `tmix` branches with weights -1 0 1 and 1 0 -1 give the two clipped
  halves of f[n] - f[n-2], whose sum is its absolute value; each is averaged to one 16-bit
  pixel. Piping the frames themselves through Python would cost memory in proportion to the
  running time; this costs 6 bytes a frame. It is a separate video-only pass, because its
  output is raw data on stdout while the main pass is parsed from stderr. Raw frames carry no
  timestamps, so a flash is found by frame index; its time is that frame's own presentation
  time, read from the stream's packet timestamps (sorted, the hidden pre-roll before the
  stream's start dropped; no decode), measured from the container start as `look.py --at`
  seeks, so a timestamp gap before the flash is counted. Without timestamps it is index /
  average rate plus the video's lead, marked `~`, and `frame N` without a rate either. A video
  that decodes no frame, or a flash pass that fails, is "could not measure", not 0 flashes.
  Attached pictures (cover art) are skipped (`V`, not `v`), as probe skips them.
- **`first frame` and `flashes` are `kind: judgement`.** Neither has a mechanical fix: a fade
  from black or a strobe can be the edit. A first frame that does not decode is a WARN
  ("could not measure"), not a missing row.
- **A flat first frame WARNs; a dark one does not by itself.** Flat means a luma spread under
  4/255 at 64x36: a black lead-in, a solid colour. Darkness alone is not the test, because a
  dark shot is still a picture. A fade from black is often the edit, so the row is a WARN whose
  fix starts with "a fade from black is a choice", for the destinations where autoplay or the
  preview shows frame 0. Code: `_common.probe.first_frame_stats()`. Same test.

## 2.24 — join.py --copy and cut.py --remove

- **`--copy` is opt-in, and a mismatch is refused rather than re-encoded.** A join that
  re-encoded by default and copied when it could would change what an existing call does, which
  the stability promise allows only for a defect; and a caller who asked for a copy and got a
  re-encode would learn it only from `mode`. So `--copy` either copies or refuses, naming each
  clip that differs and how. The comparison is cut.py's `--segments` one
  (`_common.probe.stream_signature()` / `signatures_match()`, moved there so both use it), on
  the first video and the first audio stream, which are the streams the join maps. Test:
  `test_join_copy_joins_matching_clips_and_refuses_a_mismatch`.
- **What a matching signature does not catch is checked too.** An MP4 edit list that
  hides pre-roll frames (packets flagged discard in the first 300): the concat demuxer ignores
  edit lists, so a copy join would show them. Picture and sound that end more than 50 ms apart
  at either end of a clip (each stream's start, and its start plus its length): the demuxer starts the next clip where this one's container ends, so the shorter
  stream leaves a held frame or a hole in the sound there. And the result itself: its video
  packet count against the clips' total, and its video length against their summed length
  (within 50 ms per clip plus a frame), measured on a file beside the output that is renamed
  into place only when both hold. Same test.
- **Clips must lay out their streams alike.** The concat demuxer maps each clip's packets by
  stream index into the first clip's layout, so a cover picture stored between the video and the
  sound in one clip would put that clip's sound on another stream. A different stream count or
  order is refused before the signatures are compared. Same test.
- **`cut.py --remove` is `--segments` written the other way.** It builds the keep list and
  hands it to the same code, so a removal is cut, joined, declicked and verified exactly as the
  equivalent `--segments` would be. Overlaps merge and the ranges are clamped to the file; a
  leftover shorter than one frame (10 ms without a frame rate) is not a piece anyone asked to
  keep, and to a video output neither is one that holds less than one frame of the picture (#462
  A51, below). A range may start before 0 (it is clamped like the end). `--snap beats` is refused with
  it: a snapped edge of what is kept could move into a range the caller asked to drop, and the
  flag's promise is that those ranges are gone. Test: `test_cut_remove_keeps_the_rest`.

## 2.24 — output identity and check.py --compare

- **An output is identified by size and modification time, not a hash.** The point is to tell
  the file a run wrote from whatever sits at the path later (an older file a failed `--overwrite`
  run left, a file another run replaced). Size plus `mtime_ns` changes on any rewrite and costs
  one `stat`; a sha256 of an hour-long master costs seconds and proves nothing more for that
  purpose. Code: `_common.emit.file_identity()`. Test:
  `test_check_expect_identity_ties_the_check_to_one_write`.
- **`--expect-identity` is a FAIL, not a WARN.** The row exists for the case where the file is
  not the one the caller believes it is checking; passing the other rows on that file would be
  the false success the flag is there to stop. Without the flag check.py grades the path as
  before and only reports `input_identity`. Same test.
- **`--compare` pairs frames in decode order and reports, it does not align.** SSIM and PSNR are
  ffmpeg's own filters in one pass. Those filters pair by timestamp, so both pictures are re-timed
  to their frame index first (`setpts=N`): a shifted or irregular timestamp cannot meet the wrong
  reference frame. A dropped or added frame shifts every later pair, so a different frame count
  (from `nb_frames`, or counted from the packets when a container does not state it) is named in
  `notes` rather than hidden. Frames of another size are not compared at all (WARN, "not compared"): scaling one of
  them first would measure the scaler. The WARN line is a mean SSIM of 0.98, where differences
  start to be visible on ordinary footage; the worst frame and its time say where to look
  (`look.py --compare`), the time read as the flashes row reads it (that frame's presentation
  time, `~` index / rate without one). Cover art is not the picture compared (`V`, not `v`). Code: `_common.probe.compare_pictures()`. Test:
  `test_check_compare_measures_against_a_reference`.

## 2.24 — export.py --max-mb

- **A size limit is a two-pass x264 encode at a computed bitrate, then measured.** The budget is
  97% of MB MiB (the rest is the container's overhead), less the preset's own audio bitrate, over
  the running time the export keeps (the preset's maximum when it trims). One pass at that bitrate
  misses on content whose complexity changes; two passes are what x264 offers for a size. The
  size is still measured, because x264's rate control is a target, not a bound: an overshoot is a
  `file_size` verification failure and a `size_over_limit` warning, not a silent pass. Test:
  `test_export_max_mb_fits_the_size`.
- **What it cannot do honestly is refused.** Another encoder (the HEVC, AV1, ProRes, GIF and copy
  presets; VideoToolbox under `--hw`, which has no two-pass mode), `--crf` (a quality, not a
  size), a source with no duration, and a budget that leaves under 100 kb/s for the picture. A
  size that small makes an unwatchable file the user did not ask for, so the refusal says the
  bitrate it would have been. Same test.

## Incomplete indexed input stops a media write (#470)

- A media command through `runner.run()` fails with `kind: ffmpeg`, reason `input_incomplete`,
  when the demuxer says `File ended prematurely` (including 6.1's positional suffix) or MOV/MP4's
  offset-specific `partial file`, even if the child exits 0. The failure names the command's
  inputs and the matched diagnostic, keeps the raw return code, removes the attempt's output,
  and happens before output promotion or stream fallback. Captured and progress runs share the
  completion step. `TruncatedInputTests` generates indexed MKV and faststart MP4 files, cuts
  their payloads, and checks both paths, an existing output, clean inputs, short trims and VFR.
  Classification uses the matched diagnostic, not the displayed input names; other failures
  redact known input/output names containing error markers in filename contexts before classification, without
  changing the displayed stderr. `TruncatedInputTests` covers a misleading filename on both
  paths, genuine diagnostics equal to a basename, and an explicit request context, which every
  attempt forwards to the failure report.
- This is not a duration comparison or a general corruption refusal. Short/sparse streams,
  stills, VFR and requested trims do not become invalid because of their lengths. A TS prefix
  ending at a clean packet/PES boundary can look exactly like a legitimate shorter recording:
  no diagnostic and no longer advertised duration, so truncation is undetectable without an
  external expectation. Generic decoder corruption stays outside this matcher.
- Explicit copy repair (`-err_detect ignore_err`) keeps its salvage behavior, and
  `run_analysis(check=False)` still measures damage without this refusal. Repair accepts these
  indexed truncated fixtures and writes their available media as an editable copy, but cannot
  restore missing media. The hint offers this salvage path when the recording's index survives.
  A missing `moov` is still unreadable even with repair.

## 2.24 — export.py --repair

- **Repair is a flag on the copy preset, not a tool.** It is a remux with three input flags
  (`-fflags +genpts+discardcorrupt -err_detect ignore_err`) and `-avoid_negative_ts make_zero`:
  the copy preset with different demuxing, so a new tool would add a name without adding a job.
  A re-encoding preset already decodes past damage, so `--repair` with one is refused as
  meaningless. Test: `test_export_repair_counts_damage_before_and_after`.
- **It is measured by what a decoder says, before and after.** One full decode of each file at
  `-v warning`, lines about timestamps counted apart from the rest. The verification step is
  judged on timestamp warnings only, the part a remux rewrites, and fails when the output has more
  than the input. Decode errors are reported before and after but not compared: they are log
  lines, and the same damaged frame logs a different number of them demuxed from TS than from MP4
  (one run of this test logged 51 before and 53 after on a remux that dropped nothing it should
  have kept). Errors that remain are named (`repair_incomplete`) with the way out (a re-encoding
  preset). On a TS file with 40 bytes of video payload overwritten (never a TS header or table, so
  every ffmpeg version still opens it): 99 decode-error lines before, 100 after, no timestamp
  warnings either side. Same test.
