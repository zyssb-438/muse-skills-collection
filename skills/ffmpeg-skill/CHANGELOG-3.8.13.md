# Changelog detail — 3.8.13 down to 3.8.13

Verbatim release notes, as originally published, for 3.8.13 down to 3.8.13: audio duck/limit/fade/bitrate semantics, sync confidence, multicam switch/drift, scenes highlights and sheet at scale, silence margins and EDL timing, smart-cut GOP copy, Matroska duration tags, WAV selection on FFmpeg 9. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.8.13

_Automated release: version and notes generated from pull requests merged since 3.8.12._

### Fixed

- **`audio.py --duck-amount` is the depth in dB** (audit A134). It was a sidechain compressor's
  ratio (`max(2, amount/3)`), so 0 and 3 ducked the same 9.7 dB on the test's speech and 60
  ducked 18. The bed is now lowered by the amount under speech and left at its level in the
  pauses (a sidechain gate keyed by the speech; measured 3.0, 12.0 and 30.1 dB for 3, 12 and 30),
  also when the voice track starts with digital silence. The result's `duck.ratio` is the gate's
  (9000); `--duck-threshold`, `--duck-attack` and `--duck-release` keep their meaning.
- **`audio.py --limit` and `--voice strong`'s limiter hold their ceiling with `--music` or
  `--effects`** (A129): they ran on the voice before the beds were mixed in, and
  `--limit-ceiling -6` wrote a 0 dBFS file. With a bed they run on the mix, before it is
  encoded; a lossy output can still peak over the ceiling (`loudness.py` measures the written file).
- **`audio.py --music-fade-out` fades a bed shorter than the output** (A142) at the bed's end; it
  was timed on the output's end, after the bed had stopped at full level. A `--music-loop`ed bed
  is faded at the output's end, as before.
- **`audio.py --bitrate` and `loudness.py --audio-bitrate` reach an audio output's codec** (A143):
  `.m4a`/`.aac` were 256k and `.mp3` `-q:a 0` whatever was asked. Given, the rate replaces the
  extension's setting (`.mp3` is then CBR); not given, nothing changes. `.wav` and `.flac` refuse
  it (`kind: input`). `loudness.py` reports an unpinned `.m4a` as the 256k it is written at (it
  said 192k), its overshoot retry for one is 320k (it re-encoded at 256k), and a pinned rate is
  reported as `audio_bitrate_used` for `.mp3`/`.ogg`/`.opus` too.
- **`audio.py --help` gives the dynamics filters' own defaults in dB, and a knee's whole range can
  be asked for** (A135): the compressor threshold default is -18.06 dB (not -12.4), the gate's
  range -24.26 dB (not -6.1), and `--comp-knee`/`--gate-knee` take 0..18.06 dB, the filters'
  linear 1..8 (default 9.03 dB); they took 1..8 dB, linear 1.12..2.51.
- **`sync.py`'s confidence no longer takes the peak's own neighbour as the runner-up** (A126): an
  exact match read 0.59 and a tie between two offsets 0.50. A file against itself or a shifted copy now reads
  above 0.95 on the test's bursts, and a tie at most 0.5. `multicam.py`'s confidence is the same measurement. The benchmark figures in
  `references/scripts.md` were measured before this and were not re-run.
- **`sync.py --help` states the correction the code applies** (A133): a positive offset delays the
  second file; the help said it is shifted earlier.
- **`multicam.py --switch` refuses ranges that overlap** (A132, `kind: input`, a dry run too):
  both were rendered, so the overlap's picture played twice and every later cut ran behind the
  sound.
- **`multicam.py --fix-drift` retimes a drifting camera's picture with its sound** (A130): the
  sound was resampled to the reference clock and the picture was not, so a 2000 ppm camera's
  59 s range ran 0.12 s long and the next cut came four frames late. `--write-project`'s clip of
  a retimed camera carries the ratio as `speed`, so render.py plays it as long as the direct render does.
