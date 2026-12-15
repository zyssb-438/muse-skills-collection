# Design decisions — detail 03: 2.7.0 — a second speech engine … 2.10.9 — doctor's FFmpeg advisory and the Python 3.9 deprecation

Detail for [docs/design-decisions.md](docs/design-decisions.md). Second speech engine, cuts that say what they did, displayed-frame geometry, accurate-cut start, delogo, video layers, FFmpeg 8.0.1, doctor advisory and Python 3.9 deprecation.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## 2.7.0 — a second speech engine

- **`auto` picks Parakeet only for English.** The default Parakeet model (tdt-0.6b-v2) is
  English-only and transcribes other speech as English-shaped nonsense. A named `--language`
  decides; without one whisper.cpp's detector (the smallest multilingual ggml model, a second
  or less) decides. When neither can name the language, a Whisper engine that can run goes first
  (Parakeet only if every Whisper engine fails): a fast English transcript is not worth a
  confidently wrong one. When no Whisper engine is installed, or every one failed, the
  English-only model is not run at all (4.0.0): the call is refused before anything is transcribed
  or written (`reason: english_only`, or `engine_failed` when a Whisper engine ran and failed), and
  the refusal names the flag that names the language. Until 3.x it ran on English assumed and a
  top-level `notes` line said so; a note is read after Japanese has been burned in as English
  words, and a caller that reads `verified` never read it. The price: English speech on a machine
  with only Parakeet needs `--language en`. "Goes first" means a Whisper engine that detects the language: whisper.cpp
  is passed `-l auto` when nothing named the language (its own default is `-l en`, which decoded
  every unnamed language as English, in 2.5.1 too), else the named or detected one, and an
  English-only Whisper model (`base.en`, `ggml-*.en.bin`, quantised too: `ggml-base.en-q5_1.bin`) does
  not count as one for routing. Known gap: with whisper.cpp as the only engine and such a model, undetected
  speech is decoded as English.
  A named `--engine parakeet-*` runs as asked: naming the engine is naming what it does. A
  multilingual (v3) Parakeet model named with `--model` or `PARAKEET_MODEL` assumes nothing and
  runs under `auto`; an English-only one named with `--model` is not run on speech nobody named.
  Tests: `test_no_language_and_only_an_english_only_parakeet_is_refused_before_it_runs`,
  `test_an_english_only_parakeet_is_not_the_last_resort_when_every_whisper_engine_fails`. Measured on 8 min of LibriSpeech
  (contributor's figures, Apple Silicon): parakeet-mlx v2 2.8% WER at ~120× real time, whisper
  large-v3-turbo 2.4% at ~39×. Tests: `ParakeetRoutingTests`, `ParakeetEngineTests`,
  `UndetectedLanguageTests`, `WhisperLanguageTests`, `AutoRoutingFallbackTests`.
- **A Whisper engine that failed is a failure, not silence.** Undetected speech goes to Whisper
  first, so a Whisper failure has to read as one for Parakeet to be tried after it. A
  faster-whisper whose model would not load (an offline first run) raised inside its worker
  thread, the exception was swallowed and the run was refused as "found no speech"; it now logs
  "found but failed" and the next engine is tried, as a failed whisper.cpp always was. An engine
  that ran and returned no segment is still `no_speech` (`AsrNoSpeechTests`). For word timings,
  undetected speech gives every Whisper engine its turn before Parakeet, as captions do; with no
  Parakeet waiting, the first Whisper engine that ran and failed is still the one silence.py's
  "no word-level timings" refusal names, as in 2.5.1. Tests: `WhisperFailureTests`,
  `AutoRoutingFallbackTests`.
- **"No engine found" means none was found.** Its install lines are for a machine with no engine;
  2.5.1 also gave it when an installed whisper.cpp failed, and auto would have given it after
  passing over an installed Parakeet engine for French. When engines were found and none
  transcribed, the refusal names each and why (`kind: input`, `reason` `engine_failed` or
  `english_only`, `engines[].detail` with the engine's own error line). A named `--engine` is `kind: missing_tool`
  only when it is not installed; an installed one that failed is `kind: input`, `engine_failed`.
  The line comes from stderr, or for parakeet-mlx from its stdout, where it prints its errors.
  Test: `EngineRefusalTests`.
- **The transcribe call returns what it used; nothing is left in module state.**
  `transcribe_result()` / `transcribe_words_result()` return a `Transcription` (cues, words,
  engine, the `transcription` facts, notes), so two transcriptions in one process never read each
  other's engine or words. `transcribe()` and `transcribe_words()` keep their old return shapes
  for existing callers. Test: `TranscriptionStateTests`.
- **The skill's code downloads nothing; an engine may fetch its model once.** parakeet-mlx's
  default `mlx-community/parakeet-tdt-0.6b-v2` comes from Hugging Face on first use, as
  faster-whisper's does, and openai-whisper's from OpenAI. The audio never leaves the machine and
  inference is local, so "no cloud" stays true. `execution.network: false` is about the skill's
  own code: parakeet-mlx and openai-whisper fetch in their own child processes, but faster-whisper
  is a library the skill runs in its own process, so its first-run fetch is made from that process
  (`HF_HUB_OFFLINE=1` keeps it on the cached copy afterwards). Loading it with `local_files_only`
  by default would break the first run 2.5.1 users rely on. The install hint, docs/contract.md and
  references/scripts.md say so, and the contract's `execution.model_downloads` names
  each engine's source and process, so `network: false` cannot be read as "a first
  `--transcribe` is network-free". Tests: `InstallHintTests`,
  `test_the_network_claim_matches_where_each_engine_runs`.
- **whisper.cpp transcribes with `-mc 0`, by default.** Whisper conditions each window on the text
  before it, and once a hallucinated line is in that context it can repeat it for the rest of the
  file: in the contributor's benchmark (#318, six English sets of ~10 min, whisper.cpp 1.9.5)
  large-v3-turbo repeated one sentence ~300 times on two sets, and on common_voice lost about the
  last 7 minutes of speech. `-mc 0` (`--max-context 0`, previous-text tokens kept: none) removed both
  loops and lowered every model's word-weighted WER: base 19.87 -> 18.33, small 17.07 -> 15.42,
  large-v3-turbo 69.12 -> 12.52. It is a decoding change, not a free one: gigaspeech is worse for all
  three models (13.16 -> 14.11 for large-v3-turbo) and some single cells are (small on
  common_voice 16.44 -> 19.28, large-v3-turbo on ami 25.72 -> 27.55). It is the default rather than
  an opt-in because a loop that silently loses minutes of speech is a defect, which the 2.x promise
  ("behaviour may change to fix a defect, with a CHANGELOG line") allows, and because the net is
  better for every model measured; an opt-in would leave the loss with everyone who does not know to ask.
  It is given to the two whisper.cpp commands that write a transcript (the SRT of `caption.py
  --transcribe` and the `--output-json-full` word timings of `silence.py --filler --transcribe`) and
  not to language detection (`-dl`: it reads the first 30 s and writes no transcript), nor to any other
  engine: faster-whisper, openai-whisper and Parakeet are not whisper.cpp and were not measured. No
  repetition detector was added: the flag removes the cause, a detector would be a second decoder to
  maintain. Every whisper.cpp binary name the skill runs (`whisper-cli`, `whisper-cpp`, `main`) is
  documented to take `-mc` (the flag is years old); a build that rejected it would write no file, so
  the run reads as "whisper.cpp found but failed" with the build's last output line and the next
  engine is tried (`engine_failed` when whisper.cpp was named). Reverse this if a measurement on other material shows `-mc 0` costing more than the
  loops it prevents. Test: `WhisperContextTests`.
- **`FFMPEG_SKILL_ASR_MODEL` names a model for the engine that can load it; `--model` goes where it
  is told.** The variable is this machine's default `--model` for `caption.py --transcribe` and
  `silence.py --filler --transcribe` (#328). An explicit `--model` is one call's choice and goes to
  whichever engine runs, as it did in 2.8.6. The variable applies to every call, including the
  ones auto sends to Whisper for another language, so a Parakeet model there (an
  `mlx-community/parakeet-*` repo or a `.gguf`) is offered to the Parakeet engines only and the
  Whisper engines keep `base`; passed through as `--model` is, it would make every non-English
  transcription on that machine fail on a model no Whisper engine loads. A Whisper name reaches the
  Parakeet engines too, which pass over it for their own model, so it changes neither routing nor
  Parakeet's model. The variable is not refused for a Parakeet name (`PARAKEET_MODEL` /
  `PARAKEET_CPP_MODEL` remain the Parakeet engines' own setting, and `--model` beats them, so the
  variable does too). `doctor` reports it no more than `FFMPEG_SKILL_ASR_ENGINE`: it prints no
  environment values, and the result's `transcription.model` names the model that ran. Tests:
  `ModelDefaultTests`, `test_the_machine_model_reaches_caption_and_silence`.

## 2.8.0 — cuts that say what they did

- **`precision`, `keyframe_snapped` and `requested_*` keep their 2.x meanings; what is measured
  per segment gets new keys.** No 2.x key changes meaning. `precision` stays `precision_of()` for
  the whole run and `keyframe_snapped` stays `precision == "packet"` (a stream copy end to end):
  `demos/build.py`'s `demo_cut_accurate` and `docs/demos.md` read it that way. What #306 measured
  goes beside them. `start_snapped` is true when a copied picture starts more than a frame from
  its requested start (the keyframe the copy's seek lands on, measured: see the entry on where a
  copy begins) or when that start could not be measured (no packet at or after it in the probed
  window): an unknown start is never claimed exact, and the copy is not re-encoded for it, because
  2.x copied without measuring at all. Test: `test_an_unmeasured_start_is_never_reported_as_exact`.
  It is `null` under
  `--dry-run`, because a planned copy has not landed anywhere yet. `least_exact_precision` is the
  least exact segment's precision, and `segment_precision` lists them all. The two precisions
  differ only for an audio-only join of copied and re-encoded parts, because a video join re-cuts
  every segment when one part re-encodes. `requested_segments`/`requested_duration` and
  `expected_duration` stay the request clamped to the media's duration. A segment that ends with
  the video (less than a frame of sound trimmed) shows in `duration_delta_seconds` and a note,
  not in a changed request. Tests (main's, restored verbatim):
  `test_cut_json_reports_requested_vs_actual_and_mode`,
  `test_cut_copy_keyframe_snap_reports_a_real_nonzero_delta`, `test_eval6_followups`; new:
  `test_cut_precision_is_the_least_exact_segments_and_keyframe_snapped_is_start_snapped` (renamed in 3.0.0),
  `test_cut_start_snapped_is_measured_and_null_under_dry_run`,
  `test_a_sound_tail_under_a_frame_ends_the_segment_with_its_picture`.
- **A join that re-encoded is not reported as a copy (defect fix, on by default).** When the
  concat demuxer's stream copy failed, 2.x re-encoded the join and still reported `mode: copy`,
  `reencoded: false` and `precision: packet`. The join now counts toward `reencoded`, so such a
  run reports `hybrid` and `concat_fallback`. `reencode_reason` lists every cause, and `--codec`
  is named even when `--accurate` already forced the re-encode. Tests:
  `test_a_failed_concat_copy_is_reported_as_the_reencode_it_became`,
  `test_cut_json_says_why_it_reencoded_and_how_exact_each_segment_is`.
- **`batch.py`'s `cut_stream_copy` keeps its shape; the reasons are a sibling key.** Callers
  compare that object whole: main's test does, with `assertEqual`. Each row gains
  `cut_reencode_reasons` (each reason once per `cut.py` call that named it), and the top level
  gains `cut_reencode_reasons` counts. They are `{}` when no call re-encoded and `null` when no
  `cut.py` step ran. A row served from a cache an earlier 2.x batch wrote has `cut_reencoded`
  but no reasons; its re-encoded calls count as `unknown`, so the counts never read "none
  re-encoded" beside `cut_stream_copy.reencoded: 1`. Tests: `test_batch_reports_cuts_stream_copy_vs_hybrid_rate_across_the_folder`
  (main's, verbatim), `test_batch_counts_cut_reencode_reasons_beside_the_stream_copy_rate`.

- **A `--segments` join copies only identical parts, and otherwise re-cuts from the source.**
  The concat demuxer takes the first part's parameters for every part, so a copied HEVC segment
  next to a re-encoded H.264 one decoded with errors from a run that exited 0. The copy join now
  needs matching per-stream signatures (codec parameters, rotation, colour tags, extradata hash;
  a hash missing on both sides only counts for PCM/MP3/MP2 or an MPEG-TS output). No sum of the
  parts' durations predicts the join (each carries its own start offset, which the concat
  demuxer drops: it missed by 0.03–1.3 s across five ordinary sources), so the result is
  measured instead (next entry). The fallback does not join the parts at all: a copied part carries keyframe
  pre-roll and an audio tail, and the concat filter starts each segment where its longest stream
  ended, which left a 0.1 s hole even after a `PTS-STARTPTS` rebase. Re-cutting every segment
  from the source (per-segment input seek, `trim`/`atrim`, concat filter) measured 120/120
  frames with no gap. Code: `cut.signatures_match`, `cut.join_from_source`. Tests:
  `tests/test_cut_copy.py`.
- **A copy join of B-frame video snaps both ends of every part to keyframes, and verifies by
  demuxing.** Measured on lavfi fixtures, frame by frame with `framemd5`, then on real iPhone
  footage. An input `-t` stops in decode order, so a part ended at a keyframe's pts carried that
  keyframe and the P-frame after it; `make_zero` parts started at the reorder delay. Of five
  designs only one was exact: `.mp4`/`.m4v`/`.mov` parts that keep their edit list (the concat demuxer
  ignores where it starts, so the pre-roll is shown, but places the next part by its length) and
  end at the end keyframe's **dts**. Each end is judged against `--tolerance` on its own. **Open
  GOPs** cannot be cut this way: the frames just before a keyframe decode after it, so they are
  lost (144/150 in every design). An open end keyframe, or an open start keyframe after the first
  part, re-cuts the join. iPhone "High Efficiency" HEVC is open at every keyframe, so its joins
  re-encode. Smart rendering (copy the interior, re-encode the joins) was deferred. The check is
  the backstop for what the design does not model: Matroska parts (still the old cut), unusual GOP
  shapes. Only copied parts are copy-joined; parts encoded one by one leave an AAC frame's hole at
  every join. Code: `cut.plan_part`, `cut.gop_is_open`, `cut.check_join`. Tests:
  `CopyJoinPlanTests`, `CutJoinTests` in `tests/test_cut_copy.py`.
- **A source whose frames do not reorder cuts its parts as 2.5.1 did.** #306's keyframe plan was
  written for B-frames, and on H.264 with no B-frames (`-g 60`, AAC; iPhone "Most Compatible") it
  regressed joins 2.5.1 copied frame-exactly: `0-1.0,4-6` re-encoded (`tolerance`,
  `concat_fallback`) where 2.5.1 copied 90 frames; `0-1.8,4-6` gave 120 frames (end moved
  +0.2 s) for 2.5.1's 114; `0-2.4,4-6` gave 120 (end moved −0.4 s: requested frames dropped under
  `mode: copy`) for 132; and `0.3-2,4.4-6`, which 2.5.1 copied as 120 frames, failed the check
  and re-encoded. Without reordering a cut in decode order is already exact, so
  `cut.reorders(packets)` (a packet presented before one decoded ahead of it) decides: when
  nothing reorders, each part is cut as in every 2.x release (`make_zero`, `-t end-start`, no end
  snap, judged against `--tolerance` by its length) and the join is still checked. All four came
  out bit-identical to 2.5.1's outputs. Tests:
  `test_a_source_without_bframes_cuts_its_parts_as_2x_did`,
  `test_a_60fps_source_without_bframes_stays_an_exact_copy`,
  `test_reorders_is_true_only_when_a_frame_is_presented_before_one_decoded_ahead`.
- **An end snaps to the keyframe at or after it, never earlier.** #306 took the keyframe nearest
  the requested end, so `0-2.4` ended at 2.0 and dropped requested frames under `mode: copy`. A
  start snap only ever adds material, and so does an end snap now: the part runs to the first
  keyframe at or after the end, and if that one is past `--tolerance` the join is re-cut. An end in
  the video's last GOP has no keyframe after it; it stays where asked and the join check judges it
  (#306's rule, not a tolerance miss, even under `--tolerance -1`). Tests:
  `test_an_end_snaps_to_the_keyframe_after_it_never_before`,
  `test_an_end_snaps_to_the_first_keyframe_at_or_after_it`,
  `test_a_segment_in_the_last_gop_is_not_a_tolerance_reencode`.
- **A later B-frame segment that starts between keyframes is re-cut without trying the copy.**
  Its edit-listed part stores the frames from the keyframe to the start as hidden pre-roll, and the
  concat demuxer crushes them into steps of about 0.07 ms at the join, so the copy failed its check
  on every source shape tried (`0.3-2,4.4-6`, `0-2,4.1-6`, `0-2,4.4-12` on H.264, `0-2,4.2-6` on
  closed-GOP HEVC). Only edit-listed parts hide pre-roll; the first part's is not at a join. It
  holds under `--tolerance -1` too, so `--tolerance -1` is "never for a keyframe snap", not "never":
  README, `references/gotchas.md`, `references/scripts.md` and `cut.py --help` say so, and advise a
  keyframe start or an `.mkv` output. Code: `cut.hidden_preroll_start`. Tests:
  `test_a_later_start_between_bframe_keyframes_is_recut_without_a_copy`,
  `test_only_a_later_edit_listed_part_starting_between_keyframes_hides_pre_roll`.
- **The step at a join is the one its parts predict, within 1 ms.** #306 allowed a frame plus
  `max(frame/2, one audio frame)` at every step. That rejected exact joins (no-B `0-1.8,4-6` steps
  56.7 ms at the join, past its 54.7 ms bound) and let through a hole of up to one audio packet,
  which grows without limit with large PCM packets. The concat demuxer places each part where the
  previous part's container ends, so the step is (that container's end − its last picture) + (the
  next part's first picture − its container start), read from each part's format and video
  packets (Matroska stores no stream durations): 33.3 + 13.3 + 10.0 = 56.7 ms there, what the
  joined file showed, and within 1 ms on every MP4, MOV, Matroska and MPEG-TS join measured.
  Steps inside a part stay within (frame/2, 1.5 × frame). Code: `cut.predicted_join_steps`,
  `cut.check_join`. Tests: `test_each_join_step_is_held_to_the_step_its_parts_predict`,
  `test_a_join_step_is_predicted_from_the_parts_containers_and_pictures`,
  `test_a_no_bframe_join_one_frame_plus_its_gap_long_passes_the_check`.
- **A copy join's sound is checked against its picture, part by part.** Matching audio packet
  hashes to the source on keyframe-aligned `0-2,4-6,8-10` copy joins, each part's sound minus
  picture shift measured 0.3 ms (B-frame H.264, AAC; closed-GOP HEVC), 0–0.64 ms (no-B H.264),
  0 (audio 0.379 s late; audio leading by 0.2 s), and 0 / +16.0 / +53.3 ms for B-frame H.264 with
  `pcm_s16le` in a `.mov`, which #306 passed as `ok: true` with 180/180 frames. `check_join_audio`
  reads `a:0` packets with `-show_data_hash CRC32` for the join and for source windows around each
  part's start keyframe; for each part, the first run of 8 packets from 0.25 s into it that
  appears exactly once in the source within ±0.5 s of where the video's shift puts it gives the
  audio shift. More than 5 ms from the video's shift fails the check and re-cuts the join. A part
  with no unique run (digital silence, a periodic tone, a part too short) is unmeasured
  (`null`), not failed, so silence makes the check blind there. The source stream hashed is the
  one the join copied: FFmpeg's default selection copies the audio stream with the most channels,
  not always `a:0` (a 6-channel PCM `a:1` beside a stereo AAC `a:0` was copied, every part went
  unmeasured, and a join 16 and 53 ms off passed), so the check hashes the source streams with
  the joined audio's codec, channels and sample rate, in turn, until one measures a part. An
  MPEG-TS source's AAC carries an ADTS header that the copy into MP4/MOV/Matroska strips, so no
  hash matched; its packets are hashed without it (from `-show_data`; zlib's CRC32 is ffprobe's).
  `ok` is the conjunction, and `join_check` carries only its documented keys. Cost: about 0.5 s
  on a 3-minute join. Code: `cut.check_join_audio`, `cut.copied_audio_streams`,
  `cut.audio_packet_hashes`. Tests: `test_the_audio_check_hashes_the_stream_the_join_copied`,
  `test_the_audio_check_measures_aac_out_of_mpeg_ts`,
  `test_an_adts_header_is_left_out_of_the_hashed_payload`,
  `test_a_matroska_join_is_checked_and_recut_when_it_is_wrong` (the key set),
  `test_a_join_whose_sound_drifts_off_its_picture_fails_the_check_and_is_recut`,
  `test_a_clean_join_passes_the_audio_check_part_by_part`,
  `test_the_audio_check_measures_each_parts_sound_against_its_picture`,
  `test_a_part_whose_packets_repeat_is_unmeasured_not_failed`.
- **The join reads the source's packets only around the segments.** #306 read every video packet
  of the source for each `--segments` run, so the cost followed the source's length: on a
  25-minute 720p30 H.264 source (`-g 60 -bf 3`, AAC, 954 MB, 45,000 video packets, 4 vCPU,
  FFmpeg 6.1) the whole read took 2.9 s with the page cache dropped and 1.1 s warm. Now one ffprobe
  per merged window `[start − M, end + M]`, M = max(10 s, 2 × `--tolerance`), absolute times; for
  `60-120,600-660,1200-1260` the three windows read 7,200 packets in 0.5 s cold or warm; the
  whole join took 4.9–5.1 s against 5.2–5.7 s (it now also checks the audio), and its `--dry-run`
  0.7 s against 1.4 s. A window that lacks the landing keyframe, a whole GOP after it, or the first
  keyframe at or after the end with a whole GOP after that is widened ×4, up to three times, and
  then the whole file is read. The window at the file's start does not seek (a seek there skips an
  edit-listed MP4's negative-pts keyframe, as `measure_frame_timing` found); packets a later
  window's seek reads again are dropped; `gop_is_open` and `reorders` do not take a window's end
  for the file's end or the next packet; the cache key is (source, windows). Code:
  `cut.video_packets`, `cut.packet_windows`, `cut._windows_cover`. Tests:
  `test_the_packets_read_around_segments_plan_as_the_whole_file_does`,
  `test_packets_are_read_in_windows_widened_until_the_plan_has_its_gops`,
  `test_a_gop_longer_than_every_window_reads_the_whole_file`,
  `test_the_first_window_never_seeks_and_windows_merge`,
  `test_a_gop_cut_off_by_a_read_window_is_not_judged_closed`,
  `test_reorders_is_judged_within_each_read_window`.
- **A checked join is written beside the output and renamed into place.** #306 wrote it in the
  temp directory and copied it (about 2 s for a 240 MB join). It is now a hidden sibling of the
  output (`.<name>.ffskill-join-<pid>.<ext>`), renamed with `os.replace` under the output's lock
  by `place_output(..., move=True)` (a rename that fails falls back to the copy), and removed
  whatever happens. A failed check still never costs an `--overwrite` target. Code:
  `runner.place_output`, `runner.sibling_temp`. Tests:
  `test_a_checked_join_is_renamed_into_place_under_the_outputs_lock`,
  `test_a_checked_join_is_placed_under_the_outputs_lock`,
  `test_a_checked_join_is_renamed_into_place_not_copied`.
- **The re-cut cuts on the source's frame grid and states its frame rate.** Each segment runs, for
  both streams, from the first frame at or after its start to the first at or after its end (the
  frames it holds); the video trim sits half a frame before those points, so no FFmpeg version
  rounds a boundary frame in or out. A start between frames placed the segment's pictures half a
  frame off the output's grid, and FFmpeg 6.1's constant-rate output duplicated one (65 frames for
  64). `-r` is the source's `r_frame_rate`: FFmpeg 7.0 encoded the trimmed, concatenated pictures
  at 25 fps and dropped frames (98 for 117). Both streams still shift by one constant. Tests:
  `test_a_short_segment_across_a_bframe_keyframe_never_cuts_a_negative_length`,
  `test_the_recut_cuts_on_the_frame_grid_and_states_the_sources_rate`,
  `test_mismatched_parts_are_recut_from_the_source_with_exact_boundaries` (on 7.0).
- **A time written in milliseconds is the frame it reads back to (#653).** `cut.py` cuts each start
  and end on the nearest frame when that frame is within half a millisecond either way: at
  30000/1001, `--start 1.902` keeps the frame at 1.9019 s, as `--start 1.9019` does, and `--end 1.935`
  is the frame at 1.93527. Never a frame before the first one, and a moved end is still capped at the
  media's end. A time further from a frame still begins on the next one, and a cut under one frame is
  still refused. `requested_start` and `requested_end` stay what was asked. The move is in `cut.py`
  and not in the shared `grid_at_or_after`: `fit.py --duration 1.0014` on a 25 fps clip keeps 26
  frames (`test_a_window_or_a_length_on_a_frame_time_keeps_that_frame`), and a tolerance in the
  helper made it 25. Test: `test_a_time_given_in_milliseconds_is_read_back_to_its_frame`.
- **The same reading for every named position (#653's siblings).** `decision.on_frame` is that
  rule in one place, and `freeze.py --at`, `broll.py --at` (and the cutaway's end) and
  `speedramp.py`'s segment bounds go through it, as `cut.py` does. Not a length: `fit.py --duration`
  and the other callers of `grid_at_or_after` are as they were. Pinned by
  `test_a_position_given_in_milliseconds_is_its_frame_in_the_tools_that_take_one`.
- **Both streams of a segment shift by one constant.** A per-stream `PTS-STARTPTS` moved an
  audio track that starts 0.379 s after its video 0.379 s early. The re-cut shifts video and
  audio by the same seek margin and pads the audio to the segment origin
  (`aresample=async=1:first_pts=0`). Test: `test_a_delayed_audio_track_keeps_its_offset_through_the_fallback`.
- **The re-cut seeks a second early.** The MP4 demuxer seeks over its raw decode times, so on a keyint-60
  HEVC file with 4 B-frames `-ss 9.9` began at the keyframe at 10.0 and lost three frames; an
  input `-t` likewise stops reading before late-stored B-frames. Test:
  `test_more_segments_than_one_call_takes_are_joined_in_chunks` (it crosses that boundary).
- **At most 32 segments per ffmpeg call, chunked through Matroska with PCM audio.** Each segment
  is its own input (a file handle, demuxer and decoder), and macOS shells default to 256 open
  files. MP4/AAC chunks copy-joined put the video 23 ms behind the audio (encoder priming per
  chunk); PCM chunks carry none, and the audio is encoded once for the final file.
- **A video cut or segment shorter than one frame is refused (defect fix, on by default).** There
  is no picture to cut: on 2.5.1 `--start 1 --end 1.01` on 30 fps video wrote one whole frame
  (44 ms longer than asked) and `--segments 1-1.01,3-4` wrote 31 frames, both reported
  `completed`. A copy lands on a whole GOP and a re-encode on one frame or none, so neither is what
  was asked; the refusal (`kind: input`, before ffmpeg runs) follows 2.x's refusals of a caption
  burn that draws nothing and of blank graphics text. A cut to an audio output is not refused: sound has no frame.
  Code: `cut.main()`. Tests: `test_a_segment_shorter_than_a_frame_is_refused`,
  `test_a_single_cut_shorter_than_a_frame_is_refused_but_not_to_audio`.
- **A single MP4/MOV copy keeps its edit list only with `--edit-list`; its report comes from the
  source's packets.** `make_zero` shows the keyframe's pre-roll. The plain copy writes an edit
  list that hides it, and its first presented frame was bit-identical to the source frame at or
  after `--start`. #306 made that the default. It is opt-in in 2.x because the default decides
  what a caller gets, measured against main: `nob.mp4 --start 1.13 --end 5.71 --tolerance 2`
  copied 172 frames (+1.153 s) and now 138 with the pre-roll hidden; `hevc_sdr --start 1.1 --end 4
  --tolerance 0.3` re-encoded (`hybrid`) and now copies; a 25-minute source `--start 601 --end 661`
  wrote 74.7 s and now 1.95 s. A player or tool that ignores edit lists also shows the stored
  pre-roll, so an edit-listed copy is not what every 2.x caller expects. So the default stays
  `-avoid_negative_ts make_zero` and is judged by the container's length, as in every 2.x
  release; `edit_list` is `false` and `stored_preroll_seconds` `null`. Two rules apply only under
  `--edit-list`: the copy is judged by its video (the container also counts a longer track), and
  a copy that starts where asked but ends past `--tolerance` re-encodes without offering another
  `--start`. What a copy stored is read from the source, not the output: `stored_preroll_seconds`
  is the first presented frame minus the presentation time of the keyframe the copy's seek lands
  on (measured: next entry), and a keyframe presented *after* the start (10.0, asked for 9.9 on
  the HEVC fixture) is a snap. Comparing the output's durations with and without the edit list
  was tried and does not work: a B-frame composition offset makes them differ even on a keyframe
  start. Code: `cut.seek_keyframe`, `cut.copy_presentation`. Tests:
  `test_an_mp4_copy_keeps_its_edit_list_by_default_and_shifts_to_zero_under_no_edit_list` (renamed in 3.0.0, when the edit list became the default),
  `test_an_mp4_copy_starts_its_picture_at_the_requested_time`,
  `test_an_edit_listed_source_cut_again_starts_where_asked`,
  `test_judging_a_copy_by_its_video_is_noted_even_when_it_then_reencodes`; main's
  `test_cut_json_reports_requested_vs_actual_and_mode` and `test_eval6_followups`, verbatim.
- **Where a stream copy begins is measured with the seek ffmpeg makes, not modelled.** #306
  predicted the landing as the keyframe with the largest ffprobe dts at or before the start. The
  MP4 demuxer seeks over its raw decode times, which are ffprobe's dts plus the reorder delay, so
  on B-frame H.264 (FFmpeg 6.1.1 and 7.0.2) `-ss 3.99` landed on the keyframe at 2.0, not on the
  one at 4.0 (dts 3.933), and only `-ss 4.0` reached 4.0; on the HEVC fixture `-ss 9.85` landed on
  8.0 and `-ss 9.9` on 10.0. The model got the second right and the first wrong: a single copy
  from 3.97 reported `start_snapped: false` with its picture 1.97 s early, its `--edit-list`
  variant reported no stored pre-roll, and a join from 3.95 failed its check (180 packets for 120)
  and was re-encoded after the copy was tried. `seek_keyframe` now runs `ffprobe -read_intervals`
  from the file's start_time + t, the same `avformat_seek_file` call as ffmpeg's input `-ss`, and
  takes the first keyframe it reads (ffmpeg's copy drops what comes before it). For a demuxer
  without `AVFMT_SEEK_TO_PTS` (Matroska, MPEG-TS) ffmpeg seeks 3/23 s earlier when a stream has
  a decode delay (`fftools` `ffmpeg_demux.c`), and so does the probe (`cut.seek_shift`): on a
  B-frame `.mkv` `-ss 4.05` lands on 2.0 and `-ss 4.2` on 4.0, as the probe says. A `--segments`
  plan starts each part at its measured landing, so a later start in the reorder delay is
  planned (a tolerance re-cut, or the hidden pre-roll re-cut) instead of failing its check. One
  ffprobe per segment start; the read never seeks earlier than ffmpeg does (a seek before the
  file's start skipped an edit-listed MP4's negative-pts keyframe). Code: `cut.seek_keyframe`,
  `cut.seek_shift`, `cut.plan_part`. Tests:
  `test_a_start_inside_the_reorder_delay_lands_where_ffmpeg_seeks`,
  `test_a_later_start_inside_the_reorder_delay_is_planned_not_tried`,
  `test_an_edit_listed_source_cut_again_starts_where_asked`.
- **A `--segments` tolerance re-cut names the nearest keyframes, as in 2.x.** 2.5.1 cut every part
  and the part that missed `--tolerance` filled `nearest_keyframes`. #306 judges every start in
  `plan_part` before any part is cut and re-cuts without `cut_one`, so the key was `null` for
  those runs (67 harness cases). The re-cut branch now lists `keyframes_near` each such segment's
  start, the same values 2.5.1 gave. `lossless_alternative` stays single-segment, as in 2.x.
  Test: `test_a_segments_tolerance_reencode_names_the_nearest_keyframes`.
- **Microsecond `-ss`/`-t` and the `--accurate` seek margin are defect fixes, on by default.**
  Both change what the default writes, and both only make it what was asked. `-ss` rounded to the
  millisecond missed a keyframe at 61/30 = 2.0333 s: `--start 00:00:02:01@30` seeked to 2.033,
  snapped back to the keyframe at 0 and re-encoded; it now copies from that keyframe. A video
  `--accurate` cut seeks a second early and drops the margin on the output side, because a seek
  straight to a start a few frames before a keyframe could land (the MP4 demuxer seeks over its raw
  decode times) on that keyframe and
  lost those frames. Tests: `test_a_millisecond_off_keyframe_start_is_seeked_to_the_microsecond`,
  `test_accurate_keeps_the_frames_before_a_keyframe`.
- **An A/V start skew on the default path is reported, not repaired.** Without `--edit-list` a
  copy keeps main's `make_zero` behaviour, including the Core Media HEVC case (3.7 s of sound
  with no picture) and the B-frame reorder delay (0.12 s on the HEVC fixture). Re-copying with
  the edit list when the skew is large was considered and rejected for 2.x: it would change the
  default output's timestamps, the thing `--edit-list` is opt-in to avoid. `av_start_skew_seconds`
  is always reported. On a stream copy only, a `notes` line names `--accurate` (and `--edit-list`
  for a single `.mp4`/`.mov` copy whose start snapped) when the skew is more than max(2 frames,
  0.1 s) away from the source's own skew where the copy's picture starts: at the keyframe the copy
  began from, or at `--start` under `--edit-list`. A track that starts late by design (the 0.355 s
  late-audio fixture cut from 0, or from 0.3, which snaps back to the same keyframe and writes the
  same copy) is what was asked for, not a copy that began on packets the streams do not share. A
  re-encode gets no note: it starts both streams where the source has them (the re-cut pads the
  audio to each segment's origin), and the note told `--accurate` runs to re-run with
  `--accurate`. Code: `cut.av_skew`, `cut.source_skew`. Tests:
  `test_an_mp4_copy_keeps_its_edit_list_by_default_and_shifts_to_zero_under_no_edit_list`,
  `test_a_source_whose_audio_starts_late_is_not_reported_as_a_skewed_cut`,
  `test_a_snapped_copy_is_compared_with_the_source_where_it_landed`,
  `test_a_reencode_never_carries_the_copy_skew_note`,
  `test_av_skew_names_the_edit_list_only_where_it_would_help`.
- **A re-encoded cut keeps an SDR HEVC source HEVC only with `--keep-hevc`.** A cut is a trim, so
  a re-encoded segment could come out in the codec of the source and of any copied segment beside
  it; x264 for every SDR source turns an iPhone clip into H.264. #306 made HEVC the default, which
  changed what an existing call writes (`hevc_sdr --start 2 --end 4 --accurate` gave h264 on 2.5.1
  and hevc with #306), so within 2.x it is opt-in: `source_codec_video_args(..., keep_hevc)` calls
  `encoder_args("hevc")` (x265 8-bit BT.709, VideoToolbox under `--hw` with the CPU line recorded
  for the fallback) only when the flag is set, the source is HEVC and not `bt2020_or_hdr`;
  everything else takes `video_args`, the line every editing tool uses. An HDR, HLG or BT.2020-SDR
  source gets the same Main10 line either way, and `--codec` always wins. The contract's `cut`
  capabilities keep 2.5.1's x264 and HDR x265 entries, the x265 one extended by "with
  `--keep-hevc` on an HEVC source". Tests:
  `test_a_reencoded_cut_of_an_sdr_hevc_source_stays_hevc_unless_no_keep_hevc` (the default
  pin, inverted in 3.0.0), `test_a_reencoded_cut_of_an_sdr_hevc_source_stays_hevc`,
  `test_codec_h264_still_overrides_the_source_codec`, `SourceCodecArgsTests` (including
  `test_cut_passes_keep_hevc_to_the_encoder_and_composes_with_hw`).
- **A chunked join restates `hvc1`, by default.** A `--segments` re-cut of more than 32 segments
  encodes Matroska chunks and copies them into the output; out of Matroska into MP4 that copy
  writes `hev1`, which Apple players refuse. 2.5.1 had no chunks (its re-encodes wrote `hvc1`
  directly), so this is a defect in #306's chunking, not in a release; it is fixed by default
  because every HDR source's re-cut is HEVC Main10 with no flag, and a chunked join of it would
  otherwise be the first 2.x output tagged `hev1`: `_join_chunk` returns its codec arguments and
  the final copy into `.mp4`/`.mov`/`.m4v` repeats their `-tag:v`. Tests:
  `test_a_chunked_hdr_join_keeps_the_hvc1_tag_by_default` (HLG, no flag),
  `test_more_segments_than_one_call_takes_are_joined_in_chunks` (`--keep-hevc`).
- **The VFR guard stays the average check by default; the sampled measurement is `--vfr-guard
  sampled`.** `r_frame_rate` against `avg_frame_rate` is a whole-file average: a phone clip at
  29.98 against a nominal 30 trips it, and one long last frame does too. #306 replaced it with
  `measure_frame_timing`, which reads packet timestamps (no decoding) in up to five 6 s windows
  and requires every interval within a tick (1 ms at least, half a frame at most) of its window's
  median; the half-frame cap is there because a 1/fps time base makes one tick a whole frame.
  As the default that changed what existing calls write in both directions: a 0.5 s
  constant-rate clip that 2.5.1 copied re-encoded (`vfr_inconclusive`, 11 intervals where 20 are
  needed), and the suspected-but-constant `vfr_false_positive.mp4` that 2.5.1 re-encoded copied.
  So within 2.x the guard is a choice. `average` (default) is 2.5.1's guard: the suspected source
  re-encodes as `--accurate`, reason `vfr`, and stderr still says "variable-frame-rate"; only
  then is the timing sampled, and reported in `vfr_check` with `guard`, plus a `notes` line naming
  `--vfr-guard sampled` when the sample is constant. A source the average check passes is not
  sampled, so the default costs what it did, and a copy join of it checks its steps as constant
  timing. `sampled` is #306's guard (re-encode on `vfr` or `inconclusive`), and `off` is #306's
  unreleased `--vfr-copy` (which never shipped and is gone): for an eligible copy cut it samples the
  timing but keeps the stream copy. VFR confined to the unsampled
  stretches is missed by `sampled`; that was accepted because a copy is lossless and `--accurate`
  is always available. The reads are shaped by how `-read_intervals` behaves: it resolves a
  seek, and a relative end, against the keyframe it lands on, so windows name an absolute end and
  keep only frames from their own start, and the first window does not seek (a seek to 0 on an
  edit-listed MP4 skipped its negative-pts keyframe). Code: `cut.main()` (the guard),
  `_common/probe.py` `classify_frame_timing`, `measure_frame_timing`. Tests:
  `test_vfr_is_conformed_to_cfr_on_cut_and_fit` (2.5.1's, verbatim),
  `test_a_short_constant_clip_copies_under_average` (`--vfr-guard average` since 3.0.0),
  `test_a_suspected_but_constant_source_reencodes_under_average_and_says_sampled_would_copy`,
  `test_the_default_guard_is_sampled`,
  `FrameTimingTests`, `VfrGuardTests` (`--vfr-guard sampled` / `off`).
- **A segment past the video's end is held or trimmed, like a join.py clip; `--accurate` joins in one
  encode.** Both concat routes start the next segment after the longer stream of this one, so a
  segment whose sound outruns its picture opened a hole (0.355 s; and one AAC frame at every
  `--accurate` join, because each part was encoded on its own). `clip_length`'s rule decides: under a
  frame past the video's end, the segment ends with the video; more, its last frame is held for the
  sound, which only the re-cut can do. The last segment keeps the source's tail. The video's end is
  on the cut's clock: stream start + duration − the file's start_time. Its test source starts both
  streams at 10 s with PCM audio: a copied AAC track's priming started the file 21 ms before its
  video on FFmpeg 6.1 and not on later versions, which changed the frame count. Tests:
  `test_a_segment_past_the_video_end_holds_its_last_frame_in_a_copy_join` and siblings,
  `test_an_accurate_join_has_no_hole_at_its_joins`.
- **Decided for 3.0: the defaults #306 measured better, and the meanings it wanted.** 2.x keeps
  every key's meaning and every default's behaviour, so these wait for the next major, where
  each is a documented breaking change: `--edit-list` becomes the default for a single
  `.mp4`/`.mov` copy; `--keep-hevc` becomes the default, so a re-encoded cut of an SDR HEVC
  source stays HEVC; `--vfr-guard sampled` becomes the default, so a stream copy is refused on
  measured frame timing rather than on the whole-file average; `keyframe_snapped` takes
  `start_snapped`'s meaning (the presented start moved) and `precision` takes
  `least_exact_precision`'s (the least exact segment). 3.0.0 applied all five (see "3.0.0 — the floors rise" above).

## 2.10.7 — geometry uses the displayed frame

- **A 90° or 270° rotation is applied before a tool measures or places a rectangle.** ffmpeg
  autorotates on decode, so the filter graph sees the picture the player shows, not the stored
  width and height. `probe.py` still reports the stored size plus `rotation` (that pair is what
  a stream copy keeps). `cropdetect.py`'s `source_width`/`source_height`, its crop rectangle and
  its motion points are the displayed frame, which is the frame `crop.py` checks. `broll.py`
  scales the cutaway to that frame. `overlay.py --scale-percent` and `--platform` margins, and
  `look.py --safe`'s aspect note, use it too. Tools that already swapped (`fit`, `crop`,
  `redact`, `caption`, `graphics`, `join`, `multicam`, `proxy`) are unchanged. Code:
  `cropdetect.main()`, `broll.main()`, `overlay.main()`, `look.main()`. Tests:
  `test_cropdetect_reports_the_displayed_frame_of_a_rotated_source`,
  `test_broll_sizes_the_cutaway_to_the_displayed_frame`,
  `test_overlay_scale_percent_uses_the_displayed_width`,
  `test_overlay_platform_margins_use_the_displayed_frame`,
  `test_look_safe_compares_the_displayed_aspect_of_a_rotated_source`.

## 2.10.5 — an accurate cut starts its picture at 0

- **`cut.py --accurate` on a video does not pass `-avoid_negative_ts make_zero`.** The
  flag shifts every stream so the earliest timestamp is 0. On a re-encode that timestamp
  is the AAC encoder's priming (1024 samples, 21.3 ms at 48 kHz) or, with B-frames, a
  negative video decode time further back, so the picture started after 0 and the sound
  at 0 (#336). `fit.py --fps` then snapped the gap and changed the frame count. Dropping
  the flag leaves the first frame at 0 when `--start` lands on a frame. A start between
  frames begins on the next source frame. On FFmpeg 6.1 that frame's timestamp is 0; on
  7.1, the Homebrew build and the Windows build it keeps about one frame (0.033 s), the
  grid the decoder already had. Moving the picture alone to erase that frame would leave
  the sound a frame ahead. An MP4/MOV edit list still hides the priming, so the sound
  presents with the picture; a Matroska file keeps the priming packet at a negative time
  and the picture at 0. A source whose audio starts late keeps that offset. Audio-only
  `--accurate` still uses `make_zero`: the sound is padded from 0 (`aresample=async=1:first_pts=0`,
  since #462 A46; `asetpts=PTS-STARTPTS` before it dropped a late sound's offset), and the
  flag is what folds the priming into the length `precision: codec_frame` reports. A stream
  copy is unchanged
  (`make_zero` by default, `--edit-list` to hide the keyframe's pre-roll). Code:
  `cut.cut_one()`. Test: `test_an_accurate_reencode_starts_the_picture_at_zero`.

## 2.10.5 — a fixed logo comes off with redact.py --mode delogo

- **`--mode delogo` is a mode of `redact.py`, not a 43rd script.** The operation is the one
  redact already has: a caller-supplied rectangle, applied to the whole clip, with no search
  for the region. A new tool would restate that and move the count the 1.16 and 1.17 entries
  above keep at 42. Blur and pixelate obscure the box; delogo fills it from the surrounding
  pixels (ffmpeg's `delogo`). It is a border blend. Inpainting, a logo that moves, and
  burned-in text whose position changes are out of scope, same as a face the caller did not
  box. Code: `redact.main()`. Tests: `test_delogo_interpolates_a_fixed_rectangle_and_refuses_the_frame_edge`,
  `test_delogo_refuses_a_10_bit_source`.
- **The box must leave a 1 px ring, because `delogo` expands it by a band that is no longer a
  flag.** On 5.1 through current the filter sets `band = 1`, grows the rectangle by that ring
  and refuses the frame when the ring leaves it (`x < 1`, `y < 1`, or `x + width` / `y + height`
  flush with the far edge). Passing `band` is an error on 6.1 ("Option not found"), so the tool
  does not expose it. An HDR or 10-bit source is refused up front: the filter's pixel formats
  are 8-bit YUV, and letting ffmpeg insert a scale would flatten the picture without saying so.
  Code: `redact.main()`. Tests: the two named above.

## 2.10.0 — a video layer in a project

- **`overlays[]` refuses `video` beside another layer kind, and only that combination.** A video
  layer is a fourth kind next to `logo`/`image`/`text`, as `overlay.py`'s `--logo`/`--image`/
  `--text`/`--video` are one mutually exclusive choice. An entry with a logo, an image and text
  together still draws the first of them (logo, then image, then text), as every release before
  #326 did: refusing those too would refuse projects 2.8.6 rendered. Making every combination a
  refusal is a separate change. Code: `render.check_overlay()`. Test:
  `test_render_video_overlay_refusals_and_dry_run_plan`.
- **`chromakey_similarity`/`chromakey_blend` without `chromakey` are refused in a project, though
  `overlay.py` accepts the flags alone.** The tool ignores them silently there; a project key that
  does nothing is what review 9 made a refusal (`OBJECT_KEYS`). A `chromakey*` key without
  `video` is refused as `overlay.py --chromakey` without `--video` is. Code:
  `render.check_overlay()`. Test: `test_render_video_overlay_refusals_and_dry_run_plan`.
- **A missing layer file is refused before the first stage, under `--dry-run` too.** No earlier
  stage writes an overlay video (it is the caller's file, like a clip source), so it is not a
  pending intermediate and a plan for it is no plan. A missing `image` is unchanged: a dry run
  still plans it and a real run fails in the overlays stage. Code: `render.main()`. Test:
  `test_render_video_overlay_refusals_and_dry_run_plan`.

## 2.10.9 — FFmpeg 8.0.1 (Ubuntu 26.04)

- **`pad.py` builds one `-filter_complex` for a clip with sound, not a `-vf` and an `-af`.** On
  8.0.1 and conda-forge's 7.1.1 (not Debian's 7.1.5 or 8.1.3), one demuxer feeding two simple
  graphs deadlocks when the audio one both delays and pads (`adelay` + `apad`); one graph reading
  both streams runs on 5.1.1, 6.1.1, 7.0.2, 8.0.1 and 8.1.3. A command
  compared with 2.10.8's differs by design. Code: `pad.main()`. Test:
  `test_pad_with_sound_is_one_filter_graph`.
- **`silence.py` never selects the sound with `aselect`.** 8.0 and 8.0.1's `aselect` passes every
  frame. Through 3.1.3 the tool tagged the kept frames with one `ametadata` and kept them with a
  second, in one graph; `asplit` + an `atrim` per range + `concat` was rejected because at
  `--max-cuts 400` its command passed Windows' 32767-character line. That one-graph render was
  replaced for #409 (below): the kept ranges now go through `cut.py`'s `--segments --accurate`
  re-cut, which trims each range from its own seeked input and runs at most 32 ranges per ffmpeg
  call, so neither `aselect` nor the long command comes back. `asegment`'s timestamp mode compares
  pts with a sample count and is right only for a stream that starts at 0. Code:
  `silence.main()`. Test: `test_silence_removal_cuts_the_sound_with_the_picture`.
- **On 8.0, 8.0.1 and 8.1.0, a multi-line `graphics.py` label goes through libass under
  `--text-render auto`**, decided after the template has wrapped its labels (so `main()` runs
  once more with the route forced). The releases are named, not probed: `--dry-run` may not start
  ffmpeg, and a git build without a release number is taken to be fixed. Code:
  `drawtext_draws_newline_glyph()`. Test:
  `test_multi_line_text_avoids_drawtext_on_releases_that_draw_the_line_break`.
- **On those releases a multi-line `overlay.py --text` is drawn one line per drawtext, at positions
  measured by a drawtext run, including under `--dry-run`.** overlay has no libass route, and
  libass would set the block differently (its lines are justified by the alignment, drawtext's are
  left-aligned in the block; its line spacing is its own). Through PR #346 overlay only warned in
  `notes`. Splitting the lines needs the block's numbers, and no multi-line drawtext on those
  releases has clean ones: every line but the last carries the box in its width. No filter can
  hand one drawtext's metrics to another either. So `drawtext_line_metrics()` measures each line
  alone: drawtext's own `print()` expression logs `text_w`, `top_a`, `bottom_d` and `lh` on a
  generated one-frame picture. The block is then rebuilt the way drawtext lays one out:
  `text_w` = the widest line, `text_h` = lh*(n-1) + the first line's top_a + the last line's
  bottom_d, lines left-aligned at x, baseline i at y + top_a + i*lh. Each line is drawn at its
  baseline (`y_align=baseline`) with the caller's x/y expressions, `text_w`/`text_h` replaced by
  those numbers. The outlines of all lines go first and the text second, as one drawtext draws
  them; otherwise a descender's outline covers the next line. `--box` is drawn once, by the first
  line, at the block's size (`boxw`/`boxh`). The result is bit-identical to one multi-line drawtext
  on 8.1.3 and 6.1.1 at every position tested, with and without `--box`. The 8.0.1 output is
  bit-identical to 8.1.3's single drawtext with DejaVu Sans. The cost of measuring is one small
  ffmpeg run, also under `--dry-run`, because a plan with guessed positions would not be the
  run's plan. Not exact: a font whose glyph boxes are not whole pixels (unhinted, e.g. FreeSerif
  Bold Italic) sits one row lower, because drawtext reports `top_a` rounded up. A fixed release
  plans the single drawtext it always did, byte for byte. Code: `overlay.per_line_drawtext()`,
  `_common.drawtext_line_metrics()`. Tests: `test_overlay_per_line_route_draws_what_one_multi_line_drawtext_draws`,
  `test_overlay_multi_line_text_draws_no_box_at_the_line_break`,
  `test_multi_line_text_avoids_drawtext_on_releases_that_draw_the_line_break`.

## 2.10.9 — doctor's FFmpeg advisory and the Python 3.9 deprecation

- **The FFmpeg CVE advisory is a warning, never a failure, and never says "vulnerable".** `doctor`
  sees only the upstream number in `ffmpeg -version`, and distributions backport fixes under it
  (Ubuntu `8.0.1-3ubuntu2`, Debian `+deb13u1`), so the line says the build is older than the first
  upstream release with the fix and that a distro may have backported it. It names an update command.
  `ok`, each tool's `usable` and the exit code stay what the capabilities say: an advisory that
  failed doctor would fail every patched distro build. Code: `_contract.ffmpeg_security()`.
  Tests: `test_ffmpeg_security_compares_with_the_fix_on_the_version_s_branch`,
  `test_doctor_advisory_is_a_warning_never_a_failure`.
- **A version on a branch with no fixed release is compared with the oldest release that has the
  fix.** security.html lists CVE-2026-8461's fix under 9.0, 8.1.2 and 8.0.3 and under no 7.x or 6.x
  release. Read literally, "older than the fix on its branch" would leave 6.1 and 7.1 (Ubuntu 24.04,
  Debian 13) silent. The line for them says no release on their branch is listed with the fix,
  which is what the page shows; it does not claim the old branch has the bug. A version that is not
  a release number (`N-12345-g…`, a dated git build) is `unknown` and gets no line.
- **The table is hand-maintained and offline.** It is the list on ffmpeg.org/security.html on the
  date in `FFMPEG_ADVISORIES_CHECKED`, and only CVEs that page lists go in. Fetching it at run
  time would break `execution.network: false`, and a stale table only means a missed warning, not
  a false one. Test: `test_ffmpeg_advisory_table_is_dated_sourced_and_documented`.
- **The Python 3.9 deprecation is on stderr only; the FFmpeg advisory is in the document too.**
  Every deprecation warning has been a stderr line (`--crf` in 1.10), and the machine-readable
  form is `contract --json`'s `deprecated`. The FFmpeg advisory is about the machine, which is what
  `doctor --json` describes, so it has a key (`ffmpeg_security.warnings`). The 3.9 floor and CI's
  3.9 job stay until 3.0. 3.0.0 removed the support and these tests; the refusal is pinned by
  `test_3_0_removed_python_3_9_and_ffmpeg_5_on_every_surface` and
  `test_doctor_reports_an_unsupported_python_or_ffmpeg_and_fails`.
