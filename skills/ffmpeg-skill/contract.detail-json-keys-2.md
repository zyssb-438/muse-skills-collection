# ffmpeg-skill contract detail: JSON keys, 1.17.1 to 1.18

Detail for `docs/contract.md`; part of the same contract.

## JSON output keys, continued

Per-tool keys added in 1.17.1, all additive:

| key | tool | what it holds |
|---|---|---|
| `caption` | `render.py` | the caption stage's own block, forwarded verbatim from `caption.py` (the cue-layout counts plus the fit-size keys above), so a template run can be read for `split` and `size_used` without re-running the stage. `null` when the project has no captions stage — and also when the captions stage came from the `--cache` (a cache hit carries no stage document, so a second `render.py … --cache DIR` run reports `caption: null` while `stages_done` still lists `captions`). `caption.py --mode mux` writes no `caption` block at all |
| `cues_burned`, `cues_outside` | `caption.py` | siblings inside the `caption` block, **burn mode only** (2.2.6): `cues_burned` counts the non-blank cues that overlap `[0, duration]` of the video and are drawn, `cues_outside` the non-blank cues wholly outside it (each also named in `notes`). A burn where none is visible — every cue after the end, every cue blank, an `--ass` with no `Dialogue` lines — is refused with `kind: input` instead of reporting `verified: true`; `waveform.py --srt` passes that refusal on with the same kind |
| `text_unchanged` | `caption.py` | a sibling inside the `caption` block, **burn mode only** (`--mode mux` never touches the text and omits the key): `true` when the drawn text equals the cues that were handed in — nothing transcribed, no cue dropped, no cue **split** across two consecutive cues and no glyph stripped (`--emoji none`). Wrapping, line breaks and timing do not count: the words are the same. This tool never rewrites, shortens or translates a cue, so the key is a statement of what happened, not a judgement of the text |