- **`scenes.py --highlights` ranges start at or after their scene's cut** (A139): a window could
  start on the 0.5 s grid point before it, up to 0.5 s into the previous shot. The start and end
  are rounded inward to the hundredth they are written in.
- **`scenes.py --sheet` with thousands of scenes is written** (A138): its select expression passed
  Linux's 128 KiB argument limit at about 2,400-3,000 scenes and the run ended in an OSError
  traceback with no JSON. A filter graph over 100,000 characters (8,000 on Windows) in a command
  the shared runner's `run()` or `run_analysis()` starts is now handed to ffmpeg in a temp file;
  the recorded command keeps it inline. Run here on FFmpeg 6.1 only (`-filter_script:v`,
  `-filter_complex_script`); 7.0 and later get `-/filter:v`, `-/filter_complex`, not run here.
  The sheet no longer selects with one expression a scene long: FFmpeg 7.1 and later refused the
  3,000-term one (ENOMEM while parsing it). The scenes are dealt to branches of at most 64 terms,
  each a balanced sum, merged back in time order (`interleave`).
- **Decoded audio for analysis takes 4 bytes a sample, not ~32** (A140): `scenes.py` held a list
  of Python floats for the whole file (~2.3 GB an hour by default), as did `multicam.py --switch
  energy` per camera, `sync.py`, `cut.py --snap beats` and `loop.py`'s seam check. The values are
  the same; the decode is still held whole.
- **The beat grid keeps its refit when the tempo sits on a `--beat-range` bound** (A146): 90 BPM
  under `--beat-range 60-90` was measured 89.76 BPM and ended 80 ms off a 30 s click track
  (`scenes.py --beats`, and `cut.py --snap beats` through the same grid).
- **`waveform.py` of an audio input writes `<name>_waveform.mp4` by default** (A137): a `.wav`
  input failed in the WAV muxer and a `.m4a` one got an H.264 video named `.m4a`. `-o` with an
  audio extension is refused (`kind: input`).
