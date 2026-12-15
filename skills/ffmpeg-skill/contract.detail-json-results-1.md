# ffmpeg-skill contract detail: refusals, success and failure

Detail for `docs/contract.md`; part of the same contract.

## Refusals and result documents

`caption.py --transcribe` and `silence.py --transcribe` (with `--filler` or a sentence flag): when a local speech engine ran
and produced no cue (for `--filler`: a Whisper transcript with no text at all; text without word
timings is a build without them, refused as such), the refusal is `"<engine> found no speech in
<input>"` with `kind: input`, `reason: "no_speech"` and `engine` in the failure document (the
three ASR reasons below are in `error.reason` too, with `error.details`) — distinct from the "no local
speech-to-text engine found" refusal, which now only means no engine was found. When `--engine
auto` found engines and none transcribed, the refusal is `kind: input` with `reason:
"engine_failed"` (one ran and failed) or `"english_only"` (the only engines found were Parakeet
engines auto passed over for a language that is not English), `engine` (the first one it names)
and `engines: [{engine, reason, detail}]`, where `detail` carries an engine's own error line. A
named `--engine` that is not installed is `kind: missing_tool`; one that is installed and failed
is `kind: input`, `reason: "engine_failed"`, with `engine` and `detail`. Since 3.1.0 the "no local
speech-to-text engine found" refusal itself is `kind: missing_tool` with `reason:
"asr_engine_missing"` (it was `kind: input`): a missing dependency, like a named engine that is
not installed.

An ffmpeg run that fails keeps `kind: ffmpeg` and exit code 1, and since 3.1.0 carries
`error.reason` and a `hint` when ffmpeg's own message names a cause a caller can act on
(`_common.runner.FFMPEG_FAILURE_CLASSES`): `disk_full` ("No space left on device"),
`encoder_missing` and `filter_missing` (`details.name`; the build lacks it, `doctor` says how to
get one that has it), `input_incomplete` ("moov atom not found", "File ended prematurely", or
MOV/MP4's offset-specific "partial file", even with exit 0; missing media cannot be rebuilt)
and `input_unreadable`. Explicit copy repair still measures damage without this refusal and
writes the available part for editing if the input's index survives.
After 3.8.4 an ffmpeg
command a tool runs through `run()` that names an encoder (`-c:v`/`-c:a`/`-c:s` and their
spellings, after the last input, for a stream kind the output keeps: not one `-an`/`-vn`/`-sn`
drops or no input file carries) or a filter (`-vf`, `-af`, `-filter:v`, `-filter:a`,
`-filter_complex`, `-lavfi`) the build's own list lacks is refused with that same `kind`, `reason`
and `details.name` before ffmpeg runs, under `--dry-run` too
(`_common.runner._check_build_components()`). Not checked: a measurement pass run through
`run_analysis()` (`loudness.measure()` and its loudnorm filter, for one: a pass that reports its
own failure carries ffmpeg's `reason` after the run, `ffmpeg_failure_extra()`), a VideoToolbox or NVENC encoder,
a `-filter_complex_script` or lavfi input, an explicit `-map` selection, and any command when the
list could not be read (that refuses nothing). A tool that copies the
source's subtitle and data streams retried the whole encode without them after any failure; it
now retries only when the source has such a stream and the failure is none of these.

`check.py` also gains an informational `subtitles` row on **every** platform:
`PASS` when every soft subtitle stream carries a language tag, `WARN` when one
does not (or when there are none). Like `channels` and `chapters` it is never
counted in `failed` — no platform refuses a delivery over it.

The MCP `audio` tool publishes `voice` as `{"type": "string", "enum": ["light",
"medium", "strong"]}`. A client that still sends the 1.12 boolean `{"voice":
true}` keeps working: `true` emits the bare `--voice`, which is `medium` — the
chain the flag has always produced. Send the string when you can; the boolean
is accepted at runtime and means `medium`.

Success (`exit 0`): one document matching `output_schema`, always with
`status: "completed"`, `output`, `dry_run`, `commands`, and `probe` of the output when a
file was written. `probe` prints its measurement document directly.

Every writing tool also reports what it verified itself (1.7): `verification` lists the
steps (`{"step": "probe", "ok": true}`; `loudness` with the measured and target values for
`loudness.py` and the platform presets of `export.py`; `check` with the platform for
`render.py`; `color_tags` with the tags ffprobe read back for `color.py --retag`, which fails
with `kind: verification` when they are not the requested ones), and `verified` is `true` only when the artifact was written, probed and every
listed step met its target. A `--dry-run` document has `verified: false` and an empty list.
`export.py` whose written file misses the platform's loudness spec stays `completed` (the
file is valid) with `verified: false` and the fix in `notes`, so a caller keys on one field.

Success is decided by `verify_output` in `_common` (`scripts/_common/probe.py`), not by the
ffmpeg exit code alone:
the file must exist, be non-empty and give ffprobe at least one stream. A tool that ran
ffmpeg successfully but has no usable artifact fails with `kind: output` (a 0-byte file is
removed so a later step cannot mistake it for a result).

Failure (non-zero exit; 127 when ffmpeg/ffprobe is missing): the message on stderr as
before, and, when `--json` was given, on stdout:

```json
{"status": "failed", "exit_code": 1,
 "error": {"kind": "input | ffmpeg | output | missing_tool | timeout | verification | interrupted", "message": "...",
           "code": "INPUT_INVALID | DEPENDENCY_MISSING | FFMPEG_EXECUTION_FAILED | OUTPUT_INVALID | TIMEOUT | VERIFICATION_FAILED | INTERRUPTED | INTERNAL_ERROR",
           "retryable": false,
           "hint": "optional: what to change", "reason": "optional, on a refusal: a code from error_reasons",
           "details": {"path": "optional, with reason: the facts the message is written from"}},
 "commands": ["ffmpeg ..."]}