`scenes.py --find TEXT --words FILE` (#692) adds `find`: `{text, words_file, count, nth, matches:
[{text, start, end, confidence, words: [first, last]}]}`, the times the words file gives, and the
indices `cut.py --word-segments` takes. A run with `--find` measures nothing else (no `scenes`). Not said
is `status: completed` with `matches: []` and a note; a words file with an untimed word is refused,
`kind: input`.

`audio.py --gain-envelope FILE` / `--gain-point T=DB` (#808) adds `gain_envelope`: `{points, interpolation, target,
first_t, last_t, measured}` and, in a real run of the main track where the envelope alone changes its level
(`measured: true`), a verification step `gain_envelope`: `{tolerance: 0.5, windows: [{start, end, expected_db,
measured_db, ok}], ok}` (`reason: not_measured`, `ok: false` when no window could be read). A dry run, a bed
(`--gain-envelope-target music|effects`) and a run that changes the level some other way too have `measured: false`
and no step. A bed target without a start keeps #808's output-length bound; with a start, `t` is the bed's
own time from where its sound begins and points are bounded by how far the bed is heard (one pass unless
music loops, and never past the output's end). Refused before ffmpeg runs,
kind `input`: `gain_envelope_invalid`, `gain_envelope_order`,
`gain_envelope_range`, `gain_envelope_past_end`, `gain_envelope_conflict`.

`audio.py --limit --limit-mode true-peak` (#806) adds `limiter`: `{mode: "true-peak", ceiling_dbtp,
oversample: 4}` (absent in the default `sample` mode, which is unchanged), and, in a real run, a
verification step `true_peak`: `{expected: the ceiling, measured: the written audio's true peak in dBTP, tolerance: 0.1,
ok}` (`reason: not_measured`, `ok: false` when it could not be read; `reason: silent`, `measured: null`
for digital silence). A dry run shows the plan and measures nothing.

`loudness.py --measure-only --bands GRID` and `--stereo-width` (#805) add `bands` and `stereo_width`
beside the unchanged `measured`: the average level per octave or third-octave band (unweighted dBFS,
over the blocks a gate keeps, edges as used) and the L/R correlation and side-to-mid ratio. A level
or a width that could not be measured is `null` with a note, never a number; `decode_passes` says
how many decodes the block took (1; the `measured` pass is another). Details in `references/scripts.md`.

`audio.py --eq BAND` / `--eq-file FILE` / `--eq-max-gain DB` (#804) is a typed parametric EQ on the main track
(after `--voice`, before `--gain` and the dynamics; refused beside `--track`). A band is `TYPE:FREQ[:GAIN][:q=Q][:order=1|2]`,
TYPE `peak`, `lowshelf`, `highshelf`, `highpass` or `lowpass`, or an object `{type, freq_hz, gain_db, q, order}` in a
`{"bands": [...]}` file; a curve file is `{"grid": "octave" | "third_octave", "gains_db": {centre: dB}}`. Ranges: frequency
20 Hz..min(20 kHz, 0.45 x the rate the bands run at, the track's or `--sample-rate` when that is lower), gain -24..+24 dB,
Q 0.1..20, at most 31 bands; each is refused before ffmpeg runs, a dry run included, as `eq_out_of_range` (never clamped),
an unreadable band as `eq_band_invalid`, a gain beyond `--eq-max-gain` (either sign; a curve is held to it as asked and as
applied) as `eq_over_max_gain`, a centre the grid lacks as `eq_grid_centre`, a bad file as `eq_file_invalid`, and
`--eq` with `--eq-file` (or `--eq-max-gain` with neither) as `eq_flags`. The result adds `eq`: the bands applied, in order,
`{type, freq_hz, gain_db, q[, order][, target_db]}` (`gain_db` null for a pass band; a dry run lists the plan), and for a curve
`eq_curve: {grid, q, max_fit_error_db}`. A band that can raise the level adds, in a real run, the verification step `eq_peak`:
`{expected: "below -0.01 dBFS", measured: the written audio's sample peak, ok}`, `ok: false` with `reason: clipped` when the
peak is at full scale, `not_measured` when it could not be read, `silent` for digital silence.

`audio.py --pan`, `--music-pan` and `--effects-pan` (#809) add `pan`: one entry per panned source keyed by
its flag, `{position, law, mode, gains_db: {left, right}}` (absent without a pan). `mode` is `place` for a mono
source written as stereo and `balance` for a stereo source (each side kept in its channel, the far side
lowered by the law); `gains_db` is null for a side the pan silences. The refusal reasons are `pan_range`,
`pan_conflict` and `pan_channels`, all `kind: input`.

Per-tool keys added in 1.18.0, all additive:

| key | tool | what it holds |
|---|---|---|
| `shots` | `scenes.py --shots` | `[{start, end, label, flow_magnitude}]` per detected scene, `label` one of `static`/`pan`/`motion` from a lightweight block-matching optical-flow proxy (frames decoded at 4 fps, 48x27, no external dependency). A shot too short to sample two frames is `static` with `flow_magnitude: 0` |
| `audio_peaks_db` | `scenes.py --audio-peaks` | `[{time, level}]`, measured dBFS loudness peaks. A **new** key: the pre-existing `audio_peaks` (always reported, unrelated unitless RMS figures used for `--highlights` scoring) keeps its 1.0 meaning unchanged |
| `speech` | `scenes.py --speech` | `[{time, speech_music_ratio}]`, a per-second zero-crossing-rate ratio against the file's own median — a measured proxy, not a speech/music classification |
| `motion_centre` | `cropdetect.py --motion-centre` | `[{time, x, y, x_frac, y_frac, motion}]` per second, sampled over the same windows as the crop-bar detection. `x`/`y` are source pixels, `x_frac`/`y_frac` a 0..1 fraction of `source_width`/`source_height`. Those two sizes are the displayed frame (a 90° or 270° rotation swaps the stored size), the same frame the crop rectangle and `crop.py` use. A window with no measured motion reports `x`/`y`/`x_frac`/`y_frac: null`. Report only — this tool never picks a reframe |
| `speech_aware`, `speech_aware.breaths` | `silence.py --speech-aware` | `{min_silence, floor, breaths_kept, breaths_kept_seconds, breaths}`. `breaths` are the sub-`--min-silence` gaps kept because they sit inside a sentence; the removal list (`silences`, `keep`, `removed_seconds`) already reflects the speech-aware classification. Composes with `--filler` through the same `keep_ranges()`/`merge_spans()` pipeline, so `--speech-aware --filler` produces one removal list |
| `sources` | `sync.py` | `[{path, offset_s, confidence, drift_ppm}]`, one entry per SOURCE. Present for every run, including the original single-SOURCE shape (where it mirrors the top-level `second`/`offset_seconds`/`confidence` additively). With 2+ SOURCEs it is the *only* per-source shape: there is no top-level `second`/`offset_seconds` because there is no single pair to put there |
| `switch_mode`, `min_shot` | `multicam.py --switch energy` | `"energy"` and the `--min-shot` value used (default 1.5s), alongside the existing `cuts` (`[[start, end, camera], ...]`) which already carries the camera index for `--edl`'s companion cut list |