- **`silence.py` keeps no margin where there is no speech** (#462 A40). A silence that starts where
  the sound starts, or runs to where it ends, is removed from the file's start or to its end. It
  used to keep `--margin` there as a piece of dead air of its own, with a jump cut after it; FFmpeg
  6.1 closes a trailing silence at the end of the file, so the last one kept its margin too.
- **`silence.py --edl` is written once the cut exists** (#462 A41), like `--timemap`: a run refused
  for an existing `-o`, `-o` the input or nothing kept left an EDL that then blocked the corrected
  retry. The same for `scenes.py --highlights --edl` beside a refused or failed `--sheet`, and
  `multicam.py --edl` / `--write-project` beside a failed render.
- **`silence.py`'s `cut_points` are measured on the file's clock** (#462 A42): with a sound that
  starts late, each level was read that far after the cut.
- **`silence.py` never keeps a range before 0** (#462 A43): with a picture that starts after the
  sound off its frame grid, the first bound of `keep`, `--edl` and `--timemap` could snap to a
  negative time, and `cut.py --segments` refused that EDL.
- **`silence.py --list` / `--filler-list` with an audio `-o`** report the ranges the audio run
  cuts, not frame-snapped ones (#462 A48).
- **`silence.py --max-cuts` counts removal ranges, as its help says, and no longer refuses
  `--list` or `--filler-list`** (#462 A49). Its refusal names the likely cause (a threshold that
  catches speech) instead of a filter-graph size the chunked re-cut no longer has.
- **`cut.py --smart` copies the last GOP of a cut that runs to the end of the video** (#462 A44)
  instead of re-encoding it, and **a smart cut to `.mkv` from an MP4/MOV source is checked against
  Matroska's 1/1000 time base** (#462 A45) instead of always falling back after the whole cut was
  built.
- **`cut.py`'s re-encoded single-range audio extraction keeps a late sound's offset** (#462 A46):
  `-o part.wav` / `.flac` (and other re-encoded audio outputs) from a source whose sound starts after
  its picture pads it from 0, as `--segments --accurate` does, instead of moving it earlier and
  writing a shorter file. A stream copy of the sound (`.m4a` without `--accurate`) is unchanged.
- **`cut.py --remove` to a video output leaves out a leftover with no frame of the picture**
  (sound after the last frame or before the first) with a note, instead of refusing it as a
  segment the caller never gave (#462 A51). A removal that leaves only such sound is refused.
- `docs/contract.md` and `references/scripts.md` no longer say the `--timemap` drifts over many cuts
  (#462 A47): since #409 its times are the exact sums of the rendered ranges.
- **A fade-out longer than what it fades still ends silent**: `audio.py --music-fade-out 5` on a
  2 s bed (not looped) started at 0 with its whole 5 s and left the bed at 60% gain where it
  stopped; `--fade-out` longer than the output did the same. The fade is cut to the bed (the output).
- **`audio.py --duck` ducks on speech just over `--duck-threshold`**: the gate kept agate's soft
  knee, which opened it about 2 dB over the threshold, so speech peaking 1.5 dB over it left the
  bed at its level. The knee is hard (`knee=1`).
- **A Matroska/WebM stream's length is read from its DURATION tag as the end it is**: the tag is
  where the stream ends on the file's clock, and it was taken as a length. `cut.py --remove` of a
  .mkv had no picture end (it read only a stated duration), so a sound-only leftover was kept
  without a note and `--remove 0-6` wrote the sound alone; `silence.py` put the end of a sound
  from 1 s to 6 s at 7 s and kept a margin of dead air after the last word. The shared reading
  (`own_length()`, `own_end()`) also serves the stream-length and decode checks, `check.py`,
  `export.py`, `loop.py`, `loudness.py` and `audio.py`'s bed.
- **`multicam.py --fix-drift --write-project` writes the drift ratio as a clip's `speed`**, which
  render.py plays it at, so the project's clips last what the direct render's do.
- **`multicam.py --write-project` states a cut between its clips** (`"transition": {"type":
  "none"}`). It named no transition, so render.py crossfaded 0.5 s at every switch: the project
  ran 0.5 s a switch short of the direct render and each later switch came early.
- **`multicam.py --switch` refuses a range shorter than a millisecond** (`kind: input`): the cut
  list is written to the millisecond, so it was a `0.000-0.000` line that `cut.py --segments`
  refuses (the sibling of the `scenes.py --highlights` range above). A gap or a clipped range that
  short (`--switch "0.0004-3:1"`) goes to its neighbour.
- **`scenes.py --sheet --dry-run` on an input an earlier step has yet to write plans its one tile**
  instead of a traceback (no scene was measured, and the sheet's select recursed on an empty list).
- **`scenes.py --highlights` never writes an empty range**: a pick shorter than the hundredth it is
  written in was `0.00-0.00`, which `cut.py --segments` refuses. Such a pick is left out with a
  note, and a run where none fits is refused (`kind: input`) before any `--edl` is written.
- **`waveform.py -o` refuses every audio-only extension** (`.aif`, `.aiff`, `.caf`, `.wma` too),
  a dry run as well; they failed in ffmpeg's muxer, or were planned.
- **`audio.py --music-fade-out` ends where the bed is cut**: at the main track's end when
  `--length-samples` makes the output longer (the fade sat past the trimmed bed), and on the bed's
  timestamps when its sound starts late in its file (a fade timed on the length ran over the
  bed's first second and silenced the rest).
- **A WAV this skill has just written is read as a WAV on FFmpeg 9.0.2.** Its MPEG-TS probe outscores
  the WAV one when the PCM holds `0x47` at a transport packet's spacing (a steady tone can), so
  ffprobe read the finished file as a broken transport stream and the run failed with "output
  verification failed ... End of file" (`audio.py --voice strong --music` on the test's sines). The
  probe is given `-f wav` for a file that opens with a RIFF/WAVE header. A WAV like that given as an
  input still meets the same misread inside ffmpeg on 9.0.2 (#518).
- fix: the open items of audit #462 (cut, smart cut, silence) and #459 (audio, sync, multicam, scenes, waveform) (#516)

