# Design decisions — detail 11: After 4.3.0 — the AAC coder is named from FFmpeg 9.1 on (#659) … After 4.20.1 — a caller's subtitle times, colours and LUTs are read in 0-9 (#765)

Detail for [docs/design-decisions.md](docs/design-decisions.md). AAC coder naming, bars, frame pixels, stdin, small frames/Lanczos, null substitutions, result first line, defect guards, J/L cuts, HDR RGB matrix, several audio tracks, where drawing happened, copy verification, word-timed cuts, review materials, house encoder settings, crop folded into fit, change floor/grid, subtitle digits.

Entries are in the order they were added; a later entry (here, in a later detail file, or in `docs/design-decisions.d/`) narrows or replaces an earlier one, and the later wording wins. “Below/above” in an entry means that original order — search across all detail files and `docs/design-decisions.d/` before reporting a behaviour as a defect. Each entry names the code and the test that pins it; check both against the tree, not against this note.

## After 4.3.0 — the AAC coder is named from FFmpeg 9.1 on (#659)

- **Every AAC track is written with `-aac_coder fast` on FFmpeg 9.1 and later.** 9.1 changed
  the encoder's default to a new coder (`nmr`). Measured on `9.1-essentials_build-www.gyan.dev`:
  mono at 192k behind 0.1 s or 2.5 s of silence never returned (a 48-byte file after the time
  limit), while 64k to 160k, 256k, the same sound as stereo, a 1.0 s delay, and `-aac_coder
  twoloop` or `fast` at 192k all ended in 0.2 s. 4.3.0 named `twoloop`, the default up to 9.0.
- **`twoloop` does not end either; `fast` does (2026-11-28).** Two retimed mono tracks (`fit.py
  --method speed` to 0.91x and `speedramp.py` 2x over the first second, both led by `adelay`)
  ran past 900 s on 9.1 with `twoloop`. Taken apart on the same build
  (`.github/scripts/ffmpeg_next_tempo_probe.py`, which the "ffmpeg next" probe now runs too): the filter chain alone
  wrote its WAV in 0.0 s, and that WAV encoded to AAC never ended with `twoloop` at 160k or 192k
  nor (for the 0.91x track) with the default coder; `fast` ended in 0.1 s on every case, mono and
  stereo, as did `twoloop` on the same sound as stereo. So the pin names `fast`. Its quality is the
  encoder's own fast search, a little below `twoloop` at the same bitrate; a caller who wants
  another coder names it, and a command that names one keeps it. It is not a bitrate or channel
  rule: the cases that end and the ones that do not were found by trying, and a rule drawn
  around them would be a guess about an encoder that is not ours.
- **It is one step on the path every command takes** (`runner.pin_aac_coder` in `run`), not an
  argument added in the 25 tools that write AAC: a new tool cannot forget it, and the plan under
  `--dry-run` shows it. Older builds get the command they always got, so no golden command
  changes there; on 9.1 a test that pins a whole argv applies `pin_aac_coder` to the expected one,
  as it applies `bt709_tag_args()` (#659: `test_waveform_without_image_is_byte_identical_to_1_15`
  failed with the pin forced on, the one such test found). A command that names a coder keeps it.
- **To be removed, not kept:** when a 9.x release returns from the probe's 192k mono case and
  the two retimed tracks with its default coder
  (`.github/scripts/ffmpeg_next_probe.py`, run from the "ffmpeg next" workflow), the pin gets an
  upper version. CI installs a pinned FFmpeg on Windows (9.1.0 since this was closed); the feed's
  newest is read by that workflow on demand before the pin moves.
- Pinned by `test_an_aac_track_names_the_coder_that_ends_from_ffmpeg_9_1`
  (tests/test_orchestration.py).
- **The rest of the 9.1 run was the tests, not the tools.** Read from the one full Windows run on
  9.1.0 (job log of run 44835283620) and reproduced here on 6.1.1 where the cause is not the
  build:
  - `sync.py --replace-audio` and `verify.py --quick` running to their limit were the coder
    above; with the pin both end on 9.1 (the probe's run after #660: 1.8 s, 1.2 s, verify exit 0).
  - The three tests that added up AAC packet durations were changed in #660 (9.1 writes a full
    last packet and states the discard; a decoder returns the samples asked for).
  - `test_multicam_switch_energy_picks_the_loudest_camera`: its two cameras shared no sound (a
    440 Hz tone each, loud and quiet swapped), so the alignment put camera 1 6.017 s late on
    6.1.1 too, lining up the loud halves, and every late window was a tie between two tones at
    0.01 that the encoder's noise decided (9.1 gave 10.25-12 s to camera 0). The cameras now hear
    one scene, 6 dB apart; the test asserts the 0 s alignment, which the old pair fails on any build.
  - `test_loudness_keeps_each_sound_where_its_picture_is`: four equal beeps measure a range of
    0.10 LU, and loudnorm runs dynamic for a range of 0 at any target (`loudnorm_mode`, the same
    rule as af_loudnorm.c). The -30 run came out dynamic on 9.1; with the target, true peak and
    threshold all far from their limits, a range read as 0 is the one input that does that, so it
    is the likely cause, not a measured one. The first two beeps are now 6 dB down (1.7 LU) and
    the test asserts a range of at least 1 LU; a failure prints each run's mode, range and ceiling.
  - Swept with the pin forced on for every version (a scratch copy, `>= (9, 1)` replaced by
    `True`, on 6.1.1, which has the `twoloop` coder): test_contract and test_audio's
    waveform/audiogram tests. One test failed, the waveform argv above, and now follows the pin.
- **What only Windows CI on 9.1 confirms:** that these two tests pass there, and that nothing else
  in the suite fails on 9.1 now that the coder is pinned. The suite has not run whole on 9.1 since
  #660; the pull request that moved the pin to 9.1.0 is that run.

## After 4.3.3 — a picture that is mostly bars is said, not changed (#665)

