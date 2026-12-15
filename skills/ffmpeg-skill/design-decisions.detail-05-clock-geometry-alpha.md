# Design decisions — detail 05: 3.1.5 — both streams on one clock (#409) … After 3.2.3 — what the output lost from its source is said (#401)

Detail for [docs/design-decisions.md](docs/design-decisions.md). One clock for both streams, square pixels/geometry audit, earlier fixes extended (3.1.7–3.1.8), delivery masters, broadcast legal levels, alpha path, smart cut, and what an output lost.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## 3.1.5 — both streams on one clock (#409)

ffmpeg shifts every stream of an input by one constant, so a filter graph sees a sound that starts
0.3 s after its picture at 0.3. Every item below had rebased a stream to its own first sample
(`PTS-STARTPTS`), or cut each stream on its own grid, and lost that offset while reporting
`verified: true`. Each now does what `cut.py --segments --accurate` does ("Both streams of a segment
shift by one constant", above): both streams cut on the same bounds, shifted by the same constant,
and a late sound padded with silence (`aresample=async=1:first_pts=0`), through the helpers in
`_common/decision.py` (`stream_starts`, `frame_rate`, `grid_at_or_after`, `av_trim`,
`av_clip_length`). Each was measured with a one-frame flash and a 40 ms beep at the same instant.

- **`silence.py` renders through `cut.py`'s re-cut, without its declick fade.** The one-pass
  select/ametadata graph rounded every kept range twice, the picture to whole frames and the sound
  to whole AAC frames, so the errors added up: 150 ms over 21 ranges of a 61 s source, and the
  `--timemap` with them; its `asetpts=N/SR` moved a late sound 280 ms early. `cut.join_from_source`
  is exact on both and handles the late sound, the 32-input limit and the chunking, so the tool
  calls it rather than a second copy. Each kept bound first moves to the nearest frame time (a
  measured bound sits microseconds off a frame, and the re-cut's "first frame at or after" would
  then drop that frame), so a range holds whole frames between its bounds; the old `between()` kept
  both boundary frames, one frame more per range (7.1 s where 7.0 s was kept). The joins sit in the `--margin` the tool keeps, so `DECLICK_S` is 0 for it, as 2.17.2
  decided. `keep`, `kept_duration`, `removed_seconds` and `--edl` report those rendered ranges too,
  an EDL frame time written down to the millisecond so `cut.py --segments` re-cuts the same frame
  (#416 review). Code: `silence.main()`, `silence.rendered_ranges()`. Tests:
  `test_silence_keeps_sync_and_its_time_map_over_many_ranges`,
  `test_silence_keeps_a_late_sound_where_it_was`, `test_silence_reports_and_exports_the_ranges_it_renders`.
- **`decode_pcm_mono` pads a sound that starts late, so its samples are on the file's clock.**
  `sync.py` measured a track 0.3 s late at +2.279 s for +2.000 s, `--replace-audio` placed it 270 ms
  late, and `multicam.py --audio` rebased the chosen camera's sound to its first sample. The decode
  now ends in `aresample=async=1:first_pts=0` for every caller (scenes.py's envelopes and cut.py's
  beat grid included, which were off the same way); `sync.py`'s writes and `multicam.py`'s audio
  chain place the sound on its own file's clock before they delay it. Code:
  `_common/probe.py` `decode_pcm_mono`, `sync.main()`, `multicam.main()`. Test:
  `test_a_late_sound_is_measured_and_placed_on_its_files_clock`.
- **`freeze.py` and `speedramp.py` cut on frame times and shift both streams together.** The head
  starts at the first frame and every boundary is the first frame at or after the asked time; sound
  before the first frame is dropped, as in a join. `freeze` was off by +279 ms (late sound) and
  -100 ms (late picture); `speedramp` by +570 ms at 0.5x, the factor scaling the offset. Code:
  `freeze.main()`, `speedramp.main()`. Tests: `test_freeze_keeps_a_late_sound_and_a_late_picture_in_sync`,
  `test_speedramp_keeps_a_late_sound_in_sync`.
- **`join.py` and `broll.py --audio b|mix` shift the sound by the picture's start.** #338 started
  each clip's picture at 0, and the sound was rebased on its own, so a sound 0.3 s late joined
  279 ms early; `broll` did the same with B's sound. A clip's length (`clip_length`, now
  `av_clip_length`) counts where its sound ends from the first frame, so a late sound that runs past
  the picture is not cut. Code: `join.clip_length()`, `join.main()`, `broll.main()`. Tests:
  `test_join_keeps_a_late_sound_where_it_was`, `test_broll_b_audio_keeps_a_late_sound_in_sync`.
- **`reverse.py` reverses both streams about one end, a frame time.** Each stream was reversed about
  its own end: a sound 0.6 s longer than its picture came out 396 ms off. Both now start at the
  first frame and end at the first frame time at or after the clip's length, the last frame held
  and the sound padded. The end is a frame time because a stream copy's stated video length can
  run past its last frame (7.517 s for frames that end at 7.5), which would leave the picture's end
  a fraction of a frame from the sound's; such a clip gains one held frame. The reversed sound is
  retimed by its samples (`asetpts=N/SR/TB`). Code: `reverse.main()`. Test:
  `test_reverse_turns_both_streams_about_one_end`.
- **`loop.py` repeats through the concat demuxer, not `-stream_loop`.** `-stream_loop` takes a
  repeat's length from its streams' spans, leaving out the last video frame when there is sound, so
  with a late sound each repeat lost a frame and the sound slid (795 of 810 frames, 43-51 ms). A
  concat list naming the file once per repeat places each repeat at the file's duration. The concat
  demuxer counts an MP4's hidden AAC priming into its start (-21 ms) where the MP4 demuxer does not,
  and a frame-rate time base rounded the picture's 21 ms move to 33 ms, so the first frame's place
  on the list's clock is measured (`concat_first_frame`, one ffprobe) and both streams shift by it;
  `min_hard_comp=0.001` fills a late sound's gap at every repeat, however short. Code:
  `loop.main()`. Test: `test_loop_keeps_a_late_sound_in_sync_on_every_repeat`.

## 3.1.5 — square pixels, and the geometry audit (#411)

- **A tool that sizes, crops, places or draws on the picture works on square pixels at the
  display aspect; a tool that only re-encodes keeps the stored size and its SAR.** DV, HDV and
  XDCAM 1440x1080, and DVD store non-square pixels (`sample_aspect_ratio`, which `probe.py` now
  reports). Every scaling tool used to fit the stored size as if its pixels were square and then
  `setsar=1`, so the picture came out squashed, and caption / overlay / graphics drew glyphs the
  player then stretched 1.78x. Of the two consistent answers (normalise, or carry the SAR through
  every graph), normalising is the one a filter graph can keep: `overlay`, `xstack`, `hstack`,
  `concat`, `drawtext` and libass all place in stored pixels, so carrying the SAR would mean
  correcting every coordinate and every font size in every tool. So the picture is scaled to
  square pixels first, keeping its height (1440x1080 at 4:3 is 1920x1080; 720x480 at 8:9 is
  640x480; the width rounds to even), and every size, rectangle and margin is in that frame --
  the frame `look.py` shows and `cropdetect.py` measures, so `crop.py --x/--y/--width/--height`
  and `redact.py` rectangles mean what a reader of the sheet sees. A tool that does not touch
  geometry (`cut`, `color`, `denoise`, `pad`, `freeze`, `export --no-scale`, a stream copy) keeps
  the stored size: the encoder writes the SAR through and the player shows it right. The scale is
  said once in `notes` ("stores non-square pixels (SAR 16:9): its 360x360 picture was scaled to
  640x360 square pixels"). Code: `_common.probe.display_size()`, `square_pixels()`,
  `square_pixels_note()`, used by fit, export, crop, join, broll, multicam, insert, sequence,
  grid, look, scenes --sheet, caption, overlay, graphics, redact, proxy, cropdetect, straighten,
  waveform --image and render's timeline frame. Tests: `GeometryAuditTests` (test_editing.py),
  `GeometryAuditPictureTests.test_text_tools_draw_on_square_pixels`,
  `test_grid_squares_a_non_square_pixel_cell`, `GeometryAuditAnalysisTests.test_look_shows_a_non_square_pixel_source_at_its_display_aspect`,
  `GeometryAuditDeliveryTests`.
- **An EXIF-rotated still is sized as ffmpeg shows it, upright.** FFmpeg 6.1 already reads the
  JPEG Orientation tag into the decoded frame's display matrix and autorotates on decode, but
  `-show_streams` has no rotation for it, so `insert.py` cropped a landscape window out of a
  portrait photo. `probe()` reads the first decoded frame's rotation for a still (an image2 or
  `*_pipe` demuxer: one extra ffprobe of one frame) and reports it as `rotation`, so every tool's
  existing rotation handling applies; the picture itself is left to ffmpeg's autorotate, exactly
  as for a phone video (2.10.7). Code: `_common.probe._still_rotation()`. Test:
  `test_insert_turns_an_exif_rotated_still_upright`.
- **`overlay.py --text` wraps a line wider than the frame, and says so.** drawtext never wraps;
  graphics.py and caption.py break text with the shared phrase wrapper, and overlay now does too,
  between the side margins (an explicit `x,y` position counts from x) at `--font-size`, with
  `slice_overlong`. Text that fits is unchanged; a wrapped run says "wrapped to N lines" in
  `notes`, since the width is the averaged advance table's estimate. graphics.py's `title`,
  `lower-third`, `chapter` and `bug` now go through its `wrapped()` as `sticker`, `hook` and `meme`
  already did, and the lower-third bar widens (up to the margins) to the widest wrapped line.
  Tests: `test_overlay_text_wraps_to_the_frame`, `test_graphics_title_wraps_a_long_title_and_subtitle`,
  `test_graphics_lower_third_wraps_inside_the_margins_and_widens_its_bar`,
  `test_graphics_chapter_chip_wraps_between_the_margins`.
- **A grid label is drawn with a font that covers its own script, and a label wider than its
  cell is shortened from the end with an ellipsis.** The label is right-aligned, so a long one
  used to lose its start off the cell's left edge; the start is the part that tells takes apart.
  `font_used` is the first label's choice; labels that needed different fonts are named in a
  note. Thai is drawn by drawtext here (a filename label on a comparison artefact, not a
  delivery), so its marks are not shaped. Tests: `test_grid_keeps_the_start_of_a_long_label`,
  `test_grid_label_font_covers_its_script`.
- **`freeze.py --at T` holds the frame shown at T** (the first frame whose time is at or after
  T), not the frame before it, so a freeze on a cut holds the new shot. The held frame is a segment
  of its own, cloned (`tpad`) before its `setpts`, as `reverse.py`'s held last frame is: from FFmpeg
  7.0 `setpts` leaves the frame rate unknown and frame durations 0, so a clone after it lands on
  one timestamp and is dropped. The held frame is taken as the first frame after the cut's
  half-frame tolerance (`trim=end_frame=1`), not a one-frame window, so a variable-frame-rate gap
  at the cut still yields one; with no frame at or after T (no `--at`: the clip's end) `--mode
  insert` holds the last frame as `--mode extend` does. Tests:
  `test_freeze_at_holds_the_frame_shown_at_that_time`, `test_freeze_without_at_holds_the_last_frame`,
  `test_freeze_holds_a_frame_on_a_variable_frame_rate_gap`.
- **hh:mm:ss:ff still counts from the file's first frame, not from a start timecode** (the time
  grammar above is unchanged). When a four-part time reads past the end of a source that carries
  a start timecode, the refusal's `hint` says so and names the frame from the file's start that
  the source timecode is. A time in another input than the first (a B-roll's `--from`, an
  overlay layer's `--place` range) is judged against that input's own timecode and length
  (`time_arg(..., source=meta)`). Code: `_common.decision._remember_smpte_hint()`, `emit.die()`.
  Tests: `test_a_smpte_time_past_the_end_of_a_timecoded_source_names_its_start_timecode`,
  `test_the_smpte_hint_names_the_timecode_of_the_input_the_time_is_in`.
- **look.py's contact sheet reads its stamps off the file's own timestamps** (`-copyts
  -start_at_zero`), not pts plus the seek: an input `-ss` resets an MPEG-TS's timestamps
  differently from an MP4's, and the sheet of a TS was stamped one seek late. `scenes.py --sheet`
  picks each scene's first frame by its time, not by start x average fps as a frame number,
  which named another frame on a variable-frame-rate source. `look.py --compare` letterboxes both
  pictures into boxes as tall as the taller one instead of stretching the first to the second's
  size. Tests: `test_contact_sheet_stamps_count_from_the_file_start_on_mpeg_ts`,
  `test_scenes_sheet_picks_each_scene_start_by_time_on_vfr`, `test_compare_keeps_each_pictures_aspect`.
- **broll.py scales an odd-sized A-roll to even up front** (`odd_dimensions_scaled_even`, the
  runner's code): the runner's even-scale retry reaches a `-vf` only, and broll's
  `filter_complex` failed unclassified. Test:
  `test_broll_scales_an_odd_sized_a_roll_to_even_and_records_it`.
- **Wrapping measures width; height is said, not fitted** (#416 review). `overlay.py --text` and
  `graphics.py --template title` wrap to the width and do not shrink the font to the height: a
  block that comes out taller than the frame, or text placed too near an edge to wrap at all, is
  drawn as asked and named in `notes` (the size is the caller's choice; the estimate is the
  averaged advance table's). Tests: `test_overlay_text_says_when_it_still_does_not_fit`,
  `test_graphics_title_says_when_the_wrapped_block_is_taller_than_the_frame`.
- **`straighten.py --fit crop` scales by |cos| + max(W/H, H/W) |sin|** of the displayed frame: the
  window turned back by the angle must fit the scaled frame on both axes; |cos| + |sin| is a
  square's factor and left two corners black on 16:9 (#416 review). The output is the displayed
  frame's own size (to even), with square pixels: the scale is rounded up to even so it still
  covers the window, where `trunc(iw/s/2)*2` after `scale=iw*s` lost 2 px on each axis (audit
  A235). Tests: `test_straighten_crop_fit_covers_all_four_corners_of_a_wide_frame`,
  `test_straighten_crop_writes_the_source_size_with_square_pixels`.
- **`loop.py` has no repeat cap** (#416 review): the concat list costs one ~100-byte line per
  repeat against an output that costs a whole clip per repeat, so any count whose list strains
  memory asks for an encode that fills the disk first; `-stream_loop` had no cap either.

## 3.1.7 — the same mechanisms, where the earlier fixes did not reach (#414)

- **`silence.py --margin` is kept around silences only, not around filler spans.** A filler cut is
  the word plus `--filler-pad`; taking 0.2 s off each side as well turned every word narrower than
  2 x `--margin` inside out (overlapping keep ranges, kept longer than the input, the word still
  there and reported as removed). The margin is applied to each silence before the merge
  (`inside_margin`), and a silence too narrow to hold two margins removes nothing. Code:
  `silence.inside_margin()`, `silence.keep_ranges()`. Tests:
  `test_filler_margin_does_not_swallow_a_short_filler`,
  `test_a_silence_narrower_than_two_margins_removes_nothing`.
- **A transcript is on the file's clock.** The speech engine's 16 kHz WAV (and `--karaoke`'s
  word-energy decode) pads a sound that starts late (`aresample=async=1:first_pts=0`), as
  `decode_pcm_mono` does since #409, so cue and word times count from the file's start. A Whisper
  transcript with no text is `no_speech` for `--filler` as for `caption.py`; one with text and no
  word timings is still a build without them. Code: `asr.engine_wav()`,
  `asr._whisper_heard_nothing()`. Tests: `FakeWhisperCppTests`,
  `test_word_timings_from_silence_are_no_speech_not_a_build_without_them`.
- **An exported timeline counts source positions from each source's start timecode, at its own
  rate.** Project times still count from the file's first frame (the time grammar is unchanged);
  the export adds the source's start timecode, so a conform finds the frames: EDL source
  timecodes are the clip's own frames from its timecode (drop-frame labels, `;`, where the source's
  timecode is drop-frame; the record side stays `FCM: NON-DROP FRAME`), the FCPXML asset `start`
  is that timecode and OTIO's `available_range` starts there. An `out` past a source's end ends
  at it, with a note, because the render's `cut.py` clamps it; an `in` at or past the end is
  refused as `cut.py` refuses it. A chapter `metadata.py` would refuse (at or past the end, or not
  after the one before) is refused, which is what "Neither path accepts a time the other refuses"
  already said. A music bed's own timecode is not read (an audio file rarely carries one). A
  start timecode the source's rate cannot have (frame 29 at 25 fps, a frame drop-frame counting
  skips) is read as none, as `probe()` skips a malformed tag, and the EDL `M2` speed is in the
  clip's own frames per second, the rate its source labels count in. Code: `timeline.build()`,
  `timeline.start_tc_frames()`, `timeline._tc_label()`. Tests:
  `test_the_source_start_timecode_is_carried_into_every_format`,
  `test_a_start_timecode_that_does_not_exist_at_the_source_rate_is_not_read`,
  `test_edl_source_timecodes_are_at_each_clips_own_rate`,
  `test_a_clip_out_past_the_media_end_ends_at_the_media_end`,
  `test_a_chapter_metadata_py_refuses_is_refused_not_dropped`.
- **caption.py rewrites a caller's SRT only when ffmpeg would read it differently.** ffmpeg's SRT
  demuxer requires hours and reads the milliseconds field as an integer (`,5` is 5 ms), where
  `parse_srt()` accepts `mm:ss,ms` and reads `,5` as 500 ms. A file whose every timing line is
  `hh:mm:ss[,.]mmm` reads the same to both and is still given to ffmpeg as it is (no side file for
  a BOM, CRLF or a period separator); any other goes as the `_adjusted.srt` copy the tool writes
  (an extra `--mode mux` track as `_trackN.srt`). Always writing the copy would add a side file to
  every run for files both readers agree on. A timing line written in digits other than 0-9 is
  not rewritten but refused (#765, the section "After 4.20.1" below). Code:
  `caption.srt_timings_shared_grammar()`. Test: `test_caption_hands_ffmpeg_the_cues_it_read`.
- **`--mode mux` keeps every existing subtitle track, converted where the container needs it.**
  The rule is export.py's (#380), now `_common.runner.subtitle_codec_for()`, plus WebVTT for
  `.webm`; an EIA-608 track converts as text does (kept as it is in `.mov`, which holds c608). A track no conversion fits (a bitmap track in MPEG-4 or WebM) and a WebM mux of a
  picture or sound WebM cannot hold are refused up front as `kind: input`; a mux never drops a
  track the caller did not ask to drop. Test:
  `test_caption_mux_converts_an_existing_track_for_the_container`.
- **An explicit `--font` on Windows is looked up in the family table first**
  (`WINDOWS_FONTS` and `WINDOWS_LATIN_FONTS`), then by file-name prefix: Windows installs most
  families under file names that do not start with the family's name. Code:
  `fonts.windows_family_files()`. Test: `WindowsFamilyResolutionTests`.

## 3.1.8 — earlier fixes, where they had not reached (#415)

- **A file a child tool of this run wrote is this run's own.** render.py's export stage is a child
  process, so the delivery it wrote was not in render's `STATE.written`, and the chapters stage's
  `place_output()` over it was refused as `output_exists`, after a dry run that said completed (the
  test helper adds `--overwrite` to every render.py call, which hid it). render.py now records each
  stage's output (`remember_written()`), as run() records its own ffmpeg outputs. Code:
  `render.sh()`, `_common.runner.remember_written()`. Test:
  `Issue415Tests.test_render_export_then_chapters_delivers_on_a_fresh_path_without_overwrite`.
- **metadata.py writes an MPEG-4 file faststart.** #279 left the stream copy without `+faststart`
  on the reasoning that adding it would move the moov atom. That does not hold: a stream copy into
  the MPEG-4 family writes the index after the media unless told otherwise, so the copy moved the
  index of a faststart input (render's export, then its chapters stage) to the end. Now every MP4
  write is faststart. Code: `metadata.main()`. Test: `Issue415Tests.test_metadata_writes_a_faststart_mp4`.
- **A `.webm` source's default output name is `.mp4`.** The re-encoding tools write x264/x265/AV1
  video and AAC sound, which WebM does not take, so `clip_loudnorm.webm` failed in the muxer after a
  dry run that said completed. Of the two consistent answers (an `.mp4` default, or VP9/Opus encodes
  for a WebM target), the default name is one line in `default_output()` and changes no encoder. A
  caller who names `-o x.webm` got the muxer's refusal, which came only after the encode had
  started, as `kind: ffmpeg` with "Nothing was written into output file", and a dry run said
  completed (#488: every re-encoding tool, swept). Since #488 such a command is refused before
  anything runs, dry runs included (`kind: input`, reason `output_container_codecs`, the encoders
  named in `details`), by the one check every ffmpeg command passes (`runner._check_container_codecs`);
  the encoders are still not switched to VP9/Opus for a WebM name. A stream copy is still left to
  the muxer, since what it copies is not in the command. The same check refuses an `.mxf` output of
  the tools' libx264/AAC encode (#736): MXF takes PCM sound only ("not supported by the bitstream
  filter 'pcm_rechunk'"), and with PCM the write succeeds but stores the default line's B-frame
  H.264 without its reorder (ffprobe reads the frame pts as `0,3,2,4,1,...`, a decode of a 38-frame
  file warns of non monotonic dts and gives 37 frames; #754 corrected the wording, which said the
  muxer rejected the dts), so the encoders are not switched to PCM for an `.mxf` name (nothing
  here writes MPEG-2 or DNxHD); the hint names `.mov` (`--codec prores`) and `.mkv`. A stream copy
  (`cut.py` without `--accurate`, `metadata.py`) still writes MXF. Not done, and the way to do it
  if MXF from a re-encode is wanted: one entry in the container table that encodes PCM at 48 kHz,
  passes `-bf 0` to libx264 and refuses HEVC/AV1 and the frame rates MXF does not list, with a test
  that reads the file back and checks the frame count and monotonic pts, not only the codec.
  The same check refuses an `.avi`, `.wmv` or `.asf` output of the H.264/HEVC encoders (#754):
  those containers store no presentation time, so the B-frame line reads back with none (ffprobe's
  pts is N/A for every frame). The write succeeds and a straight decode gives every frame in order,
  but a reader that seeks gets nothing: `ffmpeg -ss 0` of a 320x240 clip decodes no picture from
  the AVI and the ASF alike (from a 160x90 ASF it decodes all of them; an AVI's HEVC decodes none
  even without a seek, ProRes in ASF none either). That is what the decode step of `cut --accurate`
  and `export` reported as undecodable: not a false negative, a file a seeking reader cannot play;
  the other tools' AVIs had the same video and said verified: true (`cut`, `loop` and `loudness`
  false for other steps), because their checks do not decode after a seek. A stream copy
  of B-frame video from another container is refused there too (`loudness.py` copied an MP4's
  H.264 into `.avi`, whose header then gave the sound 3.093 s for 3.0), by its `has_b_frames`;
  a copy from the same container keeps what it had. `-bf 0` for an AVI name would make the
  encode right, as for MXF above, and is not done for the same reason: the encoder line is not
  switched by the output's name. FLV keeps its pts, but a seek to the start of the same B-frame
  line fails there too; it is refused by the same table since #762 (After 4.18.0, below).
  An `.avi`/`.wmv` source keeps its extension in a default output name (`NO_DEFAULT_ENCODE_EXT`
  holds `.webm` only), so a re-encode of one with no `-o` is refused with the hint rather than
  renamed: a stream copy of WMV video into an `.mp4` default would fail in the muxer instead.
  An `.mpg`/`.mpeg` output of the tools' AAC line is refused by the same table (#754's sweep): the
  MPEG-PS muxer takes MP1/MP2/MP3, AC-3, DTS and DVD PCM sound only ("Unsupported audio codec"),
  so every re-encoding tool failed `kind: ffmpeg` after the encode started and a dry run said
  completed. A stream copy of AAC into it is left to the muxer, as for the others. metadata.py and `export.py --preset
  copy`, stream copies, keep the source's extension. Code: `_common.decision.default_output()`, `NO_DEFAULT_ENCODE_EXT`,
  `_common.runner._CONTAINER_ENCODERS`, `_copies_reordered_video()`. Tests:
  `Issue415Tests.test_a_webm_source_gets_an_mp4_default_output_that_the_run_writes`,
  `test_a_webm_output_of_an_h264_encode_is_refused_before_ffmpeg_runs`,
  `test_an_avi_or_asf_output_of_b_frame_video_is_refused_before_ffmpeg_runs`.
- **`waveform.py --title/--srt/--text --dry-run` says its text sizes are placeholders.** The title
  and captions are drawn by graphics.py and caption.py on the visualisation render, which a dry run
  does not write, so their planned font size and motion offset are 0 (the real run's are measured
  from the WxH render). A note says so; a plan does not invent the numbers. Code: `waveform.main()`.
  Test: `Issue415Tests.test_waveform_title_dry_run_says_its_planned_sizes_are_placeholders`.
- **batch.py: an item's intermediates live in a directory of its own and go with it.** The step
  files were `<work>/<stem>_step<i>.<ext>` and never removed, so `clip.mp4` and `clip.mov` in one
  serial batch refused each other's, and any later run that processed an item again was refused on
  the file an earlier run left. Each item now gets a new directory under the work directory
  (`<index>-<random>`, holding `step<i>.<ext>`; serial and `--jobs` alike; 1.17's flat serial layout is gone),
  removed with its contents when the item ends however it ends. Code: `batch.main()`
  `item_work()`/`run_item()`. Tests: `Issue415Tests.test_batch_items_own_their_intermediates`,
  `Issue415Tests.test_batch_a_stem_near_the_name_limit_still_runs` (no stem in either name, so a
  stem whose input and output names fit in 255 bytes fits here too).
- **batch.py: a step without `{out}` passes its input on, and the last file written is
  delivered.** A recipe ending in `check.py` marked the item `ok` with an output nothing wrote; its
  cache entry then missed (`output_missing`) on every run. A step that names no `{out}` writes
  nothing, so the next step reads what it read, and when the last step writes nothing the last
  written file is moved to the item's output (under the same `--overwrite` rule). A recipe in which
  no step names `{out}` (a QC pass: `check.py` or `probe.py` over a folder) is a legitimate batch
  that writes nothing: its rows carry `written: false` (`output` stays the final-path string: a
  `--json` key never changes type within a major), a note says so, `ok` follows the steps' exit
  codes, its cache entries claim no file (so a rerun is served, not missed as `output_missing`),
  and the final-name collision check does not apply. The delivered intermediate keeps its own
  extension (`.mp4` for a video source) unless the recipe sets `ext`: a `.webm` source's `fit.py`
  step writes MP4, which named `clip_out.webm` would be mislabelled. The move into place holds the
  output lock every tool's write holds, and a move across filesystems copies beside the final path
  and renames, so a failed copy never truncates the file it replaces. A `--dry-run` refuses an
  existing final path there as the real run would, and `check.py --dry-run` on a file an earlier
  dry-run step would write grades nothing (`checks: []`, a note) instead of dividing by its 0 height. Code: `batch.step_writes()`,
  `batch.writes_nothing()`, `batch.deliver()`, `batch.cached_output_changed()`. Tests:
  `Issue415Tests.test_batch_delivers_the_last_written_file_when_the_last_step_writes_none`,
  `Issue415Tests.test_batch_a_recipe_that_writes_nothing_reports_no_output`,
  `Issue415Tests.test_batch_a_delivered_intermediate_keeps_its_container_extension`,
  `Issue415Tests.test_batch_delivery_holds_the_output_lock`,
  `Issue415Tests.test_batch_delivery_across_filesystems_never_truncates_the_output`,
  `Issue415Tests.test_batch_dry_run_refuses_an_existing_output_a_read_only_last_step_would_deliver_to`.
- **batch.py's final-name collision check ignores case.** `Clip_out.mp4` and `clip_out.mp4` are
  one file on macOS's and Windows' default filesystems; the check refuses them on every platform,
  so a recipe that works on Linux does not overwrite an item on a Mac. Test:
  `Issue415Tests.test_batch_final_names_that_differ_only_in_case_collide`.
- **No fallback retries after a classified ffmpeg failure.** #389 stopped
  `run_keeping_subtitles()` from encoding again after a full disk, a missing encoder or filter or an
  unreadable input; export's own subtitle/data ladder, `color.py --retag`'s copy-then-re-encode
  (and its keep-then-drop re-encode), `cut.py`'s copy-then-re-encode and copy-concat-then-re-cut and
  `sync.py`'s copy paths still did, blaming the subtitles or the copy. They now stop with the first
  attempt's error (`fail_if_classified()`). Code: `_common.runner.fail_if_classified()`. Test:
  `Issue415Tests.test_a_classified_failure_is_not_retried_by_a_copy_or_stream_fallback`.
- **A stop after the deliverable is written says the file is kept, and keeps the child's exit
  code.** export.py `--normalize` and render.py's chapters and check stages run on a delivery
  already on disk; a timeout or Ctrl-C there said "nothing was written" while the file stayed (and
  a retry was refused as `output_exists`). The message now names the file, says it is kept without
  the step that was stopped, and the document carries it as `output`; the file is kept rather than
  removed because with `--overwrite` it has already replaced the caller's. export.py's
  `--normalize` failure exits with the loudness child's code (124, 130/143), as render.py and
  waveform.py already did. export.py counts its file delivered as soon as it is written, so a stop
  in the reads after the write (the output probe, the loudness measurement) says the same. render.py
  passes a stopped child's code on from an executed plan and from a pack destination too (the pack
  is then `kind: timeout`, not `verification`), and an export stage stopped in `--normalize` hands
  the delivery it kept to render's `output`. A child killed by a signal (returncode -9) is passed
  on as 128 + the signal (137), not as a wrapped 247 (`child_exit_code()`). Code: `_common.runner.mark_delivered()`, `kept_clause()`,
  `export.main()`, `render.sh()`/`main()`/`execute_plan()`/`render_pack()`. Tests:
  `Issue415Tests.test_export_normalize_timeout_keeps_its_exit_code_and_says_the_export_is_kept`,
  `Issue415Tests.test_export_a_stopped_read_after_the_write_says_the_export_is_kept`,
  `Issue415Tests.test_render_passes_a_stopped_childs_exit_code_and_kept_output_on`,
  `Issue415Tests.test_a_child_killed_by_a_signal_passes_on_128_plus_the_signal`,
  `Issue415Tests.test_a_stopped_run_names_the_deliverable_it_keeps`.
- **An ffprobe call is limited to `min(120 s, --timeout)`.** `_limit_for()` gave every probe through
  `run()` a fixed 120 s whatever `--timeout` said (the encoder-list read already took the lower
  one), and the version reads 120 s too; with `--timeout 2` a hung ffprobe held the tool for two
  minutes. `--timeout 0` leaves the probes through `run()` unlimited, as before; the version,
  stream-list and encoder/filter-list reads outside it keep 120 s (`_probe_limit()`). A probe that reaches
  its own 120 s ceiling no longer advises raising `--timeout`, which cannot raise it. Code:
  `_common.runner._limit_for()`, `_probe_limit()`, `_timed_out()`. Test:
  `Issue415Tests.test_ffprobe_through_run_is_bounded_by_a_lower_timeout`.

## After 3.1.8 — delivery masters (#417–#423, review of #430)

- **The alpha presets stay on the CPU under `--hw`.** VideoToolbox's ProRes line is 422 HQ: moved
  there, `prores4444`/`prores4444xq` wrote an opaque file and the `codec` step was skipped as "a
  VideoToolbox line". They keep `prores_ks` and a note says `--hw` did not move them; `key-fill`
  (one ffmpeg run writing both files) does the same. Code: `export.main()`, `export._key_fill()`.
  Test: `HwEverywhereTests.test_export_alpha_presets_stay_on_prores_ks_under_hw_and_a_dry_run_decodes_nothing`.
- **Alpha is compared over every frame, not the first.** A graphic that opens fully opaque read 255
  in the source and in a file that lost its alpha, so the check passed either way. The source and
  the written file are each decoded once to a 64x36 copy and compared frame by frame, each within
  2 of 255 (an aggregate let a loss in a few frames through: one of 200 frames turned opaque moves
  the mean by ~1). Where the frame counts differ (a variable-rate source conformed to a constant
  rate), indices do not pair, so the mean and the most transparent frame are compared and
  `comparison.paired` is false. A dry run decodes nothing: it decides from the pixel format and a VP9
  stream's `alpha_mode` tag. A VP9 source is decoded with libvpx-vp9 (the native decoder drops the
  alpha layer). Code: `export.alpha_stats()`, `vp9_decoder_args()`, `vp9_alpha_tagged()`. Tests:
  `test_export_alpha_review_430`, the test above.
- **`key-fill` writes the picture and the sound only, and reports the rest.** A fill and a key go to
  a switcher's keyer as a pair; a subtitle or data track has no place there, so the source's are
  listed in `non_av_streams.dropped` with `reason: key_fill` (as a GIF's are) rather than mapped.
  Both files are guarded as outputs (the fill is not ffmpeg's last argument, which `run()` guards)
  and the fill is written through a temp file, moved into place only after the encode succeeds
  (a failed encode leaves no partial fill, new or replaced). Code: `export._key_fill()`. Tests:
  `test_export_key_fill_review_430`, `test_export_key_fill_failure_removes_only_a_fill_it_created`.
- **A `--plan` path may not be any file a planned command writes**, not only `output`: `loudness.py
  --versions` has no single output, and a plan over a version file was refused as an existing output
  when it was executed. Code: `_common.emit.write_plan()`, `_planned_outputs()`. Test:
  `test_loudness_versions_writes_one_measured_file_per_target`.

## After 3.2.1 — broadcast legal levels, measured

- **The out-of-range share is counted, not estimated from a histogram.** `check.py --levels` sends
  each plane through `lutyuv` as a mask (an out-of-range code becomes the depth's top code, every
  other code 0) and reads the mask's mean with `signalstats`: that mean over the top code is the
  plane's out-of-range share in that frame, exact to the sample. signalstats' own BRNG is reported
  beside it (`brng_pct`) but does not decide the row: its limits are fixed at the nominal range, it
  counts pixels with any component out (luma and chroma cannot be told apart), and it cannot take
  EBU R 103's wider tolerance. The mask's value is a literal, not lutyuv's `maxval` (235 for limited-
  range luma, 240 for chroma), which would scale every share down. Code: `_common.probe.measure_signal_range()`.
  Test: `test_check_levels_counts_out_of_range_samples_exactly`.
- **Each standard is stated in percent of the nominal swing; the codes follow from the bit depth.**
  `bt709` is 0..100 % luma and the nominal chroma swing (16-235 / 16-240 at 8 bits, 64-940 / 64-960
  at 10). `ebu-r103` is the R 103 tolerance, luma -1 %..103 % (14-241 at 8 bits, 56-966 at 10), and
  chroma as far as an RGB triple inside R 103's -5 %..105 % can reach (|C| <= 0.55 of the span, 5-251).
  A limit between two codes rounds inward. This counts Y'CbCr codes: an RGB gamut error made of
  legal Y'CbCr codes is not counted, and the reference says so. Code: `_common.probe.LEGAL_RANGES`,
  `legal_limits()`. Test: `test_check_levels_scales_the_limits_with_the_bit_depth`.
- **The row judges the worst frame, not the clip average.** One frame with a clipped sky is a QC
  failure even in an hour that is otherwise legal, so the row FAILs when any frame has more than
  `--levels-tolerance` (1 %) of its luma or of its chroma samples out; the allowance is room for a
  filter's overshoot at a sharp edge. The clip share, the per-window shares and the worst frame's
  time are all in `levels`. It is a `format` row (the fix is mechanical: `color.py --legalize`), so
  it FAILs without a named platform too: the caller asked for it. Code: `check.levels_row()`.
- **An RGB or grey picture is not measured, and a full-range file is measured with a note.** Neither
  has the limited-range Y'CbCr codes a broadcast file carries; converting one here would measure the
  conversion. Test: `test_check_levels_is_opt_in_and_skips_a_picture_with_no_luma`.
- **The limits follow the depth of the planes, and a partial measurement is no measurement.** The
  depth comes from ffmpeg's pixel-format table (`component_depth()`), not from the format's name:
  `nv12` is 8-bit (its 12 is bits per pixel), and read as 12-bit every legal sample counted out. A
  run that exits non-zero, or whose two passes counted different frames, returns nothing and the
  row says `could not measure`: the frames read before a failure are not the file. Tests:
  `test_check_levels_reads_the_depth_of_the_planes_not_of_the_name`,
  `test_check_levels_is_not_measured_when_the_decode_fails_part_way` (#432 review).
- **`color.py --legalize` clamps after the 4:2:0 conversion, and measures instead of promising.** The
  clamp is the last filter before the encoder, on the 8-bit 4:2:0 picture it encodes: a clamp
  ahead of the subsampling lets the chroma filter's overshoot put samples back out. A lossy encoder
  can still move a decoded sample a code or more past a hard-clamped edge (the test pattern at CRF
  18 kept 4 % of one frame's luma out), so the written file is measured with the same counter: the
  `legal_levels` step holds it to the same 1 % per frame and `legalize_residual` reports any
  residue. Encoded losslessly (`--quality 0`) the residue is zero. `--codec` other than h264 is
  refused because the encoder line would convert the clamped picture again (10-bit, 4:2:2), and
  `--retag` / `--strip-dovi` because they copy the stream. A full-range source (tagged `pc`, or
  yuvj420p) is scaled to limited range (`scale=out_range=tv`) ahead of the 4:2:0 conversion, so its
  blacks and whites move into the limits instead of being cut at them; a limited-range source's
  chain is unchanged (#432 review; test
  `test_color_legalize_converts_a_full_range_picture_before_the_clamp`). Code: `color.legal_clamp()`,
  `color.legalize_report()`. Test:
  `test_color_legalize_clamps_after_the_420_conversion_and_measures_the_file`.
- **`--legalize` with `--keep-alpha` is refused; with `--drop-alpha` it runs.** The clamp and its
  measurement are defined on the 8-bit 4:2:0 picture the H.264 line encodes. An alpha line grades
  at 4:4:4 and every `--alpha-codec` converts the clamped picture again (ProRes 4444 to 10-bit,
  qtrle/PNG to RGB, VP9 to yuva420p), which is the reason `--codec` other than h264 is refused, so
  the combination is refused the same way (`kind: input`, before ffmpeg runs). An alpha master is an
  editing master, not the broadcast delivery: legalize the opaque delivery (`--drop-alpha`), or
  measure the master with `check.py --levels`. Code: `color.main()`. Test:
  `test_color_legalize_with_an_alpha_line_is_refused_and_runs_on_the_opaque_line` (#432 with #433).

## After 3.2.2 — the alpha path beyond export (#433)

Context: `export.py`'s alpha presets kept and checked an alpha channel, but every tool that grades
or composites wrote opaque H.264 and still said `verified: true` on a ProRes 4444 source whose alpha
it had dropped, and nothing could make a transparent canvas to draw one graphic on. Decisions:

- **An alpha line is asked for, never inferred.** `--keep-alpha` (`color.py --correct/--lut`,
  `graphics.py`, `overlay.py`) and `background.py --transparent` write ProRes 4444 by default
  (`--alpha-codec qtrle|png|vp9`); without the flag the tools write the same H.264 line as before.
  Switching an alpha source to ProRes on its own would change the codec, container and size of an
  existing call's output, which is not an additive change. A container that cannot hold the line
  (`.mp4` for ProRes, `.mov` for VP9) is refused before anything runs. Code: `_common/alpha.py`
  `check_alpha_args()`. Test: `test_color_on_an_alpha_source_without_keep_alpha_is_not_verified`.
- **A lost alpha fails verification instead of passing.** The one change to a call without the new
  flags: on a source that stores an alpha plane and uses it (a frame below opaque), a re-encode that
  writes no alpha adds an `alpha` step with `ok: false` (`reason: alpha_dropped`, `attribution:
  artifact`) and an `alpha_dropped` warning, so `verified` is false. The run still completes and
  writes its file; `--drop-alpha` records that an opaque output was wanted and adds no failing step.
  An opaque source is not decoded for this and reports exactly as before (the check needs the pixel
  format, or a VP9 stream's `alpha_mode` tag, to show an alpha plane first). Code: `alpha.report()`,
  `alpha.lost_step()`. Test: as above.
- **The alpha line keeps the source's colour tags, as `--codec prores` does.** An alpha master is an
  editing master: it converts no matrix and draws no BT.709 label, so `decision.keeps_source_tags()`
  is true for both. A grade's RGB legs (and an RGB layer's conversion) leave the frames untagged
  (6.1) or relabelled (7.1+), so the source's tags are put back on the frames with `setparams` at
  the end of the chain and named on the stream; with the frames already carrying them, 7.1+'s
  output-option negotiation has nothing to convert. Code: `decision.keeps_source_tags()`,
  `alpha.finish_chain()`, `alpha.tag_args()`. Test:
  `test_color_keep_alpha_grades_a_prores_4444_clip_and_keeps_its_alpha`.
- **An RGB source that is neither HDR nor BT.2020 is converted to BT.709 on a YUV alpha line and tagged so (#496).** "It converts
  no matrix" above holds for a YUV source, which has one to keep. An SDR RGB source (qtrle, PNG in
  `.mov`/`.mkv`; one that probes HDR or BT.2020 is not converted to BT.709: FFmpeg's own conversion makes its YUV, as before) has none, and ProRes 4444 and VP9 store YUV, so one conversion is made whatever
  the tool does. Left to FFmpeg it was BT.601, with no tag on 6.1: a 1280x720 master read as
  BT.709 showed 30C050 as 26AB4D, from `color.py --correct`, `graphics.py` and `overlay.py` alike
  (`--lut` wrote BT.709 samples with no tag). The conversion is now BT.709, RGB layers are
  converted to match, and the line is tagged BT.709 (matrix always; primaries and transfer the
  source's own when it has them), as the H.264 line treats an RGB source. `color.py` makes it in
  the grade's own way out of RGB, not in a conversion in front of it, so the grade of an RGB source
  is the same on every `--alpha-codec`. A qtrle/PNG line keeps the RGB (through the 4:4:4 YUV the
  tools work in, both ways with one matrix). An untagged YUV source is unchanged on every line: its
  samples are kept, and an RGB line reads them as FFmpeg's default, BT.601. Code:
  `alpha.rgb_to_bt709_line()`, `alpha.source_format()`, `color.py working_matrix()`. Test:
  `test_an_alpha_line_shows_the_colour_of_its_source`.
- **A conversion the alpha line makes names its matrix where FFmpeg 6.1 would not read the tag
  (#496's siblings).** Three more places took BT.601 on a BT.709-tagged source. `color.py` to a
  qtrle/PNG line: FFmpeg puts the conversion to RGB in front of `alphamerge`, ahead of
  `finish_chain()`'s label, so the graded YUV is labelled at the end of the colour branch too
  (`alpha.matrix_label()`; 30C050 came out 3CD753). `--alpha-mode premultiplied` on a ProRes
  4444/VP9 line: the way to RGB and back around `premultiply` name the line's matrix (opaque
  30C050 came out 3CD753 from `color.py`, 25AC4E from `overlay.py`). An RGB `overlay.py --video`
  layer with `--keep-alpha`: `matrix_chain()` converts nothing on an alpha line, so the layer
  became YUV by the default (pure red read FF1800); on a BT.709 line it is converted to BT.709,
  as an `--image` layer already was. With `--chromakey` the layer is keyed as BT.601 YUV first
  (the filter computes its key in BT.601 whatever the frames say) and converted after the key. Test: as above.
- **An RGB source's `gbr` colour space is not carried over (#454).** It says the stored samples are
  RGB, which is the pixel format's to say: the PNG line tags itself `gbr`, and on a YUV line
  (ProRes 4444, VP9) the label would call YUV samples RGB. So the output of a PNG-in-`.mov` source is
  tagged like that of an untagged qtrle source of the same pixels, and graded the same. Every probed
  tag passed back to FFmpeg goes through `_common/color.carried_tag()`, because the output options
  parse an older table than the one ffprobe prints: `-colorspace` refuses `gbr`, `-color_trc`
  refuses `bt470m`/`bt470bg` (it says `gamma22`/`gamma28`); setparams takes ffprobe's names. Tests:
  `test_color_keep_alpha_grades_an_rgb_source_tagged_gbr`,
  `test_every_probed_colour_tag_is_spelled_the_way_its_destination_takes_it`.
- **`color.py` never grades the alpha.** The alpha is split off the source and merged back
  (`alphamerge`) after the grade, which runs at 4:4:4 (8-bit: the grade filters' own depth). The
  merge is onto that 8-bit picture, so the alpha is written with 8 bits of precision whatever the
  output line stores: an 8-bit alpha (qtrle, PNG) comes back unchanged, while a 10- or 12-bit one
  (ProRes 4444) loses its low bits (#463 A155, measured on FFmpeg 6.1.1: a ProRes 4444 source of
  alpha 513 of 1023, decoded `yuva444p12le`, was written as 514 to 519 of 1023, two 8-bit steps
  dithered). The written alpha is compared with the source's frame by frame (tolerance 2 of 255),
  exactly as export's alpha presets are. Code: `color.main()`. Test: as above.
- **`color.py --source-alpha-mode premultiplied` grades the straight colour of a premultiplied
  source (#453, the owner's request, added during the feature freeze).** `--keep-alpha` grades the
  colour planes as stored, so on a source whose colour is already multiplied by its alpha a lift or
  a gamma moved a partly transparent edge differently from the opaque pixel next to it (a LUT or
  `--correct --gamma` came out up to 146 codes apart under alpha 128 and 64; a pure gain, which
  scales both, hid it). Alpha is not guessed from the file: the caller says it, and the default,
  `straight`, is the command it always was. `premultiplied` puts `format=gbrapf32le,
  unpremultiply=inplace=1` (in float RGB, with the source's matrix named on both legs as
  `finish_chain()` does for its premultiply; alpha 0 stays 0) in front of the grade, and writes the
  colour premultiplied again through `finish_chain()`'s existing RGB premultiply, so `alpha_mode`
  is `premultiplied` unless `--alpha-mode straight` asks for a straight master. That premultiply
  now runs in 16-bit instead of 8-bit RGB for every tool that has `--alpha-mode premultiplied`: at
  8 bits a 10-bit ProRes colour under alpha 128 was off by 1.5 codes once divided by its alpha
  again. The result and the `alpha` step carry `source_alpha_mode`, so a caller can see which
  reading the grade took; the alpha plane is not touched in either mode. The flag without
  `--keep-alpha` is refused (`source_alpha_mode_needs_keep_alpha`): without the flag the alpha is
  dropped or lost, and there is no colour to divide. Not done: dropping the alpha ahead of
  `--to-sdr`'s zscale chain. FFmpeg 6.1's zscale passes a `yuva444p12le` HDR source through
  unchanged and the written H.264 is opaque anyway (`alpha_dropped`); a plane-dropping `format=`
  needs a map from every alpha pixel format to its opaque one, and no build that treats the plane
  differently was at hand to show it is needed. Bounds measured on 6.1.1 (a 30C050 fill under alpha
  255/128/64/0, premultiplied, graded with `--correct --gamma 1.6` and a LUT): ProRes 4444's
  re-straightened colour is within 0.9 codes of the opaque band's at alpha 128 and 1.7 at 64; qtrle,
  whose grade goes through an 8-bit 4:4:4 working picture, within 1.7 and 2.9, so the test holds
  it to 3.5. The ProRes 4444 leg that keeps the mask at 16 bits converted the graded YUV to RGB
  with `format=gbrp16le`'s swscale default, BT.601, so on a BT.709-tagged master the whole
  premultiplied run was written by that matrix while the stream stayed tagged BT.709: an opaque
  pixel was 181,129,75 where the straight run wrote 177,126,77 (the reporter's LUT, #740). The
  leg now names the matrix its samples are in (`alpha.wide_merge_leg`, the source's, or the
  BT.709 an RGB source's YUV line is, #496); an untagged source keeps swscale's default. Code:
  `alpha.unpremultiply_leg()`, `alpha.wide_merge_leg()`, `color.main()`. Test:
  `test_color_source_alpha_mode_premultiplied_grades_the_straight_colour_453`,
  `test_color_source_alpha_mode_premultiplied_on_a_tagged_master_matches_straight_740`.
- **Compositing is checked against a floor, not an equality.** A layer drawn on the picture adds
  coverage, so the written alpha cannot equal the source's: `graphics.py`/`overlay.py` pass when the
  stream stores an alpha plane, no frame's alpha is below the source's, and the output did not turn
  opaque in every frame the source was transparent in (what a dropped alpha reads as). A layer that
  covers the whole frame for the whole clip fails `opaque_everywhere`: there is no alpha left to
  keep, and the step says so rather than guessing that was intended. Boxes are composited as layers
  (`overlay` blends the alpha; `drawbox` leaves it as it was), libass gets `alpha=1`. Code:
  `alpha.kept_step()`. Test: `test_graphics_and_overlay_render_on_a_transparent_canvas`.
- **An `overlay.py --video` layer with alpha keeps it**, with or without `--keep-alpha`: a VP9 layer
  is decoded with libvpx-vp9 (FFmpeg's own VP9 decoder drops the alpha layer), and an RGB layer
  (qtrle, PNG in .mov) is converted to BT.709 YUV in `yuva444p`, not `yuv444p`. Both covered the
  picture as an opaque rectangle. This changes the picture of an existing call, and only where the
  old one was wrong. Code: `overlay.main()`, `alpha.decoder_args_for()`. Test:
  `test_overlay_keeps_a_video_layers_alpha`.
- **What cannot be read is not taken as opaque.** A source that stores an alpha plane (or a
  palette, which can hold transparency the pixel format does not show) and whose alpha cannot be
  measured counts as using it, so an output without alpha fails; a VP9 source or layer with alpha
  on a build with no libvpx-vp9 decoder is refused (`decoder_missing`, read from `ffmpeg -decoders`,
  not the encoder list) rather than composited opaque. A decoder list that cannot be read is
  unknown, not missing, as for filters: libvpx-vp9 is still asked for and ffmpeg says whether it
  exists. `export.py`'s alpha presets take the same guard before they measure the source: with
  only FFmpeg's own decoder a VP9 alpha source and its written line both read opaque, and the step
  passed with the transparency gone. `doctor` reports `decoder:libvpx-vp9` from the same list
  (`test_doctor_resolves_the_declared_decoder_capability`). The measurement is read frame by frame from
  the pipe (an hour at 30 fps was ~250 MB held at once). A planned input a dry run cannot probe yet
  is not refused as opaque (its window is given: a clip of unknown length has no end to default
  `--end` to). `color.py --retag`'s fallback re-encode gets the same `alpha` step. Code:
  `alpha.source_alpha()`, `alpha.frame_means()`. Test:
  `test_alpha_checks_do_not_pass_what_they_could_not_read`.
- **On a BT.709-tagged alpha line, RGB layers are converted to BT.709.** The line keeps the source's
  tags, and FFmpeg 6.1 turns an RGB logo or box into YUV with BT.601, so saturated colours shifted
  under the kept tag. The YUV line of an RGB source that is neither HDR nor BT.2020 is BT.709 as well (#496) and converts its layers the
  same way. Drawn text colours (drawtext, libass) are not converted on an alpha line.
  Code: `decision.rgb_chain_to_bt709()`. Test: `test_graphics_and_overlay_render_on_a_transparent_canvas`.
- **`--alpha-mode` describes the written colour, as in `export.py`.** Sources are taken as straight;
  `premultiplied` multiplies the written colour by the alpha at the end of the graph.

## After 3.2.1 — a smart cut that re-encodes only the partial GOPs

- **Only H.264 that libx264 here can reproduce is cut smart; everything else falls back, saying why.**
  A re-encoded part and the copied GOPs are decoded as one stream, so the part has to have the
  source's parameters: profile (Baseline/Main/High), level, 8-bit 4:2:0, frame size, SAR, colour tags.
  It also has to have the source's reorder depth (`has_b_frames`). Each part's decode times run
  ahead of its presentation times by that depth, so parts of different depth would collide in
  decode order at a join. The x264 line sets `bframes`/`b-pyramid` to give the same depth, and
  every part is probed against the source. HEVC, 10-bit, 4:2:2/4:4:4, interlaced, variable-rate
  and HDR sources are not matched. Neither is an open GOP at a copy boundary, whose leading frames
  decode after the keyframe. These are re-encoded in full, as `--accurate` would, with `smart.reason`
  and a `reason_code`; they are not refused, because the caller asked for a cut. Code:
  `_smartcut.ineligible()`, `x264_line()`, `plan_segment()`.
- **The parts travel as MPEG-TS, so the parameter sets switch in-band.** An MP4 or Matroska part
  carries one SPS/PPS out of band, and a concat of the encoder's part and the source's packets would
  decode one of them with the other's. In MPEG-TS every keyframe carries its own, and the output
  keeps them in-band. The delimiter NAL units the TS muxer adds are removed again (`filter_units`). The
  output's MP4 time scale is set to the source's time base (`-video_track_timescale`); a Matroska
  output has Matroska's own 1/1000 and is checked against that (#462 A45, below).
- **Verified against the source, not trusted.** Each check below would catch a different way the
  join can go wrong:
  - a frame dropped or repeated at a join (the count and the frame grid);
  - a copy that started or stopped on the wrong packet (packet MD5s against the source's, with
    SPS/PPS/AUD removed on both sides);
  - a decoder that used the wrong parameter set after a join (framemd5 of each re-encoded part as
    written, and of the first 300 frames of each copied part from the source, against the output).
    The cap (`DECODE_CHECK_MAX_FRAMES`) is there because a wrong parameter set shows from the first
    frame after the join, and a long copied part (several GOPs, or one 10-second GOP) would
    otherwise cost a decode of its own.
    Both sides must hold all the frames asked for; two equally short lists are not a match.

  A failed check is a fallback, never a warning on a written file: the smart result is written
  beside the output and moved into place only once it passes.
- **The sound is cut from the source and encoded once.** A packet copy of AAC lands on 21 ms
  packet boundaries and carries encoder priming into every join. The sound is trimmed on the
  picture's frame grid, as the `--accurate` re-cut does, and encoded in the same command that joins
  the picture. The saving is in the video, which is where the time and the quality go. Each
  segment's sound is padded to its picture's length, so a track that ends early cannot pull the
  next segment's sound forward. A segment whose picture starts more than a frame after it (video
  that starts after its sound) falls back (`av_offset`): trimming the sound on the picture's grid
  would drop the sound before the picture, which the full re-encode keeps.
- **`--fps` stays a number in this change.** `join.py --fps 30000/1001` needs `--fps` to take a
  rational, but the MCP schema publishes `--fps` as `number`, and a rational needs it to become a
  string or a union, which the contract's type set does not allow. That is a contract decision for
  its own change; a float `--fps` is unchanged.

Tests: `SmartCutTests` in `tests/test_cut_copy.py`.

## After 3.2.3 — what the output lost from its source is said (#401)

- **`source_carry` is a report in `emit()`, not a per-tool fix and not a check.** #401 listed a
  dozen tools that drop a subtitle track, chapters, a cover picture, `creation_time`, a language
  tag or surround channels and still say `verified: true` with no note. Fixing each drop is
  per-tool work with its own decisions (a retimed cut cannot copy cues as they are). The shared
  part is that the loss must be *said*, so `emit()` compares the first input's items with the
  written file's, whichever tool, encoder or FFmpeg version dropped them. It does not touch
  `verified`: several drops are deliberate and documented (the entry "Subtitle/data tracks are
  kept where the picture's timeline is untouched and dropped where it is retimed"), and a check
  that fails on a decision would train callers to ignore it.
- **Content raises a warning; tags are only listed.** A lost subtitle track, chapter list, cover
  picture or surround layout records `source_items_dropped`. `creation_time`, the audio language
  and the start timecode are listed under `dropped` without a warning: every camera file carries a
  `creation_time` and FFmpeg drops it on any write that does not ask for `-map_metadata`, so the
  warning would fire on every real run and stop being read.
- **Not said twice.** Where the tool already reports the subtitle loss (`dropped_non_av_streams:
  true`, the `non_av_streams_dropped` fallback), `subtitles` is under `dropped` but adds no warning.
- **Absent for a source with none of the items**, so every result document for a plain source is
  what it was. Stereo and mono are not an item: `audio_channels` is compared for a surround
  source only.
- **Not compared:** two or more inputs with a picture or sound (which one's items the output
  should carry is the tool's choice; a tool's own output read back as an input, as `cut.py` does,
  is not a second source), a still or GIF output, a dry run, and an item bound to a stream the
  output does not have (a sound-only extract has no subtitle track or timecode to lose).
- **A chapter list kept but not retimed counts as kept.** The comparison is a count; whether the
  chapters still point at the right moments is a later, per-tool measurement.
- **A start timecode is compared by its value, and moves with the start of the picture.** FFmpeg
  copies the video stream's `timecode` tag and the MOV/MP4 muxer rebuilds a tmcd track from it, so
  a cut from 1 s was stamped with the source's 01:00:00:00 on frame 30 and listed as kept. A tool
  that starts the output on a later frame writes that frame's label (drop-frame where the source
  is): a single-range `cut` (its first frame at or after `--start` for a re-encode or an
  edit-listed copy, the keyframe for a copy that shows its pre-roll), `fit --method trim`,
  `sync --trim-second` (a padded head counts back before the source's start) and so a
  `render.py` clip with an `in`. A join of several ranges writes none: a timecode counts on from
  its first frame, so after the first join every label would name the wrong source frame, and a
  conform by timecode would land there. A stream copy out of MXF writes the label of the keyframe
  it lands on like any other (#696: its demuxer seeks by pts, as MOV's, so `cut.seek_shift` asks
  for no earlier time; `-ss 1.5` lands on the 1.44 s keyframe, 01:00:01:11 from 01:00:00:00); where
  no label is written `source_carry` lists the timecode as dropped (an MXF, which always writes
  one, reads 00:00:00:00). The label is read at
  the source's rate and written at the rate the output is delivered at (`fit --fps`, a VFR source
  conformed): 01:00:00:12 at 25 fps is 01:00:00:24 at 50, and a fit that changes the rate writes
  it even without a trim, leaving the source's tmcd track behind. A start before a picture that
  starts after the file's origin is that picture's first frame; only a padded head counts back.
  Code: `_common.timeline.output_timecode_args()`, `cut.first_frame_from()`. Tests:
  `test_a_tool_that_moves_the_start_moves_the_start_timecode`,
  `test_the_start_timecode_is_counted_at_the_rate_fit_delivers`,
  `test_a_cut_before_a_late_picture_keeps_the_start_timecode_of_its_first_frame`,
  `test_a_stream_copy_cut_of_an_mxf_keeps_the_start_timecode_of_the_keyframe_it_lands_on`.
  Code: `_common.emit.source_carry()`, `_common.probe.carry_inventory()`. Test:
  `test_source_carry_says_what_the_output_lost_from_its_source`.
