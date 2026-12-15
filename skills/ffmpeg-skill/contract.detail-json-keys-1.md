# ffmpeg-skill contract detail: JSON keys, 1.13 to 1.17

Detail for `docs/contract.md`; part of the same contract.

## JSON output

`wrote` is the document's first line after `status` when a media file was written: its length, `(ASKED N s: M s
longer|shorter)` when that misses `expected_duration` by more than 40 ms, the frame and rate, and
whether it holds picture and sound. It restates measured fields for a reader of the top of the
document; a program reads `probe` and `duration_error_ms`.

The common result writer computes `verified` from the output probe or an equivalent
artifact check and requires every verification step to pass. `lossless` is true
only when a successful FFmpeg stream-copy write can be traced to the current
output and the run recorded no re-encode. Stream copy can still trim the timeline,
change metadata or drop tracks.

Under `--dry-run`, both flags are false. Top-level output measurements such as
`output_duration`, width and height are absent or null until measured. Timing
targets such as `expected_duration` and measurements of existing inputs remain available.
`probe.py` reports null for facts about a pending input.

Non-finite numbers never reach a `--json` document (2.2.6): every tool prints through one
writer that turns `-inf` / `inf` into the strings `"-inf"` / `"inf"` (the spelling
`loudness.py` already used for a silent input) and NaN into `null`, then serialises with
`allow_nan=False`, so a strict JSON parser reads every document. A silent file's loudness is
therefore `"lufs": "-inf"`, never `-Infinity`.

`audio.py` (2.2.6) measures the whole-file peak of every `--music` / `--replace` / `--effects`
file and, under `--duck`, of the voice: at or below `--silence-threshold` (default -50 dBFS)
the track is silent. `--on-silent warn` (default) mixes it and adds `silent: [{flag, path,
peak_db}]` plus a `notes` line; `--on-silent fail` names it in the single `kind: input`
refusal's `problems` with reason `"silent (peak X dBFS)"`. A real run measures every file
that exists. `export.py`'s `loudness` gains `silent: true` for a silent output, whose note
says "output audio is silent" instead of recommending `loudness.py`.

Per-tool keys added in 1.13: `audio` (`audio.py`) reports the mix it built — the
`--voice` level, `stereo_widen`, whether an `--effects` bed was mixed, and with
`--music` the `music_volume` plus a `duck` object naming the threshold (dB and
linear), ratio (the sidechain gate's 9000 since A134), attack, release and `amount_db`
(the depth in dB the bed is lowered under speech) actually used, or `null` when `--duck` was not
given. Since #486 `audio.py` also reports `timing`, `{tempo, atempo, length_samples, sample_rate}`:
the `--tempo` factor and the atempo stages (each 0.5..2.0) it was built from, `--length-samples`,
and the rate that count is in (`null` before a pending input is measured); with
`--length-samples` a `length_samples` verification step decodes the written track and counts its
samples (`expected`, `measured`, `tolerance_samples`: 0 for PCM/FLAC/ALAC, one codec frame for a
lossy codec; `reason: not_measured` and `ok: false` when the count cannot be read).
Since #487 `audio.py --sample-rate HZ` resamples the output and `--channel N` keeps one channel by
index (0-based); the `audio` block reports `channel` and `sample_rate` (`null` when not asked), and
each is read back from the output by probe as a verification step, `sample_rate` and `channels`
(`{expected, measured}`; 1 channel, or 2 with `--stereo`; `reason: not_measured` when probe cannot
read it).
Since #816 the `audio` block also reports `music_start` with music and `effects_start` with effects,
in seconds (default 0). A bed is mixed sample by sample with the main sound, so bed sound mixed after a gap in the main
sound's timestamps plays later on the file timeline by the gap, with or without a start. For a non-zero start and known mix rate, the bed is resampled to that rate
before a sample-unit `adelay` of `round((start - lead) * rate)` samples, where `lead` is a late main
sound's start offset beside a copied picture (0 otherwise), however small; a dry run with no known
rate plans an integer-millisecond delay. The delayed bed's timestamps are then set from its sample count
(`asetpts=N/SR/TB`), because on FFmpeg 7.1 and 8.0 `adelay` padding can have unset timestamps that the bed's trim drops. A zero start leaves the bed where it is without the option and adds
neither filter. A non-zero start must not precede that offset, and must be strictly before the
earliest known of the processed main sound's end, the written output end and the input length the
bed is cut to (`--length-samples` may shorten that bound but does not extend it). An end that is not
known is left out of the bound; with none known (a pending input under `--dry-run`) there is no such
check. Beside a copied picture, a non-zero start is refused when an MPEG-TS/PS `--replace` file has
its own picture and a positive sound offset; extract its sound to WAV or FLAC first.
`loudness.py` reports `measured` (the input's loudnorm measurement,
including `input_lra`) and `targets` (the requested lufs / tp / lra).
`check.py --platform podcast` adds two informational rows to `checks`,
`channels` and `chapters`.

Per-tool keys added in 1.16, all additive (no 1.15 key is removed, renamed or
given a different type):

| key | tool | what it holds |
|---|---|---|
| `caption` | `caption.py` | the cue-layout counts the run only printed before (`shifted`, `wrapped`, `rebalanced`, `split`, `extended`, `dropped`) plus `wrap` (`"phrase"` or `"measured"`) and `phrase_breaks`, the number of cues a phrase rule broke somewhere the 1.15 width rule would not. `broken_inside_word` (1.18.4) counts atoms hard-sliced at the live column's edge because they did not fit alone even at the size floor — never a rewrite, the sliced pieces are the exact original characters. `overlong` is now residual: it fires only when even a single character is wider than the column |
| `tracks`, `subtitle_tracks` | `caption.py --mode mux` | one entry per subtitle stream in the output — `{index, file, language, title, codec, default, cues, kept_from_input}`; a stream the input already carried has `file: null` and `kept_from_input: true`. `subtitle_tracks` is the total. Every field describes the file as written, not as asked for: an MPEG-4 output reports `title: null` (the muxer stores none) and `default: true` on its first track (the muxer always enables it), each with a `notes` line |
| `auto_chapters` | `metadata.py --auto-chapters` | `{source, min_chapter, max_chapters, proposed, kept, titles, chapters, description_block, files}`. `titles` is always `"placeholder"`: the machine-readable form of "the skill did not name these". Each chapter carries its `evidence` (`start`, `silence`, `scene`, or `silence+scene` with the span, its length and the cut time) |
| `audiogram` | `waveform.py` (video mode) | `{style, background, image, position, vis_height, platform, captions, title, stages, verified}`. `background` is `"image"` or `"color"`; `verified` is true when the render probes at the asked-for frame size, frame rate and within 0.05 s of the source audio, and is `false` under `--dry-run`, where nothing was rendered to verify |
| `waveforms`, `planned_waveforms` | `waveform.py --at` | One row per requested PNG, `{output, time, start, end, window_seconds, marker_x}`. Times are on the input's clock. A dry run uses `planned_waveforms` with `verified: false`. A real run lists `waveforms` and checks each PNG's codec and dimensions under `verification`. |

Per-tool keys added in 1.17, all additive:

| key | tool | what it holds |
|---|---|---|
| `fit_size`, `size_requested`, `size_used`, `size_floor`, `size_pct_height`, `shrunk`, `fit_scope`, `fit_exhausted` | `caption.py` | siblings inside the same `caption` block: which mode fitted the size (`auto`/`on`/`off`), the size asked for and the size used in ASS units, the floor (13 = 4.5 % of the frame height), that size as a percentage of the frame, how many cues the shrink rescued, `file` or `cue` scope, whether the floor was reached with cues still split, and `size_source` (`input`, or `platform-frame` when a plan was written before the input existed). `size_used` is `null` when there was no geometry to fit against at all, and when no fit ran (a `--transcribe --dry-run` has no cues yet; a stated `--size` or `--fit-size off` is the size used and is reported); `fit_scope` is the scope applied: `cue` only on the generated-ASS route, `file` (with a `notes` line) when `--fit-size-scope cue` met the plain SRT burn |
| `beats`, `beat_grid` | `scenes.py --beats` | the measured beat times, and `{supported_beats, tempo_bpm, interval, confidence, phase, onsets, supported, unsupported, method, step_s, range_bpm, usable}`. `supported_beats` is the subset of the regular grid that a measured onset marks — the only list a tool that moves a cut may snap to. `usable` is `confidence >= --min-confidence`; a low confidence is reported, not refused — `scenes.py` measures, it does not act |
| `snap` | `cut.py --snap beats`, `render.py` | `{mode, tolerance, confidence, tempo_bpm, grid, grid_points, moved, snapped, unchanged, source}`. `grid` is `"supported"`: points are moved only onto grid points a measured onset marks, never onto the regular grid's continuation through a silent passage. `moved` has exactly one row per in/out point given (`from`, `to`, `delta`, `snapped`, `beat_index`) — a point is never added or dropped, and `to` is always either a measured beat or the caller's own value |
| `filler`, `removed_seconds_total` | `silence.py --filler` | `{lang, source, engine, words, removed, removed_count, removed_seconds, removed_words, word_timings, list, warnings}`. The existing `removed_seconds` is unchanged in name and meaning — the seconds of *silence* removed, which is what it has always held — and `removed_seconds_total` is the additive sibling covering silence plus filler |
| `jobs`, `jobs_requested`, `wall_seconds`, `item_seconds_total`, `timed_out` | `batch.py` | the parallelism actually applied and the number asked for, the batch's wall clock, the sum of the per-item times (so the speed-up can be quoted), and whether the shared timeout budget ran out. A timed-out item carries `"skipped": "timeout"` in its result row |
| `timeline` | `render.py --export-timeline FILE` | `.xml` writes Final Cut Pro 7 XML / XMEML v5 for Premiere Pro and Resolve; `.fcpxml`, `.edl` and `.otio` remain available. `{format, rate, duration, frames, clips, transition, transition_frames, music, markers, notes, not_exported}` holds the written timeline's own numbers (`rate` is exact, `"30000/1001"` for 29.97) and what the project asked for that an editor timeline cannot carry. XMEML carries the cut, constant speed, video dissolves, linked clip audio, music and markers; it writes a matching audio crossfade when both adjacent clips have sound, and its `notes` says when sound on only one side is cut at a written picture dissolve or when no picture dissolve is written. `not_exported` lists overlays, fit/reframe, captions, graphics, audio processing and the other project operations the neutral timeline does not carry. Nothing is encoded (`commands: []`); `verified` means the file was written and reads back as its format (`verification` step `parse`) -- not that an editor opened it |
| `templates` | `render.py --list-templates --json` | one row per shipped template: `{template, destination, frame: {width, height} or null for an audio destination, fit, max_duration, lufs, safe: {top, bottom, left, right}}` (unreleased: before, the table was printed under `--json` too). `render.py --init FILE --json` prints the plain success document with `output` the file it wrote |
| `cache` | `render.py --cache` | `{dir, ffmpeg, hits, misses, miss_reasons, saved_seconds, entries}`, plus `would_hit` under `--dry-run`. `miss_reasons` (unreleased, additive): `[{stage, reason, ...}]`, `reason` one of `not_cached`, `sidecar_missing`, `artifact_missing`, `sidecar_corrupt`, `artifact_truncated`, `no_output_path`, `destination_not_owned` (a file already at the stage's path in `--work` is not one this render wrote). The ffmpeg build banner, the skill version, the contract version, the forwarded flags (`--fast`, `--codec`, …), the GPU setting (`FFMPEG_SKILL_HW` and whether `--hw`/`--no-hw` made it explicit) and the output's extension are all part of every key, so a cache is never reused across any of them — a `--fast` draft is never served to a run that did not ask for one |
| `render_path`, `render_path_reason` | `render.py` (#357) | `fused` when the picture and the sound were encoded once, `staged` when every stage wrote a file of its own (`--staged` asks for it). Fused needs one uncut clip whose stages are `fit`, `captions` and `loudness` (each optional) before a platform `export`: fit, caption and loudness are run as themselves up to their encode, against the frame fit plans (an internal variable between `render.py` and its children, not a flag), and the export reads the source through their filters, the loudness measured on the source. `render_path_reason` is `null` when fused, else one code: `staged_requested`, `cache`, `stop_after`, `preview` (a preview never writes the final), `no_encoding_export`, `export_not_a_platform_preset`, `clips_cut_or_joined`, `audiogram_stage`, `silence_stage`, `graphics_stage`, `overlays_stage`, `audio_stage`, `source_variable_frame_rate`, `source_rotated_or_anamorphic`, `source_hdr`, `source_subtitle_or_data_streams`, `source_several_audio_tracks`, `fit_not_planned`, `captions_not_planned`, `loudness_not_planned` (the stage refused its plan: the staged path runs it and says why), `fit_not_one_picture_chain` (a retime, trim or fade), `fit_changes_frame_rate`, `captions_not_one_picture_chain` (emoji drawn as overlays). Fused, `stage_pictures` has no `fit` entry (fit wrote no file to measure) and the loudness stage's check is made on the delivery the export measured. On a result that reached the delivery |
| `intermediate_preset` | `render.py` | The x264/x265 preset the stages before an encoding export ran at: `--intermediate-preset`, default `superfast` since 2.16 (`veryfast` in 2.15). `null` when no stage received it: no encoding export was reached, `--fast`, `--stop-after` before the export, a `copy` export, or nothing but the export encoded. Present on every render result, early stops included |