- **`picture_small_in_frame` is a warning, and the default stays `pad`.** A clip of one shape in a
  frame of the other (9:16 in 16:9, or the reverse) fills 32% of it. The file is what the preset's
  frame asks for, so `verified` stays true and nothing is refused: a preset is a delivery
  specification, and cropping, or choosing another preset for the caller, would be a guess about
  what they mean to deliver. What was missing is the sentence: how much of the frame the picture
  fills, and the two other outcomes (`--fit crop`; a preset of the source's shape).
- **The line is half of the frame.** Below it the bars are most of what a viewer sees. A 16:9 clip
  in a square frame fills 56% and says nothing; 4:3 in 16:9 fills 75%.
- **A blurred background says nothing.** `--pad-fill blur` and `fit --fit blur` are asked for by
  name and are the look a caller chose for exactly this case.
- **One place:** `decision.pad_filters`, where `export.py` and `fit.py` build a solid-colour pad, so
  `render.py`'s fit stage says it too. Pinned by
  `test_a_picture_that_is_mostly_bars_in_the_frame_is_said` (tests/test_delivery.py).

## After 4.3.4 — a frame to look at is the source's pixels

- **`look.py --at` treats `--width` as an upper bound.** A sheet's width is a layout choice; a
  single frame is evidence, and enlarging it invents pixels (and tripled the file: 2.1 to 2.4 MB
  for a 720x1280 frame). `--width 400` on a 1920-wide source still gives 400; `--width 4000`, or
  the default 1280 on a 720-wide source, gives the source's width. Sheets and `--compare` images
  are unchanged. Pinned by `test_a_frame_taken_to_look_at_is_not_enlarged` (tests/test_delivery.py).

## After 4.3.4 — no child is given the caller's stdin (#664)

- **Every process this skill starts has `stdin=DEVNULL`**: sibling scripts (`run_tool`,
  `verify.py`'s steps) and every ffmpeg/ffprobe child started through `child_kwargs`. None of them
  reads stdin (ffmpeg runs with `-nostdin`), and under the MCP server the caller's stdin is the
  client's JSON-RPC pipe. On Windows a Python child that inherited it did not finish exiting while
  the client held it open, so from 3.10.0 (worker-thread dispatch) no `tools/call` was answered
  until the client hung up.
- **The stdio tests read an answer before closing stdin.** The earlier ones closed it first, which
  is the one sequence the defect did not show in. Pinned by
  `test_mcp_answers_a_tool_call_while_the_client_keeps_its_pipe_open` (tests/test_contract.py).

## After 4.3.4 — a small frame is said, and an enlargement is Lanczos (owner's request)

- **`fit.py --aspect` alone still keeps the source's size.** That is the earlier decision (a 9:16
  from 1920x1080 once came out 1920x3414, enlarged 3x unasked) and it stands: a 1280x720 clip made
  9:16 is 406x720. What was missing is the next sentence. When `--aspect` alone made the frame
  smaller than the source and narrower than the usual delivery frame of its shape (1080 wide for
  portrait and square, 1920 for landscape), a note names the frame written and the `--width` that
  gives the usual one, with the factor it enlarges by. The default is not changed: it would change
  the size of every such result in 4.x.
- **A frame larger than the picture is enlarged with Lanczos** (`-sws_flags lanczos`) in `fit.py`
  and `export.py`, in place of swscale's default bicubic. Added only where the frame is larger than
  the displayed picture on either side, so every other command is the one it was. It does not
  restore detail a 406x720 crop does not have (2.7x to 1080x1920); it keeps edges from softening
  further. A learned upscaler needs a model file and is outside what this skill ships.
- **`audio.py --mute` removes the sound in one call** (same request): the picture and its
  subtitles are copied and no sound track is written. The one way before was `proxy.py --no-audio`,
  which re-encodes the picture; on the 24-request benchmark the three small models spent their 20
  turns looking for a direct option. Nothing else is done in that run, and a sound-only input or
  output is refused. Pinned by `test_the_sound_is_removed_in_one_call`.
- **`fit.py --fade-in S --fade-out S` fades picture and sound together, from and to black.** The
  names are the ones four of five models wrote when asked blind with only the tool names (they put
  them on `render.py`, which takes a project; `fit.py` is where one clip's picture and sound are
  already re-encoded over a known length). `audio.py --fade-in/--fade-out` stays the sound-only fade.
  The fade is the last filter, on the delivered frame, and the fade-out ends at the output's length.
- **`export.py --duration S` keeps the first S seconds** (three of five wrote that for "a Reel of
  the first 15 seconds"). A preset's own maximum still applies, and `--max-mb` sizes for the
  shorter length. Pinned by `test_a_fade_and_a_delivery_length_are_options`.
- **SKILL.md's "make it vertical" row asks for `--width 1080`**, so the first call writes 1080x1920.
- Pinned by `test_a_small_frame_is_said_and_an_enlarged_one_is_enlarged_with_lanczos`
  (tests/test_delivery.py).

## After 4.4.1 — an unmeasured substitution is null (#663)

- **`font_used.substituted` is `null` wherever `file` is `null`.** The field was documented as a
  boolean, and the decision is that `false` beside an unknown file was a defect from the start (a
  failed measurement reported as a measured "no"), not a shape to deprecate: a reader that keys on
  the field was told the asked font was drawn when nothing had established that. `true` and
  `false` keep their meaning for an established file. Pinned by the `--fonts-dir` tests in
  tests/test_picture.py.

## After 4.4.1 — the first line of a result is for a reader

- **`wrote` restates measured fields in one sentence, first in the document.** The document was
  written for a program: the length is in `probe.duration`, what was asked in `expected_duration`,
  the difference in `duration_error_ms`, and `verified` says the file is sound, not that it is the
  length asked. A model reads the first lines and reports from them. `wrote` adds no measurement
  and changes no other field; the miss is shown above 40 ms (more than one frame at 25 fps) and
  written in capitals because that is the part a reader skims past. `verified` is unchanged: a
  stream copy that ends on a packet is a valid file (#620, which asked whether a miss should
  fail a delivery, is decided in "After 4.8.0 — a copy is verified against what its keyframes allow"). Pinned by
  `test_the_first_line_of_a_result_says_what_was_written_and_where_it_misses`.

## After 4.5.1 — a class that keeps coming back gets a guard

- **Three fixes of one class make a guard due.** The ledger recorded seven `time` defects, each
  fixed in the tool it was reported in, and the next tool had the same defect (#470, #653, #696).
  `docs/defect-guards.json` lists every class with three or more entries and the test in
  `tests/test_guards.py` that runs every tool for it; `revert_proof.py` refuses a fix of a due
  class whose guard is pending. All five classes due on 2026-11-22 have one (#698).
- **A guard that skips what failed guards nothing.** The first claim guard passed with broll
  folding 5.1 to stereo: its fixture was cut short by its subtitle track, broll refused, and the
  refusal was skipped. Each guard now also fails when a tool it runs did not complete, and each
  was checked by putting the old defect back (broll's stereo mix, audio.py's stream order, the
  bars and crop warnings, font_used.substituted) and seeing it fail.
- **The time guard detects, the tool declares.** `emit.source_carry` cannot know a tool's time
  map, so it does not judge the chapters; it says `chapters_not_retimed` when the length changed
  and the tool declared nothing. A tool maps them (`with_mapped_chapters`) or declares why
  FFmpeg's own handling is right (`declare_time_map("input seek" | "clipped")`). A warning, not a
  failure: the file is not damaged, and the guard test is what makes a missing declaration fail.
  The threshold of 0.1 s keeps encoder padding (a few tens of milliseconds) out of it.

## After 4.5.2 — J-cut and L-cut in join.py

- **`join.py --audio-lead S` / `--audio-lag S` keep sync and shorten the join; they do not slide
  one stream against the other.** An editor's J-cut and L-cut cost the material the sound borrows:
  with lead the next clip's picture starts S into the clip and the previous sound loses its last S,
  with lag the previous picture loses its last S and the next sound starts S into the clip. Output
  length is the sum of the clips less S per boundary, at every boundary (a per-boundary list is out
  of scope), and `expected_duration` is that length. The alternative, a longer file with the
  picture of one clip over the sound of the other and nothing cut, is what one model built by hand
  in the benchmark behind #675; it changes where every later clip lands against its own sound.
- **Only `--transition none`, never `--copy`, never both flags, never S as long as a clip.** A
  transition already overlaps the two pictures, so a second overlap has no meaning; a stream copy
  cuts both streams at the same packet; the two flags are two different cuts; and S that is not
  shorter than the clip it takes from would leave that clip nothing. Each is a refusal with its own
  `error.reason` (`audio_cut_transition`, `audio_cut_copy`, `audio_cut_both_flags`,
  `audio_cut_too_long`), also under `--dry-run`. S under one frame is refused as `audio_cut_too_long`
  rather than rounded to a cut of nothing.
- **S is whole frames of the output rate, and the sound is cut at the same frame time.** The
  picture is trimmed at frame `round(S * fps)` and the sound at the sample that frame is
  (`at(frames)`, as every other boundary in the join), so `audio_lead_seconds` is the frames over the
  rate, not the number typed. The picture and the sound are concatenated by two concat filters
  (one `v=1:a=0`, one `v=0:a=1`): one filter for both would start the next clip after the longer of
  its two streams, which here differ by S. `inputs_duration` / `transition_shortening` are not
  reported, since the cut and not a transition took the time. Code: `join.main()`. Test:
  `test_join_j_cut_starts_the_next_sound_before_its_picture`,
  `test_join_l_cut_keeps_the_last_sound_past_the_picture`,
  `test_join_j_cut_and_l_cut_refusals` (tests/test_editing.py).

## After 4.6.1 — an HDR RGB source gets the matrix its line tags (#559)

- **The class: an RGB source reaches an encoder whose output tag claims a matrix the conversion did
  not use, or whose tags were dropped.** #544 fixed it on the 10-bit line that keeps an HDR / BT.2020
  RGB source's colour (`video_args`, `--codec`, `youtube-hdr`/`youtube-av1`) and left two lines
  out; both were measured on FFmpeg 6.1.1 with a 320x240 gbrp10le FFV1 source of C03028, BT.2020
  primaries, PQ, and the same picture as `yuv444p10le` made with `scale=out_color_matrix=bt2020nc`:
  - the 8-bit lines tagged bt709 (`export.py`'s fixed presets, `grid.py`) made the RGB source's YUV
    with FFmpeg's BT.601 default: `--preset youtube` read the red CC3C25 by its tag, where the source's
    own code values are C03028; and
  - the editing masters (`export.py --preset prores`, `dnxhr-*`, the alpha presets `prores4444`,
    `prores4444xq`, `vp9-alpha`, and `graphics.py` / `overlay.py` `--keep-alpha` on a YUV alpha line)
    wrote no colour tag (ffprobe: unknown/unknown/unknown) or, from the 8-bit DNxHR line, bt709 over the
    same BT.601 pixels; the YUV copy of the picture came out bt2020nc/smpte2084/bt2020 from its frames.
- **Decided (the maintainer): an RGB source on a line tagged BT.709 is converted with the BT.709
  matrix, HDR or not, so the matrix tag is true.** The sentence of #544's "Seen and not changed" that
  no longer holds is "an 8-bit BT.709 line given an HDR or BT.2020 RGB source ... converts nothing":
  the tag was a claim the pixels did not meet, and converting costs one filter in the graph.
  `bt709_matrix_filter()` returns `rgb_to_bt709_filter()` for an HDR RGB source and still nothing
  for an HDR YUV one; `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`
  pinned None for `rgb48be` + HDR and now pins the filter. Primaries and transfer stay as they were:
  the preset's `colour_not_converted` warning ("source is HDR ... run color.py --to-sdr first")
  still says so, and a YUV HDR source on the same line still reads BT.2020 samples as BT.709 (the
  decided part, "After 3.8.23"). The red patch therefore reads C02E27 for the RGB source and C73628
  for the YUV copy: the RGB one is the source's own colour, the YUV one is the decided shift; they are
  not equal, and the fix makes the RGB source right, not equal to the YUV copy. The HDR line keeps its
  own conversion: `video_args()` and `line_matrix_filter()` take `hdr_rgb_matrix_filter()` for an HDR
  source and add nothing when it has none, never the BT.709 one, and `export.py` skips the BT.709
  conversion for the `hevc`/`av1` presets of an HDR source.
- **Decided: a master of an HDR source carries the source's primaries and transfer and the matrix it
  converted with.** `decision.hdr_tag_args()` is the tag triple `_cpu_encoder_args()` already wrote
  for `--codec prores`/`hevc`/`av1` (`hdr_line_matrix()`, the source's primaries, `source_transfer()`),
  now a function; `export.py` appends it to every editing master (`intermediate`) of an HDR source,
  with `hdr_rgb_matrix_args()` so the YUV is made with the matrix it says (bt2020nc for a BT.2020 source).
  That includes the 8-bit `dnxhr-lb/sq/hq`: a YUV source's frames already gave them these tags, so the
  RGB source now matches its YUV copy. An alpha master on a YUV line (`prores4444`, `prores4444xq`,
  `vp9-alpha`) takes the same conversion with the alpha plane kept (`hdr_rgb_matrix_filter(alpha=True)`,
  `yuva444p10le`), and the alpha helpers `source_format()` and `_source_tags()` use it for
  `graphics.py` and `overlay.py` `--keep-alpha`; `qtrle` and `hap-alpha` store RGB and are unchanged.
- **Seen and not changed.** `color.py --keep-alpha` refuses an HDR source without `--force` (the grade
  works on SDR pixels), so its grade legs were not touched; an RGB layer (a logo, a box) over an HDR
  line is still "not converted" ("After 3.6.0"); `join.py SDR.mp4 HDR_RGB.mkv` fails in both
  versions (not this class). FFmpeg 7, 8 and 9 were not run locally (see #544's note on the
  conversion's behaviour there).
- Code: `_common/color.py` (`bt709_matrix_filter`, `hdr_rgb_matrix_filter(alpha=)`,
  `hdr_rgb_matrix_args(alpha=)`), `_common/decision.py` (`hdr_tag_args`, `video_args`,
  `line_matrix_filter`), `_common/alpha.py` (`hdr_rgb_line`), `export.py`. Tests:
  `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_an_hdr_line_names_the_matrix_it_tags_for_an_rgb_source` (tests/test_contract.py),
  `test_an_hdr_rgb_source_on_a_bt709_line_is_converted_with_the_bt709_matrix` and
  `test_an_editing_master_of_an_hdr_rgb_source_keeps_its_tags_and_names_its_matrix`
  (tests/test_picture.py).

## After 4.6.5 — several audio tracks in one file (#420)

- **`audio.py --track FILE` writes each source as its own audio stream and changes none of them.**
  The owner's request during the freeze (#420, named in `.github/code-budget.json`): dialogue, music
  and effects stems in one MOV, MKV or MP4 for a stems step or an NLE package. The input's own sound
  (`--audio-stream`) is track 0, then the first audio stream of each `--track` in order; no filter
  graph runs, so every track keeps its channel layout, rate and length, and nothing is mixed,
  resampled, padded or trimmed to the picture or to another track. Codecs: 24-bit PCM in `.mov` and
  `.mkv`, `audio_codec_for()`'s AAC (`--bitrate`, 192k) in `.mp4`. `--bitrate` beside PCM is refused as
  a flag that does nothing. The picture is stream-copied and subtitle and data tracks go through
  `run_keeping_subtitles()` as in the rest of audio.py; an audio input writes no picture, and a
  picture with no sound takes only the `--track` files (track 0 is then the first of them).
- **The names are the issue's and the decided ones.** "one name per meaning" fixes a language as
  `--lang`, so the option is `--track-lang`; the issue's `--track-language` is a second spelling (it
  adds no code). The name of a track is `--track-name`, as the issue asks, with caption.py's
  `--track-title` as its second spelling: the two tools' `track_title` could not share one contract
  property, since caption.py's takes a string through `AppendPath` (an MCP caller sends one) and a
  track list here is an array (`test_option_names_do_not_grow_apart`), so the property is
  `track_name`. `--track-name` and `--track-lang` are repeated in track order and matched by
  position; an empty value leaves that track as its source has it, which is the only way to name the third track
  alone. A language is an ISO 639-2 code, three lowercase letters (caption.py's `--language` also
  takes two-letter and regional tags for a subtitle track; an audio track in an MP4 or MOV stores
  nothing for `en`, so it is refused here instead of converted); two tracks may share a language
  (stems usually do).
- **Refusals, not interactions.** `track_container` (an output that is not `.mov`, `.mkv` or `.mp4`),
  `track_rebuilds_sound` (`--voice`, `--denoise`, `--gain`, `--music`, `--effects`, `--replace`, a
  fade, a channel layout, `--tempo`, `--length-samples`, `--sample-rate`, the dynamics, `--mute`, and the
  silence flags, which would be ignored: the hint is to run audio.py on each stem first and add the
  results), `track_labels` (more titles or languages than tracks, counting the input's own sound),
  `track_language`. All run under `--dry-run` too, before anything is probed except `track_labels`,
  which needs to know whether the input has sound. `--track-name` or `--track-lang` without `--track`
  is refused as a switch that is off.
- **MXF is refused, measured on FFmpeg 6.1.1.** The request named it, and its muxer does not hold what
  the other containers do: it takes 48 kHz only (a 44.1 kHz stem fails with "only 48khz is
  implemented"); it takes the picture codecs of its own (a copied H.264 fails with "h264 profile not
  supported", and a file with no picture with "there must be exactly one video stream"); a title and a
  language given to it are not written (ffprobe reads neither back); and a 3 s picture with a 2 s and a
  4 s track came out 2.0 s in every stream, which is the opposite of "kept as they are". The refusal
  names that; it is revisited when a build is shown to write MXF names and unequal lengths. A resample
  to 48 kHz was not added for it: nothing else in the mode resamples.
- **A name is the title tag in Matroska and the handler name in MOV and MP4.** FFmpeg's MOV/MP4 muxer
  writes no title atom (ffprobe 6.1.1 reads no `title` from either), and a track's name in QuickTime
  and in NLEs is its handler name, so a name is written to both tags there and read back from
  whichever the container holds, only where a name was asked (an unnamed track's `SoundHandler` is
  the muxer's default, not a name). **A language is checked against the file, not against a list.**
  MP4 and MKV keep any three-letter code; MOV keeps only the codes of QuickTime's table, which spells
  German `ger` and Chinese `chi`: of `eng`, `jpn`, `fra`, `ger`, `chi` kept, `deu`, `zho`, `fre`, `zxx`,
  `mul`, `qaa` and `und` read back as no language. The `track_tags` step compares what was asked with
  what the file holds, so a MOV that dropped a language is `verified: false` with both lists in the
  step; a table of the codes would be a claim about every FFmpeg build.
- **The result reports the file.** `tracks` is `{index, file, title, language, channels, duration}` per
  audio stream of the written file, from ffprobe's tags and channels and from the decoder's count of
  samples (`decoded_samples()`, now per stream) over the rate, in seconds; a length that could not be
  counted is `null` with a `track_duration` step, `reason: not_measured`. A dry run lists the names
  and languages asked, with channels and duration null. The stream count is the `streams` step
  (`expect_streams`). A track longer than the picture, by more than a frame of it, is kept whole and
  raises `track_longer_than_picture`: the caller may have meant it to be cut, and audio.py has no
  trim for a track (the warning is not a refusal: a stem longer than the picture is also ordinary).
- **Not done.** A BWF or multitrack WAV with a start timecode (out of scope for #420). A track file
  that starts after its own origin: FFmpeg rebases each input to 0 (measured: a stem whose start time
  is 1.0 s is written from 0), as everywhere a file's own start is not carried. A mix of several
  `--audio-stream`s of the input (one is taken; `audio_tracks_dropped` says so when the output ends with fewer audio streams than the input had).
  A demo in `docs/demos.md` (the recent options of the freeze, `--mute` and `--audio-lead`, have none).
- **The MCP listing grew by about 505 bytes**, which the two budgets of
  `test_mcp_advertisement_payload_stays_within_documented_budgets` could not take (the full profile had
  50 bytes of room, the default 250): both were raised by 500 (73,500 and 195,500), the descriptions of
  the three options kept to a line each, the detail being here and in `references/scripts.md`.
- Code: `audio.check_track_flags()`, `write_tracks()`, `read_tracks()`; `_contract.py` (the four reasons,
  `track_longer_than_picture`, the `tracks` field). Tests: `AudioTracksTests` (tests/test_audio.py):
  `test_three_tracks_keep_their_channels_lengths_names_and_languages_in_mov_and_mkv`,
  `test_an_mp4_holds_the_tracks_as_aac_and_a_track_may_stay_unnamed`,
  `test_a_track_that_a_container_did_not_keep_fails_the_tags_step`,
  `test_an_audio_input_and_a_picture_with_no_sound_take_tracks_too`,
  `test_track_refusals_name_their_reason_and_run_under_a_dry_run`,
  `test_a_track_file_is_checked_and_the_output_may_not_be_one`,
  `test_a_dry_run_lists_the_tracks_and_writes_nothing`.

## After 4.8.0 — where caption, overlay and graphics drew (#547)

- **`caption.py` (burn), `overlay.py` and `graphics.py` report `placement`, the box of what they drew,
  measured.** `{measured, x, y, width, height, frame_width, frame_height, touches_edge, samples}`.
  The run's own filter graph (every input but the main one as the run has it, the main one replaced
  by a colour source of the written size) is rendered over a black and a white frame at the instants
  the layer is on screen, with one filter thread (#543). A pixel the layer did not touch has the
  background value in both renders; the box is the rectangle of the pixels where either differs by more than 8
  levels (about 3 % opacity), so the outline, a `--box` and a layer of any colour on any colour count,
  and a layer that is black on black is still seen through the white render. The helper is
  `_common/placement.py`; `fit.py`'s `picture` shares its `bbox()`. One filter graph, two small renders
  of at most 12 frames each, whatever the length of the clip. A removed `rendered_placement` is the
  consequence: it leaves `unverified` only where `placement.measured` is true (`emit()`), so a
  `{measured: false, reason}` keeps it, as does `--mode mux` (nothing is drawn) and a dry run.
  `legibility` stays: that the box is where it should be says nothing of whether it reads.
- **The open questions of the issue.** *One box per run, the union of what the run drew*: the
  union of the cues for a caption (a per-cue list can be a thousand rows), of a template's text, bars
  and boxes for graphics; a tool draws one layer per run, so "per layer" is per run. *Time-varying
  layers*: the instants are chosen where the layer is on screen -- each sampled cue's middle
  (up to 12 cues, spread through the list, and always the one with the longest text, which is the one
  that runs off the frame); the end of an overlay's fade-in (halfway through a shorter window), or its
  first `--place` piece; four instants of a graphics template's own span (0.2, 0.5, 0.8, 0.97; the
  hook's span is `--duration`) so a bar that fills or slides is measured at its widest. A moving or
  keyed `--video` layer, and a karaoke or animated cue, are measured at those instants only; `samples`
  says how many. *`clipped`*: the field is `touches_edge`, the list of frame edges the box reaches.
  A layer cut by the frame and one that sits flush with it by design (`--margin 0`, a lower-third bar
  that starts at the left edge, the full-width progress bar) are the same pixels, and `clipped`
  would have said "cut" of a progress bar. Naming what the pixels show is the claim the code can
  keep; a caption that reaches both side edges (its margins are never 0) is the signal the issue wanted.
- **`render.py` does not pass the box on and keeps `rendered_placement` in `unverified`.** A stage's box
  is on that stage's frame, and the stages after it (`export`'s presets, a later `fit`) can scale or
  reframe it, so the box would describe a frame that is not delivered; a cache hit would have to replay
  it too. A caller that needs the box of a rendered project runs the stage tool on the delivered file.
- **Not done.** Text or a layer cut by the frame is not told apart from one placed on its edge (above);
  a layer on an `--alpha-codec` canvas is measured over opaque black and white frames, which the
  result's alpha step does not cover; a variable-frame-rate source's conform filter (`fps`) is taken out of the
  measuring graph, whose main picture is a few frames at chosen instants (it would fill the gaps between
  them with copies).
- Code: `placement.measure_placement()`, `bbox()`, `sample_cues()`; `overlay.main()`, `graphics.main()`,
  `caption.main()` call it after the write; `emit()` drops `rendered_placement`; `_contract.EMITTED_KEYS`.
  Tests: `PlacementTests` (tests/test_picture.py): `test_an_image_overlay_reports_the_rectangle_it_wrote`,
  `test_a_timed_text_overlay_is_measured_while_it_is_on_screen`, `test_a_caption_reports_the_union_of_its_cues`,
  `test_a_caption_that_runs_off_the_frame_touches_its_edges`, `test_a_graphics_text_layer_reports_where_it_drew`,
  `test_where_nothing_was_measured_the_property_stays_unverified`.

## After 4.8.0 — a copy is verified against what its keyframes allow (#620)

- **A stream copy's length is judged against the span the source's keyframes allow, not against a
  tolerance.** The owner's decision of 2026-11-26 (a freeze exception, like every old open issue).
  `--tolerance` says when a copy is re-encoded, and stays that; it cannot say whether the file that
  was written is the file that was planned, because a copy that lands 0.4 s early passes a 0.5 s
  tolerance and so does one that lost half its frames. the step `copy_span` holds the written
  picture's length to `sum(out - in)` over `snapped_segments`: `in` is the keyframe the copy begins
  at (the measured seek of `seek_keyframe`, `plan_part`'s start for a join), or the first picture at
  or after the start where an MP4 edit list hides the pre-roll; `out` is the end keyframe of a join's
  part on B-frame `.mp4`/`.mov`, else the requested end, because `-t` counts from the requested start
  (measured on H.264 and HEVC, with and without `--no-edit-list`: a start between keyframes moves
  `in` and leaves `out`). The slack is derived too: a frame, plus the source's reorder depth
  (largest pts minus dts in the two seconds after the start, or in the join's packets), per part,
  since ffmpeg's `-t` compares decode times and a 4-B-frame HEVC copy runs 0.2 s past its end. A
  container with no stream length of its own (Matroska) is judged by the container, 0.05 s longer.
- **A miss is `verified: false`, exit 0, the file kept.** The file is valid, `--accurate` is named in
  a note, and `cut.py` is a core tool whose exit codes are promised until 5.0, so the exit
  status of `export.py` and `join.py --copy` (exit 1, `kind: verification`, decided in 4.0) is not
  copied. Whether a miss of a requested property is a failure is decided by who named it:
  a property the caller named or the tool planned and can state fails; a file that is as planned but
  moved from the request warns (the table is in `docs/contract.md`).
- **`copy_drift_large` at 0.25 s.** A copy within `--tolerance` is kept, and a caller that reads
  only `verified: true` never learns it moved 0.44 s. 0.25 s is half the default `--tolerance`, so
  the warning covers the band where the copy is kept but visibly off; one or two frames, the
  ordinary keyframe snap of a one-second GOP, stay quiet. It is a constant (`COPY_DRIFT_WARN`), not an
  option, and a warning, not a refusal.
- **Not done.** `export.py --preset copy --duration S` is not judged against S (the copy ends on a
  packet at or after S, from 0); an audio-only copy is packet-exact and keeps its older check; a
  `--smart` cut keeps its own packet and frame checks, and a re-encode reports no `snapped_segments`.
- **`cut_total_duration` stays.** A `--segments` copy whose parts each snap within `--tolerance` can still
  add up to three times the length asked for (three 0.04 s clips from a source with a keyframe every 0.2 s
  write 0.37 s for 0.12 s asked), and the keyframes allow that; the older step bounds the total against the request, and the new one asks whether
  the file is the one planned. Dropping it for the keyframe span would have let that cut through.
- Code: `cut.copy_landing()`, the `copy_span` step in `cut.main()`. Tests: `CopySpanTests`
  (tests/test_cut_copy.py): `test_a_copy_reports_where_it_landed_and_is_verified_against_that_span`,
  `test_a_segments_copy_is_judged_by_its_snapped_parts_not_by_the_tolerance`,
  `test_a_written_file_that_misses_the_snapped_span_is_not_verified`.

## After 4.8.3 — word-timed cuts in cut.py (#449)

Four items were asked; two already existed when this was built, so only the other two were added.
`silence.py` has `--margin-lead`/`--margin-tail` (#451) and `--sentence-min-silence`/`--sentence-margin-tail`
(#452); pause shortening to a stated length exists only through a pacing profile (`silence.py --profile`,
#733). Not built: a direct `--shorten-pause-to` (item 3's second half) and a measured onset in `silence.py`.

- **`cut.py --words FILE --word-segments 0-4,7-12` converts word indices to seconds and nothing more.**
  The ranges become `--segments`, so the join, `--declick-ms`, `--snap`, the stream-copy or re-encode
  choice and every check are the ones `--segments` has. It does not combine with `--segments`,
  `--remove`, `--start`, `--end` or `--duration` (two ways to say the same ranges). Indices are 0-based,
  inclusive, ascending, and share no word. A word with no timing is refused (`kind: input`) rather than
  dropped, because dropping it would shift every later index.
- **No editing policy is a default.** `--margin`, `--margin-lead` and `--margin-tail` default to 0 and
  `--onset-search` to off: a bare `--word-segments` cuts the transcript's own times. The numbers a caller
  might want (0.1 s before the onset, 0.5 s of tail) are arguments.
- **A cut is on the source's frame grid: the start rounded down, the end up**, so a snap never takes a
  word's first or last sound. A source with no grid (audio-only output, variable frame rate) keeps the
  seconds as computed. Two ranges that the margins make overlap meet at the grid point nearest the middle
  of the overlap, so no sound is kept twice; the result's `cut` shows where.
- **The onset is measured, and looked for both ways.** Measured on `demos/footage/ai_talk_en.mp4` (#449's
  comment), words after a pause were timed 0.45-0.53 s EARLY, so the issue's "look back up to 0.25 s"
  would have found nothing. `--onset-search S` looks `S` seconds either side of the transcript start,
  never earlier than the previous word's midpoint (a rise inside the previous word is not this word's).
  The window is decoded at 8 kHz mono; its levels are 5 ms RMS blocks; the floor is the 10th percentile of
  the window, the threshold a third of the way from the floor to the peak, and a rise counts when the window
  spans at least 15 dB and 4 of the next 6 blocks stay above the threshold. Of the rises that qualify the one
  nearest the transcript time is taken. With none, `onset.measured` is `null`, `onset.reason` says why and
  the transcript time stands: never a guessed value. The 5 ms, 15 dB and 30 ms are the measurement, not an
  editing choice; the window `S` is the caller's, because one clip and one engine is not a rule.
- **Where the onset lives: `_common/words.py` (`measure_onset`)**, next to the word-file reader that moved
  there from `silence.py` (`silence.py` imports it; its `--filler` and sentence flags are unchanged), so a
  later `silence.py` or `speedramp.py` use calls the same measurement.
- **The sentence boundary stays the transcript's punctuation** (`silence.py`, decided with #452): a pause's
  length does not say where a sentence ends. `cut.py` has no sentence notion; a range is the caller's words.
- **The dry-run document shows the measured times.** `--onset-search` decodes a window around each start,
  which is analysis, so under `--dry-run` the audio is read and `word_segments` carries the real measured
  onsets and the times that would be cut; nothing is written (`_contract.DRY_RUN_ANALYSIS["cut"]`).
- Code: `_common/words.py` (`measure_onset`, `read_word_list`, `parse_word_ranges`, `plan_word_ranges`),
  `cut.py main()`. Tests: `WordTimedCutTests` (tests/test_editing.py):
  `test_the_start_is_measured_both_ways_and_the_cut_is_on_the_frame_grid`,
  `test_a_start_with_no_rise_near_it_is_not_measured_and_keeps_the_transcript_time`,
  `test_lead_and_tail_margins_and_the_shorthand`, `test_ranges_the_margins_make_overlap_meet_in_the_middle`,
  `test_a_dry_run_measures_and_writes_nothing`, `test_refusals`.

## After 4.16.0 — materials for a review page: joins to listen to, and the crop window as data (#581)

Of what the issue asked, `--dry-run`, `--plan`, `render.py --export-timeline`, `silence.py --list`/`--edl`/`cut_points`,
`proxy.py` and `fit.py`'s `timing.speed_factor` existed when this was built. Two things were added, as flags and keys
of tools that exist; no tool and no MCP tool. Not built here: a low-resolution preview render of a whole project
(`render.py --preview`), `cut.py --audition`, and `render.py --dry-run` gathering each clip's speed and crop; they
came after 4.18.0 (the next entry).

- **`silence.py --audition DIR` makes each clip with the join the cut uses.** The clip is `cut.join_from_source`
  over two ranges, the last `--audition-seconds` of the range before the join and the first of the one after it,
  with no fade, as the cut has none. So what is heard is the join as the cut makes it, not an excerpt of the
  written cut that would need the cut first. Each side is at most its own range: a clip never reaches over a
  second join. A range removed at the file's start or end joins nothing and gets no clip.
- **Small and fast, never the delivery.** At most 360 lines and never enlarged, `ultrafast` at quality 30, in
  the default codec whatever `--codec` says (an `.mp4` holds no ProRes), `.m4a` when the cut is sound only. The
  two sides are floored to whole frames, so `join_at` is where the join falls in the clip.
- **Under `--list` the clips are rendered and nothing else.** That is the point: the joins are heard before
  anything is cut. With a real run the clips come before the cut, which they do not need, so the result's
  `encoder` is still the cut's; an existing `-o` is refused before the first clip, as the cut would refuse it.
  `--max-cuts` bounds the clips under `--list` too, because there they are rendered.
- **Files.** `DIR` must exist (`output_dir_missing`: this tool never creates directories). Every clip and
  `DIR/index.json` goes through the side-file guard (not an input, not another output, refused when it exists
  without `--overwrite`) before the first write, a dry run included. A clip that fails removes the clips this run
  wrote; the index is written last. The index is the result's `audition` with `source` in place of `index`; its
  `duration` and `audio` are measured on each written clip.
- **`fit.py --fit crop` states its window as `crop`**, from the numbers the crop filter is built from: in the
  source's displayed pixels (a 1920x1080 source cropped to 9:16 is `x 656, width 608`) and in the scaled frame.
  It is in dry-run JSON and plans because it is computed, not measured; `picture` after a real run is the
  measurement, and the test holds the two to one rectangle. A dry run whose input is not there yet has none.
- Code: `scripts/silence.py` (`audition_plan`, `write_auditions`), `scripts/cut.py` (`_join_chunk`'s `low`),
  `scripts/fit.py`. Tests (tests/test_editing.py): `test_silence_audition_writes_a_clip_of_each_join_as_the_cut_sounds`,
  `test_fit_crop_states_its_window_before_anything_runs`.

## After 4.16.0 — house encoder settings (#576)

Nothing of this existed before: `encoder` (the last video encoder's name) and `hw` were the only
encode facts a result carried, and `FFMPEG_SKILL_HW` the only machine default.

- **One variable, `FFMPEG_SKILL_ENCODE=codec=h264,quality=18,preset=medium,hw=0,locked`, read in
  `apply_common()`**, so every tool takes it the same way and none reads it on its own. It sets the
  default of the flags a tool already has: `--codec`, `--quality`, an x264 `--preset` (not
  `export.py`'s delivery `--preset`, not `render.py`'s `--intermediate-preset`), and `--hw`/`--no-hw`
  through `FFMPEG_SKILL_HW`, so it reaches exactly where that variable reaches. No key is a new
  encoder option, and a tool without those flags never reads it (`probe.py` with a broken value runs).
- **`export.py`'s delivery presets keep their own codec and CRF under a policy.** A preset is a
  platform's spec, and the policy cannot make an `.mp4` for a platform that asks for another CRF honest;
  the result's `encode` shows what ran and `encode.policy.applied` which keys the house set (none there).
- **Unlocked, a flag the call gives wins; `locked` refuses it** when its value is not the house one,
  `kind: input`, `error.reason: encode_policy`, before any ffmpeg command, dry runs included. The same
  value spelled out is not refused. `--fast` is refused under `locked` only when a preset is pinned, its
  one effect being to replace the preset; a policy that pins codec and quality alone leaves previews open.
- **An entry that does not read is refused, never skipped**: a house setting read wrongly would let the
  drift it exists to stop through without a word. `quality` is range-checked by `--quality`'s own check.
- **`encode` is read off the command line of the last video encode** (`emit.encode_record`), as `encoder`
  is, so it is what ran after a GPU fallback and what a dry run planned, not what the flags asked.
  `crf`/`preset` are `null` for an encoder that takes none. `render.py` reports its last stage's; its own
  `policy.applied` names only its own flags (each stage applies the variable itself). `batch.py`'s rows
  carry their item's.
- **`preview: true` on any `--fast` result, absent otherwise**, so an unchanged run's document is unchanged.
- **The cache keys of `render.py` and `batch.py` include the variable only when it is set**, so a cache
  written without it still hits, and a stage made under one house setting is never served under another.
- Code: `runner._apply_encode_policy`, `emit.encode_record`, `emit.steps_encoder_report`,
  `render.cache_key`, `batch.gpu_key`. Tests: `EncodePolicyTests` (tests/test_contract.py):
  `test_unset_changes_nothing_and_every_encode_is_recorded`,
  `test_the_house_settings_are_the_defaults_and_a_flag_still_wins_unlocked`,
  `test_locked_refuses_another_choice_before_ffmpeg_runs_dry_runs_included`,
  `test_an_entry_that_does_not_read_is_refused_where_the_policy_applies`,
  `test_batch_rows_carry_their_encode_and_the_cache_key_its_policy`.

## After 4.18.0 — crop.py folded into fit.py (#683)

- **`fit.py --rect W:H:X:Y` is crop.py's job, and crop.py is an alias.** The exact box (no scaling,
  in the displayed frame, width and height even and refused if odd, an odd X/Y taken as given with
  `exact=1`) is one function, `fit.crop_rect`; `crop.py` keeps its file and its options, turns them
  into that call, and writes the same file byte for byte (the dry-run command line is the same, the
  output name aside). `--rect W:H` without X:Y is a centred box, x = (width - W) / 2 rounded down.
- **The order is FFmpeg's `crop=W:H:X:Y`**, the order `cropdetect.py` prints (`detected crop=...`)
  and now hands on as `fit.py IN --rect W:H:X:Y`. `redact.py --rect` keeps `X:Y:W:H` (4.3.0): one
  option name with two orders is a trap, and it is answered by the box having to fit the frame (most
  swapped values do not) rather than by renaming either: W:H:X:Y is the shape #676's probe table lists for crop.py,
  and redact's X:Y:W:H is what a model wrote for redact (`docs/stumbles.jsonl`). A wrong-way box that fits is not caught.
- **`--rect` takes no other reframe in the same run.** `--duration`, `--aspect`, `--fit` (other than
  crop), `--width/--height`, `--crop-x/-y`, `--zoom`, fades, `--rotate/--flip` and `--audio-stream`
  are refused with the box, naming the option to run as a second `fit.py` step. The box is cut from
  the source's displayed frame, so a rotate before it would change which pixels X:Y names.
- **`fit.py --width W --height H --fit crop` keeps its meaning: scale to cover, then a centred W x H
  window.** #683 proposed it as the centred box, but on a source larger than the box on both axes it
  scales down today (a 3840x2160 clip to `--width 1080 --height 1920 --fit crop` keeps the full
  height), and the centred box would keep a 1080x1920 piece of the middle: the same command would
  write another picture. Where the box already fills one axis (a 1920x1080 clip to 1080x1080) the two
  are the same window. The unscaled centred box is `--rect W:H`.
- **An alias is described, callable and not advertised** (`_contract.ALIASES`, `alias_of` on its
  ToolSpec). It stays in `contract --json`, in `provides` (a cross-repository id is not withdrawn), in
  `tools/call` and in the 1.x snapshot (`tests/fixtures/mcp_tools.json`, read from every contract tool,
  not from `tools/list`), and leaves the tool count (41), README's Tools section and the "Why 41"
  table, SKILL.md's request table and `tools/list`, default or `FFMPEG_SKILL_MCP_FULL=1`.
  `crop.py --x/--y/--width/--height` are no longer required one by one: `--rect`, or a size with no
  corner (`--center` says so) is the centred box (#676's crop items).
- **The other candidates of #683, looked at one by one; none is folded:**
  - `straighten.py` beside `fit.py --rotate`: **keep.** `--rotate` is an exact 90-degree turn
    (transpose, the frame's sides swap, nothing is lost); straighten is the `rotate` filter by any
    angle, with its own covering scale (`|cos| + max(W/H, H/W) |sin|`, A235) and its own
    `--fit crop|pad` and `--fill-color`. Folded, `fit.py --fit crop` would mean two different crops
    by which other option is present.
  - `pad.py` beside `insert.py` / `background.py`: **keep.** pad.py adds time (black and silence)
    to a clip; insert.py and background.py make a new clip from a still or a colour. No shared
    option or code path.
  - `proxy.py` beside `export.py --preset`: **keep, for now.** A proxy is preset-like, but
    export.py's presets fix the frame and the encoder, normalise loudness and fail a delivery that
    misses a property, while a proxy's width or scale is the caller's, is never upscaled, keeps the
    source's dynamic range and is not a delivery. A `proxy` preset would need `--width/--scale`
    and an exemption from export's verification: more code and a second meaning of a preset, not
    one job under two names. `capability_map`'s `media.proxy` resolves to proxy.py.
  - `cropdetect.py`, `scenes.py`, `probe.py`, `look.py`: analysis; each measures something the
    others do not. Left as they are.
- Code: `fit.crop_rect()`, `fit.main()`, `crop.main()`, `_contract.ALIASES`, `tool_spec()`
  (`alias_of`), `mcp/server.py tool_list()`. Tests:
  `test_fit_rect_writes_crops_file_and_a_box_without_a_corner_is_centred` (tests/test_editing.py),
  `test_docs_tool_count_matches_the_real_tool_list`, `test_mcp_tools_match_contract`,
  `test_mcp_tool_surface_matches_the_frozen_1x_snapshot` (tests/test_contract.py).

## After 4.19.0 — the change floor surveyed across encoders, and a finer grid: `--change-grid` (#442)

- **The survey.** `tests/change_floor_survey.py` (stdlib, about 15 minutes; not a test) turns each
  source into a 1.5 s, 24 fps lossless 4:2:0 mezzanine and encodes it twice per setting: untouched,
  and with four edits at their own frames (a caption cue, a 60x60 logo, a 24x24 logo, a colour
  tweak of the whole frame, sizes in 1080p pixels). It measures with `change_tiles()`'s own graph
  on three grids: **spill**, the largest tile no edit covers (edited against untouched, same
  settings: the comparison the docs ask for); **untouched**, the largest tile of the untouched
  encode against the mezzanine (what a re-encode alone gives); and each edit's smallest score, the
  least of its frames' largest tile inside it. Sources: every clip in `demos/footage` (the twelve
  1080p ones and the two small ones at their own size) and five synthetic pictures (testsrc2,
  noise, gradients, dark low-light, a fast pan); all thirteen settings on the seven hardest at
  1080p, four common ones on the rest, the seven `--quick` ones at 720p and 480p on four of them.
  201 encodes, FFmpeg 6.1.1. Largest values on tiles of 20 px and more (spill / untouched):

  | encode (pairs) | 32x18 (60 px at 1080p) | 64x36 (30 px) | 96x54 (20 px) |
  |---|---|---|---|
  | libx264 crf 18 medium (7) | 6 / 5 | 7 / 6 | 8 / 8 |
  | libx264 crf 23 medium (27) | 12 / 11 | 13 / 12 | 14 / 12 |
  | libx264 crf 23 veryfast (7) | 12 / 11 | 13 / 13 | 16 / 16 |
  | libx264 crf 28 medium (27) | 18 / 21 | 22 / 22 | 22 / 22 |
  | libx264 crf 35 medium (7) | 19 / 26 | 24 / 27 | 32 / 37 |
  | libx265 crf 28 fast (27) | 16 / 20 | 18 / 21 | 18 / 21 |
  | libx265 crf 34 fast (7) | 18 / 22 | 20 / 25 | 31 / 37 |
  | libsvtav1 crf 35 preset 10 (7) | 17 / 18 | 18 / 19 | 21 / 21 |
  | libsvtav1 crf 50 preset 10 (27) | 29 / 31 | 32 / 46 | 36 / 43 |
  | libaom-av1 crf 35 cpu-used 8 realtime (17) | 17 / 16 | 20 / 27 | 42 / 42 |
  | libvpx-vp9 crf 33 cpu-used 8 realtime (17) | 12 / 14 | 14 / 15 | 14 / 15 |
  | prores (prores_aw) proxy (17) | 2 / 17 | 2 / 18 | 3 / 19 |
  | prores standard (7) | 1 / 3 | 2 / 3 | 2 / 3 |
  | smallest caption cue | 33 | 72 | 103 |
  | smallest 60x60 logo | 67 | 103 | 117 |
  | smallest 24x24 logo | 6 | 24 | 54 |
  | smallest colour tweak | 6 | 6 | 7 |

  The footage stays lower (its largest spill was 21, veo_rain at libsvtav1 crf 50, and 15 at
  libx264 crf 28); the largest values are testsrc2's sharp detail and the noise picture. A finer tile averages fewer pixels, so the encoder's error rises
  with it: at 64x36 testsrc2 at 480p (13 px tiles) reached 49 to 66 with libsvtav1 crf 50 and
  libaom-av1, at 96x54 (9 px) 99 and 105.
- **24 stays the floor of the 32x18 grid.** It is above every surveyed setting's spill except
  libsvtav1 crf 50 below 720p (29 at 480p, 24 at 720p, on testsrc2), a quality nobody delivers at,
  and under the smallest real edit (33, a caption at 480p, ProRes proxy). The untouched side
  passes it only at the lowest qualities (libx264 crf 35, libsvtav1 crf 50): comparing a render
  with its source instead of with a render of the same settings is what the docs already warn
  about. Not per encoder: the floor would then depend on settings check.py cannot read (CRF,
  preset), and the common ones of every encoder fit under one number.
- **`--change-grid 32|64|96`, each with its own floor: 24, 32, 48.** The floor for 64 is above
  every surveyed spill on 20 px tiles and more (32 at most, libsvtav1 crf 50; 22 for the common
  settings), the one for 96 above libaom-av1 realtime's 42, the largest at that grid. The real
  edits stay above both: a caption at 72 and 103, a 60x60 logo at 103 and 117. A 24x24 logo
  scored 6 to 19 on the default grid (missed), 24 to 73 at 64 (found when it does not straddle
  four tiles) and 54 or more at 96 (20 px tiles, which are now refused, below): a change that
  small needs 64 at 1080p, where it is found when it falls inside one tile, or 96 on a 2880 px picture. `--change-floor` still
  replaces the grid's floor. The grid is in the row ("floor 32 on 64x36 tiles") and in
  `change_scope.tile`. Code: `probe.CHANGE_FLOORS`, `check.change_scope_row()`. Tests:
  `test_check_change_grid_finds_a_logo_smaller_than_a_tile_442`,
  `test_check_change_floor_holds_for_every_available_encoder_442` (each surveyed encoder this build
  has, at a common setting, testsrc2 with a 60x60 logo: 720p at 32, 1080p at 64, 2880x1620 at 96,
  no undeclared change; an encoder the build lacks is skipped).
- **A finer grid is refused where its tiles are under 30 px** (64 needs 1920x1080, 96 needs
  2880x1620; the narrower tile side counts, so a 1080x1920 picture, 17 px across at 64, has
  neither). Under 20 px a re-encode alone passed the floors (above). The survey allowed 20 px
  (64 at 720p, 96 at 1080p), and CI on macOS (FFmpeg 9.0.2, a libsvtav1 newer than the survey's
  1.7.0) found what that costs: libsvtav1 crf 35 preset 10, testsrc2 at 720p on 64x36 tiles, the
  untouched and the logo encode differed by 143 on one 20 px tile at (100, 80) for 2 frames, far
  from the logo (quiet peak 31); 1.7.0 gives 15 there. 143 is above every real edit's score, so no
  floor separates it: an encoder that moves bits to fine moving detail when an edit takes some
  changes a tile that small for real. On 30 px tiles and more the same encoder passed. The owner's
  decision (2026-11-27): the finer grids need 30 px tiles, and lose 1080p at 96, rather than keep a
  grid that can call an untouched tile changed. The 32x18 default keeps its behaviour on every size. Three choices and not any
  number: each is a floor that was measured.
- **The grid and the floor need `--expect-changed`.** Without it neither is used, so either is
  refused, as is a grid outside the three.
- **Not measured: hardware encoders** (NVENC, Quick Sync, VAAPI, VideoToolbox, AMF; this machine
  has none), libaom-av1 and libvpx-vp9 at their slower "good" settings, 10-bit and HDR pictures.
  A clip that passes the floor untouched is a reason for `--change-floor`, and its numbers a
  reason to add a row here. The colour tweak (brightness +0.03, saturation 1.15) is not found on
  any grid, as the limit of the tiles says: `similarity` is the row for a faint change over the
  whole picture.
- **A 96x54 frame costs more.** Each frame is 15,552 bytes instead of 1,728 and a changed frame's
  mask holds up to 5,184 bits: an hour at 30 fps in which every frame changed is about 70 MB of
  masks (10 MB at 32x18).

## After 4.20.1 — a caller's subtitle times, colours and LUTs are read in 0-9 (#765)

Python's `str.isdigit()` and an `re` pattern's `\d` take full-width and other Unicode digits;
ffmpeg's SRT reader, `av_parse_color()` and `lut3d`'s .cube reader take 0-9 only. Where this tool
reads a caller's text that ffmpeg then reads too, the two disagreed on one file.

- **A line of digits outside 0-9 before an SRT timing line is cue text, not the next cue's
  index.** `srt_blocks()` took "１２３" for an index (`isdigit()`) and dropped it, so a cue whose
  text was only those digits lost it in every copy the tool writes (`--offset`, `--max-lines`,
  the ASS route) while the result said `cues: 2`, `verified: true`. ffmpeg keeps it as text;
  the index test and `_SRT_CUE_START` are now ASCII (`[0-9]`, `re.ASCII`).
- **An SRT timing line written in other digits is refused, `kind: input`, before any command, dry
  runs included, with the hint to write the times in ASCII digits.** ffmpeg refuses such a file
  ("Invalid data found when processing input") when the first timing line is one, and burns the
  line as the previous cue's text when a later one is; neither is a reading the caller meant, and
  parse_srt() could read the times (`float()` takes those digits too) only by disagreeing with
  ffmpeg. The tool follows its rule for a timing line it cannot read (`parse_srt()`'s "cannot read
  the timing line", `kind: input`), not #414's rewritten copy: a copy would burn times ffmpeg
  would never have read from the caller's file. `srt_file_blocks()` is the one reader of the
  caller's file for `parse_srt()` and `srt_timings_shared_grammar()`, so caption.py's first
  track and each extra `--mode mux` track meet it before any command; `_SHARED_SRT_TIMING` is
  `re.ASCII` too. render.py's captions and waveform.py's `--srt` pass caption.py's refusal on as
  `kind: input`: in a dry run before any command, in a real run when their caption stage runs,
  after the stages before it, as for any refusal of caption.py's.
- **`--color` with an alpha in other digits and a .cube LUT whose size or rows are in other digits
  are refused, `kind: input`, as other text that ffmpeg cannot read there is.** `red@0.` followed
  by a full-width 5 passed `validate_color()` and failed in ffmpeg after a dry run that had
  completed; `refuse_bad_cube()` counted `LUT_3D_SIZE` and rows in those digits, which `lut3d`
  refuses. `_COLOR_TOKEN_RE` is `re.ASCII`; the cube check takes `[0-9]+` and ASCII rows.
- **Left as they are, by decision:** a `--text` cue file is this tool's own grammar, read by
  `parse_time()` and converted before ffmpeg sees it (the SRT it writes is in 0-9), so
  `TIME_RE`, `DROP_FRAME_RE`, `DROP_FRAME_LABEL` and `DROP_FRAME_CLOCK` keep taking any digit,
  and a full-width cue reads as the caller wrote it. `SRT_TIMING_RE` and `TIMING_ONLY_RE` only
  recognise an SRT given as `--text` to refuse it; made ASCII, a full-width SRT would pass and be
  burned line by line as auto-timed text. `_VTT_INLINE` strips WebVTT tags ffmpeg's WebVTT reader
  drops whatever digits they hold, so its wider `\d` agrees with ffmpeg. Numbers converted with
  `int()`/`float()` before they reach ffmpeg (argparse options, `--allow-silent`,
  `FFMPEG_SKILL_ENCODE` quality, a project's width and height, `--rect`) reach it in 0-9 and are
  not refused.
- Code: `_common.asr.srt_blocks()`, `_common.asr.srt_file_blocks()`, `caption._SHARED_SRT_TIMING`,
  `_common.color._COLOR_TOKEN_RE`, `color.refuse_bad_cube()`. Tests (tests/test_contract.py):
  `test_a_cue_of_full_width_digits_is_text_as_ffmpeg_reads_it`,
  `test_a_timing_line_in_other_digits_is_refused_before_ffmpeg_runs`.