```

`message` carries the script's own reason (missing input, ffprobe failure, the last
stderr lines of ffmpeg, the verification that failed); an optional `error.hint` names the
flag change that would make a retry meaningful (never a diagnosis of the media); `commands` lists what was planned
or run so the caller can retry or report without re-deriving the command (a line that names a file
the tool wrote for the run and removed when it exited, such as a concat list, is a record of it); `kind: ffmpeg`
failures add `ffmpeg_returncode` (ffmpeg's own exit code; the process exits 1). `code` is a
purely additive, statically-mapped relabelling of `kind` (never a new distinction `kind`
doesn't already make) for a caller that wants a stable enum instead of matching `kind`
strings. `retryable` is currently always `false`: none of the kinds are distinguishable
today from a deterministic failure that would fail identically on a blind retry, so nothing
here claims otherwise until real exit-code/stderr sniffing exists to back that up.

For single-file video delivery presets other than GIF, `export.py` exits nonzero if an
expected A/V stream is missing or the expected video codec (for an editing master also its
profile and pixel format), enabled preset dimensions, fixed
preset fps, preset duration cap or `--max-mb` limit fails verification. The JSON result reports
`kind: verification`, `verified: false`, the retained file and the failed steps. Plain mode
reports the error on stderr. A failed loudness step is advisory for export and sets
`verified: false` in JSON. Dry runs finish without post-export assertions.

What a post-export check does when the written file does not match the request (#620), by
property. A check fails (`verified: false`; `export.py` and `join.py --copy` also exit 1 with
`kind: verification`, the file kept) when the property is one the caller named or the tool planned
and it can state: the streams present, the video codec, a fixed frame rate, the frame size, a
duration cap or `--max-mb`, a copy's length against the span its keyframes allow. It warns (a
`notes` line or a `diagnostics.warnings` code, `verified` unchanged) when the file is what was
planned but not what was asked: a copy's in or out moved more than 0.25 s from the request
(`copy_drift_large`). A loudness miss is the one advisory step that still sets `verified: false`
(`export.py`, exit 0).

| Tool and mode | Duration is judged against | A miss |
|---|---|---|
| `cut.py` stream copy, one range or `--segments`/`--remove` of video | the sum of the keyframe-derived spans (`snapped_segments`), one frame plus the source's reorder depth per part (`copy_span`); a `--segments` total is also held to the request within `--tolerance` (`cut_total_duration`) | `verified: false`, exit 0, file kept (the file is valid and `--accurate` is named); a single copy past `--tolerance` of the request is still re-encoded before it is judged |
| `cut.py` audio-only `--segments` copy | the requested length, within `--tolerance` (`cut_total_duration` only) | `verified: false`, exit 0, note |
| `join.py --copy` | the clips' summed lengths, `0.05 s` per clip plus one frame, and every video packet counted | exit 1, `kind: verification`, `error.hint` drops `--copy` |
| `export.py --preset copy` | the preset's own maximum only (a copy has no `--start`; `--duration S` ends on a packet at or after S and is not judged) | exit 1 only for a missing stream, codec or cap |

`fit.py --duration` refuses an implicit speed factor above 1.15 or below 1/1.15
with `error.reason: fit_method_required`. Choose `--method speed` to retime or
`--method trim` to trim. For stretching, `--smooth blend` and `--smooth interpolate`
also express a choice to retime. A large retime that proceeds reports
`large_speed_change` in `diagnostics.warnings`. The warning and refusal details
carry `factor`, `threshold`, `source_duration` and `target_duration` (seconds).
These rules also apply to dry runs with a known source duration. A pending source
is checked when its duration can be read.

A refusal also carries `error.reason`, a stable snake_case code for *why*
(`contract --json` → `json_output.error_reasons` lists them: `output_exists`, `output_is_input`,
`output_is_directory`, `output_dir_missing`, `output_dir_not_writable`, `output_locked`,
`output_container_codecs` (a `.webm` or `.mxf` output for an H.264/HEVC or AAC encode, which those containers cannot hold, an `.mpg`/`.mpeg` output for an AAC encode, which MPEG-PS cannot hold, an `.avi`, `.wmv` or `.asf` output for an H.264/HEVC encode or a stream copy of B-frame video, whose presentation times they do not store, or an `.flv` one, where a seek to the start of B-frame video fails),
`media_path_is_url` (`subfile,...:` included), `media_path_is_playlist` (an HLS, DASH, IMF or ffconcat playlist given as media, DASH and IMF told by content whatever the file is called), `media_path_has_line_break` (a path with a line break, which a concat list cannot hold), `path_outside_roots` (an input or output outside the directories `FFMPEG_SKILL_ROOTS` names, see `docs/contract.md`, "Invocation"),
`output_looks_like_option` (an output starting with `-`, other than `-` for stdout), `output_extension_missing` (a media output with no file extension, which leaves ffmpeg no container to choose), `output_extension_unknown` (a media output whose extension this ffmpeg build maps to no muxer, such as `out.xyz`, with no `-f`), `output_extension_unsupported` (a `.wma` output the run would encode into; `.wma` is written only as a stream copy of WMA sound), `output_extension_audio_only` (an audio-only extension such as `.wav` or `.m4a` for a run that writes a picture), `output_path_taken` (two files one run writes share a path), `media_path_not_a_file` (a FIFO or device as input), `input_is_directory`, `input_empty` (0 bytes), `input_not_media` (ffprobe cannot read it as media) and `input_permission_denied` (the file, or a directory on the way to it, is not readable by the user; a path that is not there stays "input not found"), `still_unreadable` (a file with an image name that ffmpeg cannot decode as one; for `sequence.py`, a frame of the sequence that does not decode, when its decode check completes; when the check cannot be made a note says so and the encode runs), `silence.py --timemap`'s `timemap_path_taken`, `join.py --copy`'s `join_copy_mismatch`,
`render.py`'s `plan_*` reasons, `--codec av1`/`prores`'s `encoder_missing` and
`encoder_list_unreadable`, and `--transcribe`'s `asr_engine_missing`, `no_speech`, `engine_failed`
and `english_only`), and `error.details`, the facts the message is written from, so a
caller never parses the prose:

```
"error": {"kind": "input", "message": "refusing to overwrite existing output 'out.mp4': ...",
          "code": "INPUT_INVALID", "retryable": false, "hint": "pass --overwrite, or choose another -o path",
          "reason": "output_exists",
          "details": {"outputs": [{"path": "out.mp4", "resolved": "/abs/out.mp4", "size": 48213, "mtime_ns": 1729660000000000000}]}}
```

A tool that runs another (`render.py` stages and plans) forwards the child's `reason` and
`details` in its own `error`. Both are absent on a failure that is not a refusal, like `hint`.

A `timeout` or `interrupted` failure exits 124, or 130/143, whether the tool or a child tool it ran
was stopped (`export.py --normalize`'s loudness pass, `render.py`'s stages, check, executed plan and
pack destinations, `waveform.py`'s title and captions pass the child's code on). Its message ends "nothing was written" only when
that is so: once a tool has written its deliverable and runs a further step on it
(`export.py --normalize`, `render.py`'s chapters and check stages), the message names the file,
says it is kept without the step that was stopped, and the document carries it as `output`
(3.1.6, #415).
