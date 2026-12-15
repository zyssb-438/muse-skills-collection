# Demo gallery — audio

Detail for the [demo gallery](docs/demos.md), which states how to read the previews. Commands run from the repository root; previews are the committed GIFs in `docs/demos/`.

## Audio

### Filler words cut from real speech (AI-generated footage)

![Filler words cut from real speech (AI-generated footage)](docs/demos/filler_en.gif)

```bash
python3 scripts/silence.py demos/out/filler_en_talk.mp4 --filler --words demos/footage/ai_talk_en.words.json --margin 0 --preset veryfast -o demos/out/filler_en_after.mp4
```

**Look for:** "Hey, er, hello there. Well, um, good morning." Right is silence.py --filler: the er and the um are gone and the sentence plays straight through.

### Pauses tightened, more room left after a sentence (AI-generated footage)

![Pauses tightened, more room left after a sentence (AI-generated footage)](docs/demos/pauses_en.gif)

```bash
python3 scripts/silence.py demos/out/pauses_en_talk.mp4 --words demos/footage/ai_talk_en.words.json --threshold -30 --min-silence 0.2 --sentence-min-silence 0.3 --margin-lead 0.1 --margin-tail 0.15 --sentence-margin-tail 0.3 --preset veryfast -o demos/out/pauses_en_after.mp4
```

**Look for:** "Hey, er, hello there. Well, um, good morning. Hope you're having a good day." Right is silence.py with --sentence-min-silence and --sentence-margin-tail: the 1.5 s pauses after each sentence shrink to 0.4 s (0.3 s kept after the sentence, 0.1 s before the next), a pause inside a sentence would keep 0.15 s.

### Silence removal

![Silence removal](docs/demos/silence_removal.gif)

```bash
python3 scripts/silence.py demos/out/fixtures/motion.mp4 --threshold -35 --min-silence 0.4 --margin 0.1 --timemap demos/out/silence_removal_timemap.csv --preset veryfast -o demos/out/silence_removal_after.mp4
```

**Look for:** The 'after' side runs out of material and freezes: that held frame is the part of the timeline that was cut. The --timemap CSV beside it says where each kept range sits in the source and in the cut, to re-time subtitles.

### Loudness normalisation to -14 LUFS

![Loudness normalisation to -14 LUFS](docs/demos/loudness.gif)

```bash
python3 scripts/loudness.py demos/out/loudness_before.mp4 -I -14 --tp -1 -o demos/out/loudness_after.mp4
```

**Look for:** Two showwavespic plots: the quiet input on the left, the same programme brought up to broadcast level on the right without clipping.

### 5.1 to stereo downmix

![5.1 to stereo downmix](docs/demos/downmix_51.gif)

```bash
python3 scripts/audio.py demos/out/fixtures/surround.mp4 --downmix -o demos/out/downmix_51_after.mp4
```

**Look for:** Six discrete tones folded into two channels with the ITU-R BS.775 weights -- the centre and surrounds are still audible, the LFE is dropped, and nothing clips.

### Music bed with ducking

![Music bed with ducking](docs/demos/bgm_ducking.gif)

```bash
python3 scripts/audio.py demos/out/fixtures/motion.mp4 --music demos/out/fixtures/music.m4a --duck --duck-amount 12 --music-volume 0.6 --fade-out 1.5 -o demos/out/bgm_ducking_after.mp4
```

**Look for:** The bed drops by 12 dB whenever the speech-like track is active and comes back up in the pauses.

### Music bed placed at an exact time

![Music bed placed at an exact time](docs/demos/bed_start.gif)

```bash
python3 scripts/audio.py demos/out/fixtures/motion.mp4 --music demos/out/fixtures/music.m4a --music-start 2 --music-volume 0 -o demos/out/bed_start_after.mp4
```

**Look for:** The added music is absent for the first 2 seconds of the 8-second mix and comes in from there.

### Faster at the same pitch, to an exact length

![Faster at the same pitch, to an exact length](docs/demos/tempo_exact_length.gif)

```bash
python3 scripts/audio.py demos/out/fixtures/music.m4a --tempo 1.25 --sample-rate 44100 --length-samples 176400 -o demos/out/tempo_exact_length_after.wav
```

**Look for:** The bed plays 1.25x faster without its pitch moving, resampled to 44.1 kHz, and is cut at sample 176400 (4 s): the right-hand plot holds more of the bed's pulses in half the time. The result's length_samples step counts the written samples.

### External mic aligned to the camera

![External mic aligned to the camera](docs/demos/sync_mic.gif)

```bash
python3 scripts/sync.py demos/out/fixtures/motion.mp4 demos/out/fixtures/mic.wav --replace-audio --json -o demos/out/sync_mic_after.mp4
```

