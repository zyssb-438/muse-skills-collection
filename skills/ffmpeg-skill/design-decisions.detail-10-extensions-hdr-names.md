# Design decisions — detail 10: After 3.9.2 — audio-only output extensions, and a still given to export or join (#517, #531) … After 4.2.2 — the answer is a command, and three options by request

Detail for [docs/design-decisions.md](docs/design-decisions.md). Audio-only extensions and stills, multi-clip timeline size, refused streams and output identity, HDR/BT.2020 RGB, setup command, file names and unusable inputs, review page, one name per meaning, numeric ranges, one file per -o, answer-as-command.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 3.9.2 — audio-only output extensions, and a still given to export or join (#517, #531)

- **`.aif`, `.aiff` and `.caf` outputs are written as that container, in 16-bit PCM; a `.wma`
  output is written only as a stream copy of WMA sound, and refused, `kind: input`, where the run
  would encode into it** (#517, item 1). The audio extensions the skill reads
  (`AUDIO_MEDIA_EXT`) were wider than the ones it had a codec for (`AUDIO_CODECS`), and an
  extension with no codec was taken for a video container: `cut.py` (from a video, and
  `--accurate` from any source), `audio.py`, `silence.py` and `loudness.py`, from a video or an
  audio source, given `-o x.aiff` (or `.aif`, `.caf`) mapped the picture or encoded AAC and
  failed in the muxer (`kind: ffmpeg`, "Nothing was written"), after a dry run had completed with that plan; an audio
  `join.py` refused it as "cannot fill a video container"; `render.py`'s audio-only delivery (the
  podcast template) refused it as a copied `.mp4`. A stream copy of PCM (`cut.py` of a `.wav`,
  `metadata.py`) already wrote it. `-o x.wma` completed, verified, in every tool of the sweep that
  writes media but `waveform.py` and an audio `join.py` (both refused it), with the tools' H.264
  and AAC (or the copied stream) in an ASF file. The three are now in
  `AUDIO_CODECS`, so `is_audio_output()`, `audio_codec_for()` and every tool that reads them agree,
  a dry run included: `-c:a pcm_s16be`, the AIFF and CAF muxers' own default and the same 16-bit
  PCM as `.wav` (big-endian, plain AIFF's byte order), lossless, so `--bitrate` / `--audio-bitrate` is
  refused for them as for `.wav` and `.flac` (`LOSSLESS_AUDIO_EXT`). A stream copy keeps the
  source's PCM (a `.wav`'s `pcm_s16le` is copied as it is: ffprobe reads `pcm_s16le` in the
  `aiff` or `caf` file); a
  copy of a source that is not PCM is re-encoded, as for `.wav` (`cut.cut_one()`). `render.py`'s
  audio list is `AUDIO_CODECS` now, not a copy of it. `.wma` is what is left of the read set
  (`decision.UNWRITTEN_AUDIO_EXT`, the read set less the written one). The skill has no WMA
  encoder line, and the ASF muxer writes anything under the name, so a run that would encode into
  `.wma` is refused with reason `output_extension_unsupported` by
  `runner.refuse_unwritten_output()`, whose hint names the extensions `AUDIO_CODECS` writes; `run()`
  calls it for every ffmpeg command it records or runs, beside the missing-extension rule
  (`output_extension_missing`, A159), so before the command that would write the file runs, a dry
  run included, and it is the same refusal whether the name came from `-o` or from a `.wma` input's
  default (`talk_loudnorm.wma`). What it lets through is the result that was right before: a
  command that encodes nothing (every audio codec option `copy`, no filter) from inputs whose sound
  is WMA as ffprobe names it (`runner.WMA_CODECS`: wmav1, wmav2, wmapro, wmalossless, wmavoice) and
  that hold no picture or drop it (`-vn`), the parts of a copy join (`-f concat`) read from its
  list (in a dry run, parts not yet written named `.wma` count, as each part's own command was
  checked). So `cut.py` without `--accurate` (`--segments` included) and `metadata.py` still write
  the source's WMA into ASF, a review of the first version of this change having found that
  refusing every `.wma` broke them. Only wmav1 and wmav2 were run (FFmpeg 6.1.1 encodes those two;
  wmapro, wmalossless and wmavoice have decoders only, so no fixture was made and those three are
  allowed by name, not by a run). `cut.py`'s copy is judged by its written length and re-encoded
  when it lands `--tolerance` or more off (or wrote no stream, or failed): into `.wma` that
  re-encode is refused with the same reason, the copy this run wrote is removed so no file is left
  under the name (a copy that failed wrote none: `run()` replaces an existing path only on success, so the
  file `--overwrite` named is the caller's earlier one and is left), and a note says `--tolerance -1` keeps the copy as it lands; a dry run cannot
  know the length and says so in its notes (`cut.cut_one()`). `loudness.py` and `silence.py` always
  encode, so they call the refusal before their measuring pass, beside their other output guards;
  `join.py` (an audio join encodes) and `render.py` call it before their own extension rules, which
  would name `.wma` a video container or a copied `.mp4`. `render.py` refuses where it would write the
  file: a run that reaches the delivery (not a `--stop-after` preview) of more than a single uncut clip,
  and at the delivery when any stage after `clips` made the file; a single uncut WMA clip no stage
  touches is the source itself and is copied as it was, as before #517. `waveform.py` keeps its own refusal of every audio-only extension
  (it writes a picture). Checked on FFmpeg 6.1.1 only, by probing the written file: format `aiff`
  or `caf`, one audio stream, `pcm_s16be` (`pcm_s16le` for the copy), its length within one sample
  of the same tool's `.wav`; for `.wma`, format `asf`, the source's WMA codec and the same packet
  count as ffmpeg's own copy of the window. Not changed: a tool that writes a picture given an audio-only
  extension, `.wav` included, still fails in the muxer (`kind: ffmpeg`), as before (the sweep:
  every picture tool of `tests/sweep.py`, and `join.py` of video clips); that is a class of its
  own. Code: `decision.AUDIO_CODECS`, `decision.UNWRITTEN_AUDIO_EXT`,
  `runner.refuse_unwritten_output()`, `runner._copies_wma_only()`, `cut.cut_one()`,
  `join.join_audio()`, `render.AUDIO_EXT`, `loudness.main()`, `silence.main()`. Tests:
  `test_aif_aiff_and_caf_outputs_are_written_as_that_container`,
  `test_a_wma_output_is_refused_before_ffmpeg_runs`,
  `test_a_failed_wma_copy_leaves_the_file_it_was_to_replace`,
  `test_a_render_refuses_wma_only_where_it_would_write_one`,
  `test_a_stream_copy_of_wma_sound_into_wma_is_kept`.
- **A still given to `export.py` or `join.py` is refused, `kind: input`, naming the still and
  `insert.py`** (#531, the two items "After 3.8.23" left for a decision). Option (a) of that entry:
  a delivery of one frame and a join of one frame are never meant, `insert.py STILL --duration T`
  makes the clip, and holding a still for a time nobody stated is the decision this skill leaves to
  its caller. Before, on FFmpeg 6.1.1: the `export.py` presets tried (`youtube`, `reels`, `h265`,
  `prores` and `--preset copy`) wrote one frame (0.04 s, 0.033 s for `reels`) with
  `verified: true`, `--preset gif` failed in its muxer (`kind: ffmpeg`), and the alpha presets
  refused an opaque still for its lack of alpha (`prores4444` wrote an RGBA PNG as one frame,
  verified);
  `join.py --transition none` joined one frame, verified; a transition was refused as "0.04s, too
  short for a 0.48s transition" in a real run and planned in a dry run; `--copy` was refused as a
  stream-layout mismatch; a still beside audio-only inputs was refused as a picture among sounds.
  None of these was a still working on purpose (no entry or test kept one), so every preset and
  every `--transition`, `--copy` included, now meets the same refusal through
  `_common.emit.refuse_still()`, a dry run included, wherever the still stands in the join; a
  dry run's pending input is not a still. Siblings through these two: a `render.py` project whose
  clip is a still with an `export` stage wrote one frame, verified, and is refused by the export
  stage; two clips, one a still, were refused by the join's transition rule and planned in a dry
  run, and are refused by the join now, a dry run included. The rest of the class recorded "After
  3.8.23" (`fit.py STILL --aspect`, `stabilize.py`, `reverse.py`, `scenes.py`, `graphics.py`
  without `--end`, `look.py`'s contact sheet) is not changed here. Code: `export.main()`,
  `join.main()`. Test: `test_a_still_given_to_export_or_join_is_refused` (and a clip `insert.py`
  made of the still is exported and joined).

## After 3.9.3 — the timeline of several clips takes its size from fit (#526)

- **The `fit` object wins over the frame for any number of clips, in the render and in
  `--export-timeline`** (#526, option (a) of "After 3.8.21"). The render's fit stage gives fit.py
  the `fit` object's aspect, mode, width and height and the frame's only where the object has
  none (`setdefault`), as it always did for one clip; the export writes the sequence from the
  same merge (`frame.update()` with the object's aspect, fit, width, height and fps) whatever the
  number of clips. Before, a multi-clip render gave fit.py the frame's sides in one case only
  (an aspect and one side, and no size or other aspect in the object) and otherwise fitted the
  object inside the joined picture, while the export sized the sequence from the frame alone.
  Over two 160x120 clips joined without a transition, on FFmpeg 6.1.1 (rendered with
  `--stop-after fit`, exported as FCPXML):

  | frame | fit | 3.9.1 render / sequence | now, both (= one clip, before and now) |
  |---|---|---|---|
  | 16:9 | 1:1 | 120x120 / 160x90 | 120x120 |
  | 16:9, width 320 | 4:5, crop | 192x240 / 320x180 | 320x400 |
  | 1:1 | width 200 | 200x200 / 120x120 | 200x200 |
  | 320x180 | 1:1 | 180x180 / 320x180 | 320x180 |
  | 16:9 at 25 fps | fps 24 | 24 fps / 25 fps | 24 fps |
  | width 100 | none | 100x74 / 100x76 | 100x76 |

  Why (a): one rule for one clip and for several, the rule #506 already gave a one-clip project,
  and a `fit` object over several clips keeps doing something that can be seen. Option (b), the
  frame wins, would have kept every multi-clip render's size only by making the `fit` object's
  aspect and sides mean nothing there. What the merge implies is the one-clip rule's, now for
  several clips too: a frame with both sides keeps them under a `fit` object that gives only an
  aspect (fit.py's `frame_size()` uses two given sides as they are), so frame 320x180 with `fit`
  1:1 is 320x180 with the picture fitted to it, not a square; and a `fit` object with one side
  takes the frame's other side (`fit {width 36}` under a 72x128 crop frame is 36x128, the
  picture cut to that). The rate is the object's too: the render's fit.py already took
  `fit.fps`, and the multi-clip sequence stated the frame's. No `notes` line says the object
  won: the one-clip render has never written one, and both are the documented rule.
  The frame's rate is not handed to fit.py for several clips (join.py already conformed them to
  it), and a multi-clip project with no fit stage of its own (no `fit` object, `frame.aspect` or
  `frame.fit`) still gets none: join.py delivers the frame's sides and rate.
- **A frame of one side gives join.py both sides, the other one by fit.py's rule.** join.py
  takes a lone `--width` to the first clip's aspect and rounds both sides down to even, fit.py
  and the sequence round them up (`frame_size()`): `{width 100}` over 4:3 clips rendered 100x74
  against a 100x76 sequence, `{height 75}` over a 128x72 first clip 132x74 against 136x76, and
  `{width 101}` over it 100x56 against 102x58. render.py now computes the other side with `frame_size()` from the first clip's
  displayed size (`display_size()`, as join.py and the export read it) and passes both. A side
  that is not a whole number goes to join.py as written, which refuses it as before. With this
  and the entry above, the gaps (1) and (3) of "The sequence is the project's frame" are closed;
  (2), join.py's padding before a crop, remained until #552. An effective crop
  now fits each source inside the delivery canvas with join.py's crop mode, using
  the same size as the exported sequence.
- **Two combinations the first version left apart (review of #553).** A frame of one side whose
  side the `fit` object gives too: the join is sized from the object's value (the object giving no
  other side), since fit.py derives the other side from the joined canvas and the export from the
  clip (`{width 100}` with `fit {width 200}` rendered 200x152 against 200x150). A key the `fit` object
  gives as `null` is dropped before the frame's values are merged in, as the export already read it
  (frame 320x180 with `fit {aspect 1:1, width null}` rendered 180x180 against 320x180, for one clip
  too). Both are rows of `test_a_sequence_of_several_clips_takes_the_fit_objects_frame`.
  A third: with `frame.fps` and a different `fit.fps` the clips were joined at the frame's rate and
  conformed again by fit.py, each clip rounded twice, where the sequence rounds each once at the
  delivered rate (two 0.7 s clips, frame 25 fps, fit 24 fps: 35 frames against 34; two 8-frame clips: 13
  against 12). join.py now gets the `fit` object's rate where it gives one, the frame's otherwise
  (`test_several_clips_are_joined_at_the_rate_the_fit_object_delivers`). Measured on FFmpeg 6.1.1.
  Filed as #552: (2) above.
- **Which projects render differently.** Only projects of two or more clips (an audiogram
  project joins nothing and is not one). (i) With a fit stage (a `fit` object, `frame.aspect` or
  `frame.fit`) and a frame width or height, fit.py now gets the frame's sides, except where it
  already did (an aspect and one side in the frame, no size or other aspect in the object). The
  delivered size changes where the object's aspect or sides were fitted inside the join (the
  table above); where the join already had the size fit.py now asks for (a `fit` object of only
  `duration` under a frame of both sides), the size is the same and the fit stage's command
  line, and so its `--cache` key, differ. (ii) With a frame of exactly one whole-number side,
  join.py gets both sides: the size changes where that side is odd or the first clip's aspect
  makes the other one odd, and the join's command line changes in every such project. Their exports change where a
  `fit` object exists (its aspect, mode, sides or rate now size the sequence), and a
  `fit.aspect` or `fit.fit` fit.py refuses is now refused by the export, as for one clip. A
  multi-clip frame of both sides and `frame.fit` with no aspect and no `fit` object failed in
  fit.py ("nothing to do") and now renders at the frame's size. One-clip projects are unchanged:
  `test_a_sequence_of_several_clips_takes_the_fit_objects_frame` pins their sizes and rates at
  3.9.1's (that test, run against 3.9.1's render.py, fails only its two-clip rows).
  Swept: every place that sizes a render or a sequence from `frame` or `fit` -- render.py's join
  and fit stages, `export_timeline()` for `.fcpxml`, `.edl` and `.otio` (one `timeline.build()`
  for all three; FCPXML states the size, EDL and OTIO only in the reframe note), and `batch.py`
  with a project recipe (it runs render.py, so it renders what render.py does: 120x120 for the
  first row above, before and after). `tests/sweep.py` over a 4:3 clip against a 16:9 one
  printed no differing row (the single-file tools do not read a project). `multicam.py
  --write-project` writes no frame or fit, and a delivery template is one clip. Measured on
  FFmpeg 6.1.1 only. Code: `render.main()` (the join and fit stages), `render.export_timeline()`.
  Tests: `test_a_sequence_of_several_clips_takes_the_fit_objects_frame`,
  `test_a_multi_clip_render_delivers_the_sequence_size`,
  `test_a_one_clip_sequence_takes_the_fit_objects_frame`.

## After 3.10.0 — a refused stream costs only itself, and an output is what its name says (#539)

The leftovers of #515, #517 and #520, each reproduced on FFmpeg 6.1.1 (Linux) with lavfi fixtures
before it was changed. Five classes are changed, two are left for a decision.

- **A data stream the container refuses is retried away alone; the subtitles beside it stay**
  (item 5). `run_keeping_subtitles()` retried without every subtitle and data stream when any of
  them failed the first attempt, so an MP4 with a mov_text track and a start timecode (tmcd) lost
  the track in every tool that uses the helper: written to Matroska, which takes no data stream,
  and on FFmpeg 6.1.1 to MP4 too (a copied tmcd track is refused there). The helper has
  `export.py`'s rungs now (subtitles and data, the subtitles alone, neither), and a rung is tried
  only when the source holds what it drops, so a source with one kind of stream is still encoded
  twice at most. Each retry is a `non_av_streams_dropped` fallback with `dropped`, the stream
  types it leaves out, as `export.py` records it. `dropped_non_av_streams` is read back after the
  data-only rung: false when the written file holds as many data streams as the source (the
  MOV/MP4 muxer writes a timecode track of its own from the picture's timecode tag), true into
  Matroska. Not changed: a source with a data stream and no subtitle still reports `true` after
  its retry, whatever the muxer wrote, as before. Not changed either: `color.py --retag`'s
  re-encode, which has its own two-step copy of the same streams (`-c:s copy`, no conversion,
  both dropped together). Routing it through the helper kept a mov_text track into `.mkv` and
  then reported `dropped_non_av_streams: false` beside a second audio track the re-encode leaves
  out, which `test_color_retag_fallback_keeps_extra_audio_and_subtitles_when_it_can` pins as
  `true`; what that field should say there is a decision. Seen in the sweep and not changed: a tool whose picture goes through
  `-filter_complex` (`graphics`, `overlay`, `pad`, `redact`) writes no timecode tag, so its MP4
  holds no timecode track; `source_carry` lists the timecode as dropped. Code:
  `runner.run_keeping_subtitles()`, `runner._non_av_kinds()`. Test:
  `test_a_refused_data_stream_does_not_cost_the_subtitles_beside_it`; unchanged and still passing:
  `test_run_keeping_subtitles_records_the_first_attempts_error`.
- **`metadata.py` refuses, before ffmpeg runs, a stream the output's container does not take as a
  copy** (item 6). It copies every stream (`-map 0 -c copy`), so nothing can be converted, and a
  SubRip MKV written to `.mp4` failed in the muxer (`kind: ffmpeg`) after a dry run that said
  completed. The same happened for a mov_text MP4 to `.mkv`, a timecode track to Matroska or
  WebM and an attachment outside Matroska. Each is `kind: input` now, a dry run included, naming
  the stream, with a hint: keep the source's container, or change it first with
  `export.py --preset copy`, which converts a text track. Only what MPEG-4, Matroska and WebM
  are known to refuse is judged (each case run against ffmpeg's own copy on 6.1.1); another
  container is left to its muxer. The sweep found the same failure in the source's own container:
  FFmpeg 6.1.1's MP4 muxer refuses a copied tmcd track ("Could not find tag for codec none"), so
  `metadata.py` failed for every MP4 with a start timecode. The copy is tried as it is, and when
  it is refused the track alone is left out and the muxer writes it again from the picture's
  timecode tag (a `non_av_streams_dropped` fallback; the label read back is the source's). An
  FFmpeg that takes the copy is not affected; none was run. Not changed: `color.py --retag`'s
  stream copy of such an MP4 still fails and re-encodes (`reencoded: true`, with a note). Code:
  `metadata.refuse_uncopyable_streams()`, `metadata.non_av_streams()`, `metadata.main()`. Test:
  `test_metadata_refuses_a_stream_the_output_container_does_not_take_as_a_copy`.
- **A picture is not written into an audio-only extension** (item 3). The tools that always write
  a picture took `-o x.m4a` and completed, verified, with H.264 in a file named for sound, and
  failed in the muxer for `-o x.wav` (`kind: ffmpeg`) after a dry run that said completed;
  "After 3.9.2" left this as a class of its own. One check in `run()`, beside the WebM rule,
  refuses it for every ffmpeg command (`kind: input`, reason `output_extension_audio_only`), dry
  runs included: an output extension in `AUDIO_MEDIA_EXT`, a video encoder named for it (`-c:v`
  other than `copy`), no `-vn`, and an input that can give a picture. The sweep (every
  media-writing tool of `tests/sweep.py` with `.m4a` and `.wav`, a run and a dry run each, and
  `join`, `insert`, `background` by hand): every picture tool is refused, and `audio`, `cut`,
  `loudness` and `silence` still write the sound. `metadata.py` copies, so it has the same
  refusal by its own rule when the source has a picture (a cover picture beside its sound is
  still copied). `waveform.py` keeps its older refusal. Not changed, because a stream copy is not
  judged from the command: `sync.py --replace-audio -o x.m4a` copies the picture into the `.m4a`
  (`-o x.wav` is refused in a run, where the copy fails and the re-encode is checked, but planned
  in a dry run), and `join.py --copy` was not run. Code:
  `runner._check_picture_into_audio_extension()`, `metadata.main()`. Test:
  `test_a_picture_written_into_an_audio_only_extension_is_refused_before_ffmpeg_runs`.
- **A sound-only output of `audio.py` or `loudness.py` holds a late sound's lead as silence**
  (item 1). A source whose sound starts 0.476 s after its picture came out with the sound at 0
  in `.wav` and `.flac` (no start time) and in `.m4a` only as an edit a decoder does not pad, so
  the extraction was that much early and that much shorter. Both tools re-encode, so #409's
  rule applies ("a late sound padded with silence", as `cut.py --accurate` and `silence.py`
  already do; the copy `cut.py` keeps its `audio_lead_dropped` warning, a decision of "After
  3.8.22"). `audio.py` pads first in the main track's chain, so every later stage and `--tempo`
  work on the file's clock from 0 (`--replace` reads the replacement's own lead);
  `loudness.py` pads after the trim that counts from the first sample, and its `duration` step
  expects the sound's length plus the lead. A lead of half a millisecond or less is not padded
  (`sync.py`'s bound), a source without a picture has none, and beside a copied picture the
  container holds the start and nothing changes. Seen and not changed, with a plain source too:
  `loudness.py -o x.mp3` reports `verified: false` (the MP3 is 38 ms longer than the one AAC
  frame the step allows) and `-o x.opus` of a 44.1 kHz source fails in libopus (`kind: ffmpeg`).
  Not run: an audio `join.py` and `render.py`'s audio-only delivery of such a source. Code:
  `decision.late_sound_lead()`, `decision.PAD_SOUND_FROM_ZERO`, `audio.main()`,
  `loudness._normalize()`. Test: `test_a_sound_only_output_keeps_a_late_sounds_lead_as_silence`.
- **`graphics.py`'s fades and the lower third's slide fit a window shorter than they are**
  (item 2). The 0.3 s fade in and out (drawtext's alpha, and `\fad(300,300)` on the ASS route;
  250 ms for the sticker there) was fixed: a window under 0.3 s never reached its fade-out, so
  the text vanished part way up, and one between 0.3 and 0.6 s jumped down in brightness where
  the fade-out took over (measured per frame on both routes). Each fade is `min(0.3, window / 2)`
  now, the cap the emoji overlay already had. The lower third had the same shape in position
  (0.4 s in, 0.3 s out: in a shorter window the bar jumped back where the slide-out took over,
  measured on drawtext; the ASS route's three timed lines were reasoned about, not measured); the
  two share a short window 4:3. A window of 0.6 s (0.7 s for the lower third) or
  more writes the expressions it always did. Not changed: the sticker's 0.25 s rise, which a
  window shorter than it only cuts short. Code: `graphics.main()` (`fade_s`, `in_s`, `out_s`).
  Test: `test_graphics_fades_and_slides_fit_a_window_shorter_than_they_are`.
- **Left for a decision: `caption.py`'s burn and `waveform.py` drop the source's subtitle track**
  (item 4). Reproduced; nothing changed. The timeline is kept, so the rule above would keep the
  track, but a burn may be of the very cues the track holds, and then keeping it shows them twice.
- **Matroska audio uses `.mka`** (item 7). Before this decision, a cut to `.mka` planned
  to keep picture. FFmpeg's default stream selection kept only sound, so `stream_lost` triggered
  a re-encode that explicitly mapped picture into the `.mka`. The audio extension table now
  treats `.mka` as sound-only. Every re-encoded `.mka` cut uses FLAC. Copy mode can retry
  after a recoverable muxing error, a missing stream, or a missed length tolerance. A terminal
  failure such as a full disk stops the run. Use `.mkv` to keep the picture.
- **What the review of #554 found in the five changes above, each measured on FFmpeg 6.1.1 first.**
  `waveform.py`'s older refusal of an audio extension had no `reason` while README named
  `output_extension_audio_only` for every picture tool; it gives that reason now, from its own
  place ahead of its measuring passes. The `dropped_non_av_streams` text in the contract said
  "false when the muxer writes the timecode track itself" without the condition stated above (a
  source with both a subtitle and a data stream); it says it now. `audio.py --audio-stream N`
  read the first track's start for the lead: a second track 0.476 s late beside a first at 0 was
  written 2.53 s long with the sound at 0, and is 3.0 s with the sound at 0.49 s now
  (`audio.main_track_lead()` reads the selected track's start; `loudness.py` has no
  `--audio-stream`). `metadata.py`'s preflight left `.m4a` out of the MPEG-4 family, so sound with
  a SubRip track written to `.m4a` still failed in ffmpeg after a dry run that completed; and its
  timecode retry into `.m4v` completed without the timecode (the ipod muxer writes no tmcd track
  unless asked; `source_carry` listed it as dropped), so that retry passes `-write_tmcd 1` and the
  label read back is the source's. In `graphics.py`, the lower third's two slides met at an
  instant the ASS route writes in centiseconds (0.61 for 0.614286 in a 0.5 to 0.7 s window), so
  the text's slide-out led the bar's: no frame differed at 25 or 30 fps, one did at 60 fps (the
  text 11 px ahead of the bar at 640 px wide, 2 px between the routes after); the instant is
  rounded to a centisecond for both routes when the slides fill the window. A window they fill
  exactly had a rest line of no length whose emoji PNG, which has no fade, showed for the one
  frame at that instant (saturation of the bar's corner 30.7 on that frame against 4.8 and 2.1
  beside it; 6.6 after); the line is not written. The sticker's 0.25 s pop was cut on the ASS
  route only, so in a 0.2 s window drawtext peaked at 1.18 against 2.10 (full strength 2.10); the
  pop is `min(0.25, fade)` on both, and its ASS `\move` with it. Tests: the five above, extended.
- **The padded lead is cut into frames of 4096 samples (`asetnsamples=n=4096:p=0`).** From #554's
  CI log, not measured locally: on FFmpeg 9.0.2 `loudness.py -o x.flac` of a late sound failed
  in the FLAC encoder ("invalid block size: 111305"), the pad having handed it the lead and the
  sound as one frame; 6.1.1 splits the frames itself. The split is part of
  `decision.PAD_SOUND_FROM_ZERO`, so `audio.py` and `loudness.py` both have it, for every codec
  (the lengths and onsets measured on 6.1.1 are the same with it, `.wav`, `.flac`, `.m4a`,
  `.mp3`, `.ogg` and `.opus`). Whether it clears the failure on 9 is reasoned from the encoder's
  message. Not changed, and likely to meet the same on FFmpeg 9 where a filter upstream emits one
  large frame: the same pad without the split in `cut.py --accurate` to `.flac` (`cut.cut_one()`)
  and in the re-cut `silence.py` and `cut.py --segments` use (`cut.join_from_source()`). The same
  CI run had two data streams in the fixture of
  `test_a_refused_data_stream_does_not_cost_the_subtitles_beside_it`; the new tests no longer
  assert how many data tracks a muxer writes.
- **The fade's alpha is held in 0..1.** From #554's CI on FFmpeg 9.0.2 (macOS), not reproduced
  here: the drawtext chip in a 0.5 to 0.95 s window was 6.94 on the frame at `--start` where
  every other frame was under 1, in that one window only; the same subtest passes on 6.1.1, 7.1
  and 8. Evaluated by hand, the expression is exactly 0 on that frame and on a frame at `--end`,
  and negative on a frame the window selects a hair before `--start` (1.234567 s for
  `--start 1.235` at 30000/1001: -0.0014). FFmpeg 6.1.1 draws nothing for 0 or a negative alpha
  (measured: the frame is black for -0.05 and 0), so the cause on 9 is not established. The
  expression is `max(0,min(1,...))` now, which removes the negative case by construction; on
  6.1.1 every frame of the three windows measures as before. It does not change the frame at
  `--start` itself, whose alpha was 0 already, so it may not clear the CI failure. Leaving that
  frame out of the drawtext's `enable` would, if a zero alpha is what FFmpeg 9 draws wrongly, but
  `test_a_window_or_a_length_on_a_frame_time_keeps_that_frame` pins the `enable` text of this
  drawtext, so it was not done; that needs an FFmpeg 9 run and a decision. The test is not
  loosened: one rise and one fall, which a first frame brighter than the next fails. Code:
  `graphics.main()` (`fade_a`).

## After 3.10.1 — an HDR or BT.2020 RGB source is made YUV with the matrix its line tags (#544)

- **The class: an RGB source is converted to YUV with FFmpeg's default matrix under a tag that
  names another.** SDR RGB sources are converted to BT.709 explicitly
  (`bt709_matrix_filter()`, after 2.10.1), and measured again here they are right (C03028/30C050/2030C0/808080
  in gbrp FFV1, tagged BT.709 or not, through `fit.py` and `crop.py`: C13028/30C150/1F30C0/808080
  read by the bt709 tag). An RGB source that probes HDR or BT.2020 was left out of that
  ("FFmpeg's own conversion makes its YUV, as before", #496; recorded as seen and not changed in
  "After 3.8.23"), and the 10-bit line that keeps such a source's colour tagged
  `v.color_space or "bt2020nc"`. Two things followed, both measured on FFmpeg 6.1.1 with a
  160x120-per-patch gbrp10le FFV1 source of those four colours, BT.2020 primaries, PQ transfer:
  - matrix tag `gbr` (what FFmpeg 6.1.1 writes into the FFV1 `.mkv` of an RGB filter graph
    without being asked, and what PNG-in-MOV, qtrle, utvideo and libx264rgb copies of that file
    probe as: the usual case; the untagged one needs `-colorspace unknown` to make): the line passed
    `-colorspace gbr`, which no encoder option parses, and every re-encode failed inside ffmpeg
    (`kind: ffmpeg`, "Nothing was written"): 21 rows of `tests/sweep.py` against a YUV PQ
    baseline (`caption`, `crop`, `cut`, `cut --accurate`, `deinterlace`, `denoise`, `fit`,
    `freeze`, `graphics`, `loop`, `overlay`, `pad`, `proxy`, `redact`, `reverse`, `silence`,
    `speedramp`, `sphere`, `stabilize`, `straighten`, and `verify` through them), plus
    `export.py --preset youtube-hdr`, `join.py`, `multicam.py`, `broll.py` and
    `overlay.py --video` by hand;
  - no matrix tag: the same tools completed and wrote BT.601 YUV tagged bt2020nc. Read by the
    tag the patches were C53525/2BB14D/1F3BC8/808080 (up to 15 of 255 off; read as BT.601 they
    were the source's), in every one of those tools: the sweep printed no differing row for
    any of them (its rows are what a tool said), so each output was decoded and compared with the same tool's output from a YUV PQ
    copy of the picture.
  An RGB file tagged `bt2020nc` (a mislabelled one, made with `-colorspace bt2020nc`) was
  right before: FFmpeg 6.1's scaler converts by the frame's own tag.
- **Decided: the line names the matrix it tags.** `color.hdr_line_matrix()` is the matrix tag
  of the 10-bit line: a YUV source's own, or bt2020nc without one, exactly as before; for an RGB
  source, its tag when that names a matrix swscale can make (bt2020nc, bt709, the BT.601 names,
  fcc, smpte240m: the frames FFmpeg 6.1 already converted by that tag), else bt2020nc.
  `color.hdr_rgb_matrix_filter()` is the conversion
  (`scale=out_color_matrix=bt2020:out_range=tv,format=yuv444p10le`: the matrix only, limited
  range, 4:4:4 at the line's 10 bits, as `rgb_to_bt709_filter()` is 4:4:4 at 8), and it rides on
  the encoder line the way the BT.709 one does: `video_args()` ends with it, `run()` folds it
  in front of the tool's own graph (`fold_bt709_matrix()` recognises it), `matrix_chain()`
  gives it to each RGB clip of a join, a multicam, a cutaway or a PiP on an HDR line (the
  matrix is the line's, so an RGB clip beside a YUV bt2020nc one gets that), `export.py` adds
  it to its `youtube-hdr` and `youtube-av1` lines, and `stabilize.py` and `fit.py`'s picture
  measurement take it from `decision.line_matrix_filter()` instead of each asking
  `bt709_matrix_filter()`. `--codec prores` on such a source gets it too: that line writes the
  same three tags. Primaries and transfer are not touched. `bt709_matrix_filter()` still
  returned nothing for an HDR or BT.2020 source (its test pinned that), so no BT.709-tagged line
  changed (that sentence no longer holds: #559, "After 4.6.1" below).
- **Measured after, FFmpeg 6.1.1.** Both variants, read by the output's bt2020nc tag:
  C03028/30C050/2030C0/808080 from `crop`, `fit --fps 30`, `denoise`, `stabilize`,
  `export --preset youtube-hdr`, `join` (two RGB clips; an RGB and a YUV one, with and without a
  fade), `multicam`, `broll` (RGB over RGB, RGB over YUV), `overlay --video` (RGB layer, RGB
  main), `crop --codec hevc|av1|prores` and `export --preset youtube-av1` (its blue 2130C1). Every picture-writing row of
  the sweep table against the YUV PQ copy: at most 3 of 255 apart (`sphere` 3, `stabilize` and
  `proxy` 2, the rest 0 or 1), except `caption` (9, on the edge of the drawn text, where a
  4:4:4 picture under libass differs from a 4:2:0 one; the patches are equal) and `export`
  (below). HLG and BT.2020 SDR (`bt2020-10`) sources the same through `crop`. The bt2020nc-tagged
  RGB file: the same four colours before and after. `tests/sweep.py` of either variant against
  the YUV PQ copy now prints three rows, the stream copies below. FFmpeg 7, 8 and 9 were not run locally:
  from 7.1 swscale and libavfilter negotiate the matrix from the frames' tags, which this
  conversion sets where 6.1 only writes the pixels, and the SDR counterpart of the same shape
  (`scale=out_color_matrix=bt709`) is what CI already runs there; that this one behaves the same
  is reasoned, not measured.
- **Seen and not changed** (each is its own decision, none is the 10-bit line):
  - an 8-bit BT.709 line given an HDR or BT.2020 RGB source: `export.py`'s fixed presets (which
    warn `colour_not_converted` and convert nothing, by decision) and `grid.py` (an SDR line
    whatever its cells are). The RGB is made YUV by FFmpeg's default there, BT.601 under the
    bt709 tag: `export --preset youtube` reads CC3D25/26AC4D/1C37C6/808080 where the same
    preset on the YUV PQ copy reads C63828 for the red (BT.2020 samples under the bt709 tag,
    the decided part). Converting it is `bt709_matrix_filter()` returning a filter for an HDR
    RGB source, which
    `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with` pinned as None;
    proposed here, done in #559, "After 4.6.1" below.
  - an SDR RGB clip on an HDR line (`join.py HDR.mkv SDR_RGB.mkv`): still FFmpeg's conversion
    (C53525 by the bt2020nc tag). Its primaries and transfer are not the line's either; a matrix
    alone would not make it right.
  - (done in #559, "After 4.6.1" below) an alpha line (`--keep-alpha`, `--transparent`) and `export.py --preset prores` of such a
    source write no matrix tag at all (and here no primaries or transfer either: ProRes 4444 of
    the PQ fixture probes unknown/unknown/unknown, its YUV BT.601). Nothing disagrees with a tag
    there, so it is not this class; that the HDR tags are lost is. #496's sentence for the alpha
    line ("an HDR or BT.2020 one is not converted to BT.709: FFmpeg's own conversion makes its
    YUV") still describes it.
  - an RGB layer (a logo, an emoji, a box) on an HDR line: "Not converted ... an HDR line"
    ("After 3.6.0"), unchanged.
  - `audio.py`, `loudness.py` and `metadata.py` to `.mp4` stream-copy FFV1, which MP4 cannot
    hold (`kind: ffmpeg`): the stream-copy class recorded in "After 3.8.23".
  - `color.py --to-sdr` reads RGB and YUV PQ alike (D90000/00E300/0000FA/9A9A9A from both).
- Code: `_common/color.py` (`hdr_line_matrix`, `hdr_rgb_matrix_filter`, `hdr_rgb_matrix_args`,
  `_MATRIX_FILTER_RE`), `_common/decision.py` (`video_args`, `matrix_chain`,
  `line_matrix_filter`, the three places the tag was built), `export.py`, `stabilize.py`,
  `fit.py`. Tests: `test_an_hdr_or_bt2020_rgb_source_keeps_its_colours_on_the_hdr_line`
  (tests/test_picture.py: five variants of the fixture, each asserted before the tool; the
  colours of four patches read by the output's tag, tolerance 7 of 255 on the largest
  error over the four patches, where the wrong matrix puts the green patch 15 and the blue 11 off and
  the lossy 10-bit round trip is at most 2 on FFmpeg 6.1.1 and at most 5 on 7.1 (CI: every patch a
  little dark there, the grey 128 read 126, a level and not a matrix; not run down, since 7.1 cannot
  be run locally); run against 3.10.0's scripts it
  fails 13 of its 15 rows, the two bt2020nc-tagged ones passing as they should),
  `test_an_hdr_line_names_the_matrix_it_tags_for_an_rgb_source` (tests/test_contract.py: the
  helpers, every `--codec` line, the fold).

## After 3.14.1 — `npx ffmpeg-skill setup`, one command for a new machine

- **`setup` installs FFmpeg only through brew, winget or apt-get, and only when `ffmpeg` does not
  run.** Those are the three commands the README already gave by hand. On any other system (dnf,
  pacman, a machine without Homebrew) it installs the skill, says FFmpeg is still missing and
  exits with doctor's non-zero status: a package name guessed for a manager nobody here has run
  is worse than the manual line. `--no-ffmpeg` never runs a package manager.
- **It does not edit a shell profile.** Homebrew's `ffmpeg-full` is keg-only; `setup` puts its
  `bin` on PATH for its own process (so its doctor run sees the build) and prints the `export`
  line. After winget, the terminal that ran it has the old PATH, so `setup` says to open a new one
  and exits non-zero; that is a correct report of this terminal, not a failed install.
- **It does not register the MCP server**, for the reason under "The plugin does not register the
  MCP server": the agents it installs for have a shell. It installs neither Node nor Python.
- **It takes no target flags.** The targets are the agents whose home directories exist
  (`~/.claude`, `~/.cursor`, `~/.codex` or `~/.agents`), Claude Code when none does; choosing them
  is what the plain installer's flags are for, and `setup --all` is refused before a file is
  copied.
- Code: `bin/install.js` (`detectAgents`, `ffmpegInstallPlan`, `setupFfmpeg`). Test:
  `test_setup_installs_for_the_agents_found_and_only_runs_a_named_package_manager`
  (tests/test_contract.py). The three install commands are tested against a stand-in for the
  package manager; none has been run by this test on a machine without FFmpeg.

## After 3.13.2 — file names and unusable inputs (#558)

Seven items of the basics audit of 3.10.0, each reproduced on FFmpeg 6.1.1 (Linux, Python 3.11)
before it was changed. Nothing here was run on FFmpeg 7.1, 8 or 9, on macOS or on Windows; what
is said about them is reasoned and marked so.

- **A still with a `%` in its name is opened with `-f image2 -pattern_type none`.** The A7 entry
  above put `-pattern_type none` alone in front of every image name with a `%`. FFmpeg chooses
  image2 by itself only for a name it reads as a pattern (`logo%d.png`); `a%20b.png` and `50%.png`
  are opened by `png_pipe` (`jpeg_pipe`, ...), which has no such option, and every tool given one
  failed as `kind: ffmpeg` ("Option pattern_type not found": `overlay --image`, `insert`,
  `broll --insert`, `probe`). Naming the demuxer makes both cases one: measured for `a%20b`,
  `50%`, `p%d` and `q%03d` as `.png` and `.jpg` (the decoded pixel is the file's own, not the
  numbered neighbour's), and the decode of a `%`-named file is byte-identical with and without the
  two options for the 20 of the 21 extensions in `_IMAGE2_EXT` this build writes (`.xpm` it
  cannot write). Forced, image2 takes the codec from the extension, as it already did for a `%d`
  name: a JPEG named `x%20y.png` does not open (it did not before either). That `image2` accepts
  `pattern_type none` on 7.1 to 9 is reasoned from the A7 guard having passed CI there for `%d`
  names, which image2 was already reading. Code: `runner.still_input_args()`. Test:
  `BasicsAudit558Tests.test_a_percent_in_a_still_name_is_that_file_pattern_or_not`; the exact
  argument list `test_a_percent_in_a_still_path_never_opens_another_file` pins moved with it.
- **A relative path with a colon in its first segment is written `./...` inside a filter.**
  `escape_filter_path()` went through `Path()`, which drops a leading `./`, so
  `caption.py --srt ./a:b.srt` reached the subtitles filter as `a\\:b.srt`; the filter opens its
  file through libavformat, which read `a` as a protocol ("Protocol not found"). `d:e/c.srt` failed
  the same way, and so does `metadata=print:file=` given such a name directly. `lut3d`, drawtext's
  `fontfile`/`textfile` and `ssim`'s `stats_file` open with `fopen` and worked before; `./name` is
  the same file to them. An absolute path is unchanged. On Windows the path is judged as a Windows
  path (`PureWindowsPath`): `C:/x`, `C:\x` and the drive-relative `C:x` keep their form, because
  the drive's colon is escaped and is not a scheme; that branch is tested with `_on_windows()`
  patched, not on Windows. The callers are `caption.py` (subtitles, ass, fontsdir), `graphics.py`
  (ass, fontsdir), `color.py` (lut3d), `stabilize.py` (its own temp path), `_common.drawtext`
  (fontfile, textfile), `_contract.py`'s drawtext check, `_common.emoji` and `_common.probe`
  (temp paths). Test:
  `PictureTests.test_a_relative_path_with_a_colon_inside_a_filter_is_opened_as_a_file`.
- **An output extension the build maps to no muxer is refused before ffmpeg**
  (`output_extension_unknown`, `kind: input`, dry runs included). This changes the sentence in
  "the sweep of A159" above, "An unknown extension (`out.xyz`) is still left to the muxer: telling
  which of FFmpeg's 200-odd muxers a build has would cost a process per run": the cost falls only
  on a run whose extension is outside `runner._COMMON_OUTPUT_EXT` (the extensions the skill names
  and a few every build has), and is paid once per process. For any other extension the build is
  asked: the names from `ffmpeg -muxers` and each one's "Common extensions:" line from
  `ffmpeg -h muxer=NAME` (about 190 short processes, 8 at a time: 1.9 s wall on 4 cores here).
  FFmpeg chooses the muxer by the extension alone, without case, so that list decides; `.mka` is
  in the common set because the Matroska audio muxer shares the name `matroska` and `-h muxer=`
  never lists it. When the build cannot be asked, or one muxer cannot be read, nothing is
  refused and the command runs as before; a `-f` after the last input exempts the output, as it
  does for a missing extension. A static table was not used: it would refuse an extension a
  later FFmpeg adds. Measured on 6.1.1: the 26 tools of `tests/sweep.py` that take `-o`, and
  `join`, `multicam`, `broll`, `grid`, `insert`, `background` and `waveform` by hand, failed as
  `kind: ffmpeg` with a completed dry run and refuse now in both (`render.py --template` refuses
  through its export stage; a project with no export stage has its own rule for the extension). That the two
  listings have the same shape on 7.1 to 9 is not verified; if they do not, the answer is "cannot
  be asked" and the old behaviour. Code: `runner._refuse_unknown_extension()`. Test:
  `BasicsAudit558Tests.test_an_output_extension_no_muxer_has_is_refused_before_ffmpeg`.
- **An input that cannot be media says which it is.** `probe()` refuses a directory
  (`input_is_directory`), an empty file (`input_empty`) and a file ffprobe cannot read
  (`input_not_media`) with a hint each, where it used to pass on ffprobe's lines ("moov atom not
  found" behind a `[mov,mp4,... @ 0x...]` prefix whose address differs on every run). The
  not-media message still opens with "ffprobe failed on PATH", which `verify.py`'s report rows and
  two existing tests match, and keeps ffprobe's own words without the prefix. A file cut short
  and a text file named `.mp4` get the same reason: ffprobe says the same of both. An output this
  run wrote is not judged here (`role="output"` is unchanged), and an ffmpeg failure's stderr
  (`kind: ffmpeg`) still carries the prefixes. Code: `probe._refuse_unusable_input()`,
  `probe._refuse_not_media()`. Test: `test_an_input_that_cannot_be_media_says_which_it_is`.
- **A file the user may not reach is "permission denied", not "not found"**
  (`input_permission_denied`). `os.path.exists()` is false for EACCES as for ENOENT.
  `runner.path_denied()` tells them apart (`os.stat` raising `PermissionError`, or a file that is
  there and not readable), for a real run and a dry run: a dry run used to take such an input for
  an earlier stage's output that was not written yet. A path that is not there stays "input not
  found" with no reason, as before. The same word is used where a tool names a missing file
  itself: `join.py`'s, `audio.py`'s and `render.py`'s problem lists (`reason: "permission
  denied"` beside `"missing"`), `verify.py` (which raised a traceback from `Path.is_dir()`), and
  the SRT, ASS, LUT, chapters, brand, `--image` and layer files. Not changed: side files checked
  with `os.path.isfile()` by tools not listed here. On Windows a directory's mode does not stop a
  search, so only the mocked half of the test runs there. Test:
  `test_a_file_the_user_may_not_reach_is_not_reported_as_missing`.
- **`_contract.py` ends quietly when its reader has gone.** `contract --json | head -40`, README's
  quick start, closed the pipe on a document of about 990 KB; `print()` raised `BrokenPipeError`
  (a traceback, exit 1). It exits 0 with nothing on stderr. The tools write their document with
  `sys.stdout.write()`, which on Python 3.11 here returned normally for a 5 MB document into a
  closed pipe, so they are not changed; other Python versions were not measured. How Windows
  reports a closed pipe to the writer is not verified, and the test is skipped there. Test:
  `test_the_contract_into_a_pipe_that_closes_ends_quietly`.
- **An input name starting with a dash is read as a file.** ffprobe takes its input as a bare
  argument, so `-report` and `-dash.mp4` (given after `--`) were read as options: "You have to
  specify one input file", and for `-report` an `ffprobe-*.log` written into the working
  directory. `runner.guard_input_names()` writes such a name `./name` where the command is built:
  each `-i` value of an ffmpeg command, and the last argument of an ffprobe command when a file
  of that name exists (which tells it from an option such as `-version`). `run()`,
  `run_analysis()`, the frame readers of `_common.alpha` and `_common.probe` and the stream
  checks inside `runner` all pass through it; documents and messages keep the name as given.
  Three places passed such a name on by themselves and are changed too: `default_output()`
  (`./-dash.mp4` gave the default output `-dash_fit.mp4`, which the output guard then refused),
  `verify.py` (its `Path` dropped the `./` before the name reached a step's parser) and
  `report.py` (`--after=-x.mp4`). An explicit output starting with a dash is still refused with
  the `./NAME` hint (`output_looks_like_option`), as decided. Not changed: `verify.py` also drops
  the `./` of a name with a colon (`./co:lon.mp4` is then refused as a URL with the hint to write
  `./`), and a `--font-file` starting with a dash is drawn but its family is not read by
  `fc-scan`. `./name` with a forward slash is a file to ffmpeg on Windows as well (reasoned, not
  run). Test: `test_an_input_name_starting_with_a_dash_is_read_as_a_file`.

## 4.0.0 — a review page for standalone use (#633)

- **It is not one of the tools.** `scripts/_review.py` and `npx ffmpeg-skill review` are the only
  ways in; `contract --json` does not list it and the MCP server does not expose it. A caller that
  owns the review (Velisa) reaches the skill through the contract or the MCP server, so it never
  sees the page and needs no switch to turn it off. Nothing on the machine is searched for
  Velisa: a check for another product's files would break when that product moves them.
- **The page runs nothing.** Re-editing means editing the render project: the page saves the
  edited JSON and shows the `render.py` command and a sentence to give the agent. A page that ran
  ffmpeg would need a local server, and the run would bypass the agent that reports the result.
- **It is one screen built from one document.** `_review.py` measures (ffprobe per source, three
  stills per clip, six stills and a waveform of the output, the dry run's stages) and embeds one
  JSON document with the project, the run's result as given, and each tool's flags from
  `_contract.py --json --static`; `scripts/_review.html` holds the markup, styles and script and
  derives everything it shows from that document. The page measures nothing and recomputes
  nothing: a row is green only where the run's own `ok` is true or `check.py` said PASS.
- **An instruction, not an edit.** Only a clip's in, out and speed change the saved project. A
  tool flag, a caption's text, a marker or a range becomes a line of the instruction with the
  element's number: the agent that runs the tools is the one that knows how a flag maps onto the
  project, and it reports the result.
- **The caption shown after a caption setting is changed is labelled a likeness** and is drawn
  under the picture, not over it: the picture already carries the burned captions of the last run.
- **A file the browser cannot play falls back to the six stills**, and the page says so. No proxy
  is encoded: that would be a second render nobody asked for.
- **A still that ffmpeg could not write says "no still"**, and a measurement the run did not make
  says "not measured": the page shows what was measured, never a placeholder that looks like data.
- **The plan's dry run passes `--overwrite`**: it writes nothing, and without the flag an output
  left by the run being reviewed refused it, so the page said the plan had no stages.
- Code: `scripts/_review.py`, `scripts/_review.html`, `bin/install.js` (`review`). Test:
  `test_the_review_page_shows_the_plan_and_the_result_and_saves_an_edited_project`
  (tests/test_orchestration.py) checks the embedded document and every write guard. The page's own
  script (selection, the instruction, clip edits, playback, the four languages) was checked in
  Chromium at 1440x900 and 1920x1080 with `.claude/skills/review-page-ui/SKILL.md`; CI has no
  browser, so a change to `_review.html` is checked that way before it is pushed.

## After 4.1.0 — one name per meaning, and a guessed name is answered

Decided on 2026-11-20 after an agent building the showcase got about a dozen calls wrong on the
first try. A survey of the 372 tool-specific options showed why: the same thing has several names
(an angle is `--angle`, `--rotate` and `--degrees`), and one name means several things (`--scale`
is pixels on `overlay.py` and a factor on `proxy.py`).

- **The decided names.** An angle is `--angle`. A strength is `--strength`. A text size is
  `--font-size`. A language is `--lang`. A length of time is `--duration`. The shortest pause is
  `--min-silence`. A colour is `--color`, or `--WHAT-color` when a tool has several (`--pad-color`
  for what fills a frame). A size in pixels is `--width`/`--height`; `--scale` is a factor. The
  stream of one input is `--audio-stream`; which input's sound is `--audio`. `--position` takes the
  nine names of `overlay.py` or `X,Y` on every tool.
- **A name two tools share has one type and one list of choices.** A shorter list on one tool is a
  defect to remove, not a variant.
- **Nothing is renamed; the decided name is added.** The tools that hold an older name keep it
  (`OLDER_NAMES`), and the names that already mean two things are listed (`SAME_NAME_TWO_MEANINGS`).
  Both lists may only shrink: a new option that takes an older name, or a shared name that splits,
  fails `test_option_names_do_not_grow_apart`. A tool takes the decided name as a second spelling
  of the option it has and keeps the older one; a stable tool never loses a name. The owner
  allowed this during the freeze on 2026-11-20 (`feature_freeze_spellings` in
  `.github/code-budget.json`): a spelling adds no code and no behaviour, and a guess that runs
  beats a guess that is corrected. The first ten: `straighten --angle` and `--pad-color`,
  `freeze --duration`, `cropdetect --duration`, `verify --duration`, `caption --font-size`,
  `metadata --min-silence`, `stabilize --strength`, `grid --audio` and `--pad-color`. The MCP
  argument names do not change (a caller there reads the schema and does not guess). A stumble
  whose guess became a spelling is marked `named` in `docs/stumbles.jsonl` and replayed: the
  tool must not call it unknown again.
- **A word most models reach for is a spelling too.** The same 126 blind tasks were given to nine
  models, from an 8B open model to the strongest; their calls used 300 distinct option names the
  tools do not have. Where most of them used the same word for an option that exists and means
  exactly that, the word is a second spelling: `silence --padding` (`--margin`) and
  `--min-duration` (`--min-silence`), `loudness --target` (`--lufs`) and `--true-peak` (`--tp`),
  `loop --count` (`--times`), `sphere --fov` (`--h-fov`), `broll --broll` (`--insert`) and
  `--start` (`--at`). Here the tool's own name stays first. A word that would need a new value
  shape (`redact --rect x:y:w:h`), a new behaviour (`proxy --height`, `reverse --start`) or that
  means something else on the tool (`cropdetect --threshold`) is not added: that is a feature, and
  the freeze holds for it. Calls that ran on the first try, before and after the eighteen
  spellings: 33 to 39 of 126 for the strongest model, 22 to 29 for a 26B model, 2 to 6 for an 8B.
- **Until then the answer teaches.** A usage error names, for each `--flag` the tool lacks, the
  options that share a word with it or are a near spelling, the options whose help uses the word,
  and the tools that take a flag of that name (`runner._teach`). A help-text match is reported as
  "mentions", never as "did you mean": a loose match that suggested `--duration` for `--ratio` was
  removed for that reason. Where the meant option's help did not use the other tools' word, the help
  now does (`fit.py --rotate`, `cropdetect.py --seconds`, `grid.py --background`,
  `stabilize.py --shakiness`).
- **A stumble is one line.** `docs/stumbles.jsonl` holds each first-try mistake. A `taught` line is
  replayed by `StumbleLedgerTests`, which reads only what follows `error:` (the usage block lists
  every option, so a name found there teaches nothing). An `open` line is a result that is wrong and
  says nothing; answering it adds a warning to the result, which waits for the freeze.
- **A shortened name of a shared option is refused; a tool's own is kept.** argparse takes any
  unambiguous start of an option name. `freeze.py --time 3` ran as `--timeout 3`. The options every
  tool shares (`runner.SHARED`) are spelled in full, because a guess that lands on one of them
  changes how the run behaves and not what it makes. A tool's own options keep the shortening:
  callers use it (`caption.py --lang`), and removing it everywhere is a break for a major.
- **The ledger is fed by blind guesses.** An agent shown only each tool's name and one line about
  it writes the calls it would try; they are run, and the ones answered with the right option
  become taught lines. The first round was 126 calls: 27 ran.
- Code: `scripts/_common/runner.py` (`_teach`, `add_common`, `apply_common`). Tests: `StumbleLedgerTests`
  (tests/test_contract.py).

## After 4.1.2 — a number outside what its option takes is refused in one place (#645)

- **The help is the range.** A numeric option whose help states `a..b` takes that range and nothing
  else; `apply_common` reads it from the help, so the text an agent reads and the check cannot
  disagree. A help that mentions two numbers some other way writes them as "-40 to -45".
- **A negative needs a help that names one.** `-N`, dB, degrees or stops in the help means a
  negative is a real setting (`audio --gain -3`, `cut --tolerance -1`, `straighten --degrees -2`).
  Elsewhere a negative length, size or count is refused. This looks strict for an option nobody
  thought about; that is the point: say what the negative means in the help and it is taken.
- **Nothing is past a million**, except `audio --length-samples` (an hour at 48 kHz is 172,800,000).
  A million seconds is eleven days and no frame is a million pixels wide. An option that needs a
  tighter ceiling states its range.
- **A value equal to the default is not checked**, so a default outside its own stated range would
  hide; the test reads every stated range against its default instead.
- **Zero is decided by the help too (#749).** On most options 0 is a real setting and is taken. An
  option where it is not states `> 0` (`export --duration`, `--pad-blur`, `--emoji-scale`), read as
  above 0 and at most a million, or a range from 1 (`caption --font-size 1..2000`). fit.py's own
  `--pad-blur` check went with it, so one option is not refused in one tool and read as another
  value in the next.
- Code: `scripts/_common/runner.py` (`apply_common`). Tests:
  `test_a_number_outside_what_its_option_takes_is_refused_on_every_tool` and
  `test_a_zero_an_option_cannot_take_is_refused_before_a_dry_run_749` (tests/test_contract.py);
  the class guard `NumericGuard` (tests/test_guards.py) gives every stated range's edges to every tool.

## After 4.2.1 — one file per `-o` (#562)

- **A name ffmpeg would expand is refused, not guarded.** `.m3u8`, `.m3u` and `.mpd` make the HLS
  and DASH muxers write segments beside the playlist, and a `%03d` in an image name makes image2
  write one file per frame. The output guards see the one path the caller named, so the derived
  files were never checked and `-y` replaced the ones that existed. Enumerating and guarding every
  derived file (the approach of #568) is correct and costs about 120 lines in the runner; no tool
  here is meant to write a playlist or a frame sequence, so the name is refused in
  `_check_output_path` in four. `sequence.py` reads a pattern; nothing writes one.
- **The existing reason is used.** `output_extension_unsupported` already means "this skill writes
  no such file". A reason of its own would be a contract addition, and the freeze holds.
- **What is not refused.** `-update` in the command (`look.py`, `scenes.py`: one image, written as
  named, pattern or not), and a percent in a name whose extension is not an image (`100%.mp4`):
  only image2 expands a pattern.
- **Not covered:** `-f segment`, `-f tee` and `-strftime`. No tool passes them, and a caller cannot
  add raw ffmpeg options.
- Code: `scripts/_common/runner.py` (`_check_output_path`). Test:
  `test_an_output_ffmpeg_would_split_into_files_it_names_is_refused` (tests/test_contract.py).

## After 4.2.2 — the answer is a command, and three options by request

- **`try:` is printed only when it is known.** A usage error ends with the corrected command when
  every mistake on the line has exactly one answer: one option spelt like the flag, one choice near
  the word given (or a common other word for it when that word is a choice: strong is high, light is
  low), a number written with its unit (`-30dB`, `0.8s`, `1080px`). If any mistake has two
  candidates or none, no command is printed: a caller that copies would run a guess as if it were
  the answer. A flag another tool takes, and an option that only shares a word with the flag or
  whose help mentions it, are named in the hint and are not an answer: they mean something else
  and take another value (`speedramp.py --ramp 3:6:0.5` is not `--segment 3:6:0.5`, which
  speedramp refuses). The command corrects the mistakes it names and nothing else, so a value the
  right option refuses is refused under its right name too; the test runs every rule on every tool
  of `tests/sweep.py`'s table with a value the option takes, and each command it prints.
- **A number after an option is joined with `=`.** argparse reads `--threshold -30dB` as two
  options. The corrected form is `--threshold=-30`.
- **Three options were added during the freeze, by name.** `proxy --height`, `redact --rect` and
  `metadata --chapter` are listed in `.github/code-budget.json` (`feature_freeze_named`), and the
  freeze guard lets exactly those through. They are the shapes most of nine models wrote for a
  task the tool already did another way. `redact --x --y --width --height` are no longer required
  one by one, since `--rect` gives all four.
- **Not added:** a range on `reverse.py`. Reversing holds picture and sound to one end; a range
  would be a second code path through that. `cut.py` then `reverse.py` does it, and the usage
  error names `cut.py`.
- Code: `scripts/_common/runner.py` (`_teach`), `scripts/proxy.py`, `scripts/redact.py`,
  `scripts/metadata.py`. Tests: `StumbleLedgerTests` (tests/test_contract.py),
  `test_a_try_line_is_a_command_the_tool_accepts` among them.
