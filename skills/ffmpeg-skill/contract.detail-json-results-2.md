# ffmpeg-skill contract detail: source carry-over, diagnostics, audit, usage

Detail for `docs/contract.md`; part of the same contract.

## What a result also reports

**Source carry-over.** Every tool that writes a media file compares what its first input carried
besides the picture and the sound with the file it wrote, and says so in `source_carry:
{kept: [...], dropped: [...]}`. The items are `subtitles`, `chapters`, `cover_art`,
`audio_channels` (a surround source only: more than two), `attachments` (Matroska attached files,
such as the fonts of a subtitle track; only a Matroska output holds them), `video_streams` (a
source with more than one playable picture: the tools write one), `creation_time`,
`audio_language` and `timecode`. A timecode is compared by its value: it is kept when the written start timecode
labels the frame the output starts on, which is the source's own label or, where the tool moved
the picture's start (`cut` from a later frame, `fit --method trim`, `sync --trim-second`, a
`render.py` clip with an `in`), the label of the source frame the output now starts on. A join of
several ranges (`cut --segments`, `--remove` leaving two or more) writes no start timecode, since
no single start labels the frames after the first join. The key is present only when the source
had at least one of them, so a result for a plain source is unchanged. It is absent under `--dry-run`, for a still or GIF output, and when two
or more inputs have a picture or sound (which one's items the output should carry is the tool's
choice). `render.py`, whose stages run as their own tools, compares a project whose clips are all
one file, with no music, replacement or effects track and no video layer, with that file; its
timecode counts as kept when every stage that compared it kept it. An item bound to a stream the output does not have at all is not compared (a sound-only
extract has no subtitle track to lose). It is a report, not a check: `verified` does not depend on
it. A dropped `subtitles`, `chapters`, `cover_art`, `audio_channels`, `attachments` or
`video_streams` also records one
`source_items_dropped` warning and a notes line; a subtitle track the tool already reports through
`dropped_non_av_streams` is not warned about twice, and a lost tag is listed without a warning.

**Diagnostics.** What a run decided on its own -- a warning, a fallback it took, a step it
skipped -- is recorded as it happens (a stderr line too) and lands in the document as
`diagnostics: {warnings, fallbacks, skipped}`, each entry `{code, message, ...facts}`; it is
present on success and failure documents alike, only when one list is not empty, and an entry a
`render.py` stage reported carries `stage`. `contract --json` → `json_output.diagnostic_codes`
lists every code with its bucket and meaning (a test reads every `warn()`/`record_fallback()`/
`record_skip()` call against it). Among them: the runner's `odd_dimensions_scaled_even` (an encode
re-run with an even scale, or broll.py's odd-sized A-roll scaled even up front; the frame loses a
row or column), `non_av_streams_dropped` (with the
failed attempt's error and `dropped`, the stream types the retry leaves out, beside `dropped_non_av_streams`), `measurement_input_pending` (skipped: a
dry-run measurement of an earlier stage's output), `ffmpeg_list_unreadable` (`ffmpeg -encoders` or
`-bsfs` could not be read; what needed it names the read failure, not a missing encoder) and
`timeout_env_invalid` (an `FFMPEG_SKILL_TIMEOUT` that is not a number, read as the 1800 s default, or is
negative or above 500000 s, read as 0, no limit; a negative or too-long `--timeout` is refused instead, `kind: input`);
`av1_encoder_libaom` and `crf_clamped`; `font_substituted` (with `font_used`); `drift_correction_skipped`
(with `drift_skipped_reason`); `cropdetect_windows_failed` (with `windows_failed`);
`ass_lines_unshifted` / `ass_lines_malformed`; `timeline_parse_failed`; and every `warning:` line a
tool used to print to stderr only (emoji fallbacks, silent or short inputs, memory-heavy jobs,
`--strip-dovi` without Dolby Vision, `render.py`'s frame-from-preset and `--normalize` defaults).
`render.py`'s plan, check and cache records (`check_dry_run`, `check_output_unparsed`, `cache_entry_damaged`, ...),
`export.py`'s `loudness_not_measured`, `loudness_outside_spec`, `colour_not_converted`, `size_over_limit` and `repair_incomplete`, `export.py` and `fit.py`'s `picture_small_in_frame`, `color.py`'s `legalize_residual`, `multicam.py`'s
`camera_not_started`, `report.py`'s `report_section_missing` and `batch.py`'s cache records
(`batch_cache_reset`, `batch_cache_output_changed`, ...) are listed there too. Every one of them
still prints its stderr line; the record is additive.

**A result that is not the one asked for says so.** `verified` is the conjunction of every
`verification` step, and a tool that runs others counts theirs: `render.py` lists each stage's own
steps beyond its intermediate's probe, tagged with `stage` (a cached stage's as the cache recorded
them), and its `notes` carry each stage's notes prefixed with the stage's tool, so an export that
missed its platform loudness leaves the render `verified: false`. A step that could not be
measured is a failing step with a `reason`, never an absent one: `export.py`'s unreadable loudness
is `{step: loudness, ok: false, reason: not_measured}` with `loudness.measured: false`, and
`report.py` lists each section it built (`loudness`, `compliance` with `passed`,
`contact_sheet`), one it could not with `ok: false` and the child's `reason`/`message`. A
deliberate change of result is a field: `export.py`'s `trimmed: {from, to}` when a platform
maximum cut the clip, `multicam.py`'s `cuts` naming the camera rendered (camera 0 where the one
asked for had not started, with a `camera_not_started` fallback). `batch.py` keeps `ok` as "every
step completed" (a spec miss is `completed` + `verified: false`, not a failure) and adds `verified`
and `unverified: [{step, tool, failed}]` to each row, one `item` verification step per row, a
failed row's `error: {step, tool, kind, message, code, reason, details, hint, exit_code}` from the
failing step's own document, and `cache_miss` when a cache entry was not served because its output
changed or could not be checked; an interrupted batch has a row for every input
(`interrupted: true`, or `skipped: "interrupted"` when it had not started) and `total` counts them
all; under `--watch` a source that has not settled since the previous poll is `skipped: "settling"`
(`ok: false`, not cached) and processed on a later pass. `verify.py`'s steps keep the tool's `kind`, `reason`, `message` and `exit_code`, and the steps
that do not apply are listed under each file's `skipped` with a reason.