**Look for:** The mic was started after the camera, so its envelope begins late in its own file; after the sync the same speech sits where the camera's does. Left is the mic as recorded, right is the track that ends up on the picture -- the measured offset and its confidence are printed by the command.

### Audio rendered as a waveform video

![Audio rendered as a waveform video](docs/demos/waveform_render.gif)

```bash
python3 scripts/waveform.py demos/out/fixtures/music.m4a --style waveform --width 960 --height 540 --color 0x39ff88 --background 0x101014 --waveform-mode cline --preset veryfast -o demos/out/waveform_render_after.mp4
```

**Look for:** An audio-only file has nothing to show; showwaves draws the amplitude as it plays, and the rendered clip carries the same audio it is drawing.

### Inspect a cut on the source and edited waveforms

![Inspect a cut on the source and edited waveforms](docs/demos/cut_waveform.gif)

```bash
python3 scripts/cut.py demos/out/cut_waveform_source.wav --start 2 --accurate -o demos/out/cut_waveform_trimmed.wav
python3 scripts/waveform.py demos/out/cut_waveform_source.wav --at 2 --window 2 --width 960 --height 288 -o demos/out/cut_waveform_before.png
python3 scripts/waveform.py demos/out/cut_waveform_trimmed.wav --at 0 --window 2 --width 960 --height 288 -o demos/out/cut_waveform_after.png
```

**Look for:** The source tone gets louder at 2 s. After trimming away the quiet opening, the same cut is at 0 s on the edited audio. Each waveform PNG marks the cut on its own timeline.

### Audio episode as a shareable audiogram

![Audio episode as a shareable audiogram](docs/demos/audiogram.gif)

```bash
python3 scripts/background.py --width 960 --height 540 --gradient '#101014:#2a1846' --duration 1 -o demos/out/audiogram_plate.mp4
python3 scripts/waveform.py demos/out/fixtures/music.m4a --image demos/out/audiogram_plate.png --width 960 --height 540 --position strip --vis-height 0.3 --color 0x39ff88 --title 'Episode 12' --text demos/out/audiogram_cues.txt --preset veryfast -o demos/out/audiogram_after.mp4
```

**Look for:** The same track as the waveform demo, this time over a still plate with the episode title and burnt-in captions -- one waveform.py --image call (or render.py --template audiogram). The picture is generated by background.py: nothing was downloaded and no cover art was invented.

### An accurate cut to Matroska audio

![An accurate cut to Matroska audio](docs/demos/matroska_audio_cut.gif)

```bash
python3 scripts/cut.py demos/out/fixtures/music.m4a --start 1 --end 4 --accurate -o demos/out/matroska_audio_cut_after.mka --json
```

**Look for:** The left waveform shows the source. The right shows the selected three seconds, verified as FLAC audio in a .mka file.

### Speech-aware silence removal keeps the breaths

![Speech-aware silence removal keeps the breaths](docs/demos/silence_speech_aware.gif)

```bash
python3 scripts/silence.py demos/out/silence_speech_aware_breathy.mp4 --threshold -35 --min-silence 0.2 --margin 0.1 --list --json
python3 scripts/silence.py demos/out/silence_speech_aware_breathy.mp4 --threshold -35 --min-silence 0.2 --margin 0.1 --preset veryfast -o demos/out/silence_speech_aware_naive.mp4
python3 scripts/silence.py demos/out/silence_speech_aware_breathy.mp4 --threshold -35 --min-silence 0.6 --speech-aware --list --json
python3 scripts/silence.py demos/out/silence_speech_aware_breathy.mp4 --threshold -35 --min-silence 0.6 --speech-aware --preset veryfast -o demos/out/silence_speech_aware_after.mp4
```

**Look for:** A 0.25 s breath sits inside a sentence and a 1 s pause sits between sentences. Left uses a --min-silence low enough to catch the breath too, so plain detection cuts both; right is --speech-aware at the ordinary --min-silence -- its finer 0.12 s floor still measures the breath, but the breath is shorter than --min-silence so it is kept, and only the real sentence-boundary pause is cut.

### Korean filler words cut by the built-in list

![Korean filler words cut by the built-in list](docs/demos/filler_korean.gif)

```bash
python3 scripts/silence.py demos/out/filler_korean_speech.mp4 --filler --words demos/out/filler_korean_words.json --filler-list --json
python3 scripts/silence.py demos/out/filler_korean_speech.mp4 --filler --words demos/out/filler_korean_words.json --margin 0 --preset veryfast -o demos/out/filler_korean_after.mp4
```

**Look for:** Five timed words, two of them the hesitations 음 and 어 (the low hum). Right is silence.py --filler with the transcript's language read as Korean: both hesitations are gone, and 음악은 (music), which starts with the same syllable, stays -- a filler matches a whole word, never a prefix.