**Audit log.** Events a later reader must be able to reconstruct are appended as JSON lines,
`{ts, tool, event, pid, plan_sha256, details}` (`plan_sha256` on plan events): `plan_rejected`,
`lock_takeover`, `output_unlocked`, `output_is_input_refused` when a log was named,
`cache_entry_damaged` (`render.py --cache`) and `batch_cache_reset`. The file
is `render.py --audit-log FILE` when given; otherwise a refused plan's `<plan>.audit.jsonl` next
to the plan, a lock event's hidden `.<output>.ffskill-audit.jsonl` beside the output, and a cache
event's `.ffskill-audit.jsonl` in the cache directory or the batch's `output_dir`. Nothing
is appended under `--dry-run`. A record that cannot be written is a `diagnostics.warnings` entry
(`audit_log_unwritable`) and never fails or blocks the run; the refusal's `details.audit_log`
says `{path, written}` either way.

**Usage record (#689).** A separate, local, opt-in record of how the tools are used
(`execution.usage_record`). `FFMPEG_SKILL_USAGE_LOG` unset, empty or `0` (the default) writes
nothing anywhere; `1` appends to `ffmpeg-skill/usage.jsonl` under `$XDG_STATE_HOME` (default
`~/.local/state`; `%LOCALAPPDATA%` on Windows); an absolute path appends to that file. Every run of
every tool appends one JSON line at exit, dry runs, refusals and argument errors included, with
exactly `{tool, version, status, kind, reason, flags, seconds, ffmpeg_major}`: `status` is
`completed` or `failed`, `kind` and `reason` are the failure's `error.kind` and `error.reason`
(`kind: usage` for a command line argparse refused, `internal` for a traceback), `flags` the option
names given as the tool defines them (an abbreviation as the option it stands for, an unknown
option left out), sorted, and `ffmpeg_major` the FFmpeg major the run read (`null` when it read
none). No value, positional, path, file name or text is ever in it. A log path that is not
absolute, is outside `FFMPEG_SKILL_ROOTS` when that is set, is a path the command line names, or
is not a regular file is judged before the run and not written: a `diagnostics.warnings` entry
(`usage_record_refused`, `why` the code). An append that fails at exit, or a log that turns out to
be a file the run read or wrote, is one stderr line starting `usage record:`, since the document
is already printed. Either way the run's document and exit code are unchanged. `python3 scripts/_contract.py doctor --usage` prints the counts as JSON (the file's
path on stderr only). Nothing is sent anywhere. The audit log above is a different file and is
unchanged.
