# neoaudioscope

**Version 1.1.1** &nbsp;·&nbsp; One HTML file &nbsp;·&nbsp; Works offline &nbsp;·&nbsp; No installation

neoaudioscope shows you what is inside a sound. Load a music file, a voice recording or a
video, and the page draws the sound in real time: the frequencies, the levels, the stereo
image and the loudness.

It is a measurement tool, not an art toy. Every display gives you information you can read
and trust.

---

## Start in 30 seconds

1. Download `neoaudioscope-v1.1.1.html`.
2. Double-click it. Your web browser opens it.
3. Push **Open** and select an audio or a video file.

That is all. There is nothing to install and nothing to sign in to.

> **Your files stay with you.** The page does not send anything anywhere. It has no
> internet connection, no accounts and no tracking. You can disconnect from the network
> and it works the same.

---

## What you can load

| Type | What happens |
|---|---|
| Audio file (MP3, WAV, FLAC, M4A, OGG…) | Plays and analyses the sound |
| Video file (MP4, MOV, WebM…) | Uses the sound track only. No picture is shown |
| Microphone or line input | Analyses live sound. Push the **Live Input** button |

You can also drag a file from your desktop and drop it on the window.

For live input, the output stays silent. This prevents the howling sound that happens when
a microphone hears its own loudspeaker.

On a phone with Bluetooth headphones, Live Input puts the headphones into call mode,
which has lower sound quality. This is how phones work when the microphone is on. The
headphones return to full quality when you stop Live Input.

---

## The displays

You can show any of these, one at a time or many together.

### Spectrum
The classic curve. It shows how loud each frequency is, from deep bass on the left to high
treble on the right. A small circle marks the strongest frequency and names the musical
note. Move your pointer over the graph to read any point, and the resolution at that
frequency.

**Use it to:** find a boomy bass note, see if a mix is too bright or too dull, identify a
hum.

### Spectrogram
The same information, but drawn against time. The picture scrolls from left to right, and
colour shows the level. Bass is at the bottom, treble at the top.

**Use it to:** see the shape of a song, find clicks and noises, watch a drum pattern.

### Third octave
31 bars, the same standard bands used on hardware analysers. You can switch to 10 wider
bars, and you can apply A or C weighting, which makes the display follow how human ears
hear.

**Use it to:** compare rooms and speakers, do simple acoustic checks.

### Oscilloscope
The raw shape of the wave. A trigger holds the picture still so it does not shake.

**Use it to:** see distortion and clipping, check the attack of a drum, look at the
difference between the two channels.

### Stereo field
A goniometer: the two channels drawn against each other.

- A tall vertical line means mono.
- A wide cloud means a broad stereo image.
- A flat horizontal line is a warning. The channels fight each other, and the sound can
  disappear on a mono speaker.

### Phase & balance
Three bars and a history line:

- **Correlation** — how well the two channels agree. Green is safe, red needs attention.
- **Balance** — is the sound louder on the left or on the right?
- **Width** — how wide the stereo image is.

### Levels
The meters an engineer watches. Each channel shows the peak level and the average (RMS)
level, with a hold line for the highest value and a red indicator if the sound clips.

**Use it to:** set a safe recording level, find where a track is too hot.

### Loudness
How loud the material feels to a person, not to a meter. It shows the momentary value, the
short-term value, the integrated (whole programme) value and the loudness range. You can
set a target, for example −14 LUFS for streaming services or −23 LUFS for broadcast.

**Use it to:** check that a podcast, a video or a master is at the correct loudness.

### Readout
All the numbers in one list: peak and average levels, the strongest frequency with its
musical note, the tone colour (centroid and flatness), the crest factor, the loudness, an
estimate of the tempo in beats per minute, and the settings in use.

---

## Arrange the workspace

neoaudioscope is modular. Build the view you want.

- **Change a display** — use the menu at the top left of each panel.
- **Split a panel** — the second button divides it left and right, the third button divides
  it top and bottom.
- **Make one panel large** — push the fourth button. Push it again to return.
- **Close a panel** — push the × button.
- **Change the sizes** — drag the line between two panels. Double-click that line to make
  the two panels equal.
- **Panel options** — push the gear button to show the settings for that display only.

### Layout presets

| Preset | For this work |
|---|---|
| Full suite | All nine displays at the same time |
| Spectrum work | Frequency analysis in detail |
| Stereo check | Stereo image and phase |
| Loudness | Levels and loudness for delivery |
| Waveform | The wave shape and the stereo field |
| Single panel | One large display |

### Themes

Six skins: Chartreuse slate (the default), Deep blue, Blueprint (light), Phosphor (green screen), Ember (warm)
and High contrast. Press the number keys 1 to 6 to change between them.

---

## Controls

| Control | Function |
|---|---|
| Play / Pause / Stop | Transport for the loaded file |
| ↻ | Play the file again and again |
| Position bar | Move to any point in the file |
| Speaker button | Silence the output. The analysis continues |
| Gear button | Analyser settings |
| ? button | Help |

### Keys

| Key | Function |
|---|---|
| Space | Play or pause |
| ← → | Move 5 seconds |
| M | Silence the output |
| R | Clear all hold values and loudness |
| 1 – 6 | Select a theme |
| Esc | Close a window |

---

## Frequency detail that follows your ears

Human hearing is very sensitive to small pitch changes in the bass, and less sensitive to
them in the treble. The frequency axis follows this: one octave takes the same width
everywhere. In the bass, 10 Hz can be many pixels wide. In the treble, 100 Hz can be one
pixel.

neoaudioscope adjusts its analysis to match. For each part of the axis it uses a different
analysis window:

| Frequency | Window (samples) | What you get |
|---|---|---|
| Below 50 Hz | 32768 | Notes 1–2 Hz apart show as separate peaks |
| 50 – 200 Hz | 16384 | |
| 200 – 500 Hz | 8192 | |
| 500 – 2000 Hz | 4096 | |
| 2 – 5 kHz | 2048 | |
| 5 – 10 kHz | 1024 | |
| 10 – 15 kHz | 512 | |
| 15 kHz and above | 256 | Reacts in a few milliseconds |

Between these ranges, the window size changes smoothly, so there are no steps in the curve.
The Spectrum, the Spectrogram, the Third octave display and the peak readout all use this
analysis.

Two results to know:

- **The bass reacts more slowly than the treble.** A long window collects more audio before
  it shows a change. This is the cost of fine bass detail.
- **Noise looks different from a fixed analyser.** A steady tone shows at its correct level
  at all frequencies. Broadband noise shows a little higher at high frequencies, so pink
  noise now shows almost flat. You will need the Tilt option less often.

---

## Analyser settings

The gear button opens the settings that apply to all panels.

- **Smoothing** — how much the display calms down movement.
- **Top and bottom of scale** — the level range of the graphs. The top is 0 dB at
  start, which is full scale, and the bottom is −100 dB.
- **Highest frequency** — how far to the right the graphs go.
- **Loudness target** — the reference line in the Loudness panel.
- **Render quality** — decrease it if an old computer becomes slow.

---

## Speed

neoaudioscope calculates the sound one time for each frame and shares the result with all
panels. A panel that you cannot see does no work. The largest analysis windows update less
often, because they already contain a lot of earlier audio. On a normal laptop, six panels
draw in 3 to 6 milliseconds, which leaves the computer free for the rest of its work.

---

## Two honest limits

- The loudness values use a K-weighting filter to the ITU-R BS.1770 method, but the
  calculation is an approximation. Use the values to compare material, not for a legal
  compliance report.
- The peak value is a sample peak. A true peak can be a little higher.

---

## What you need

Any recent browser: Chrome, Edge, Safari or Firefox, on a computer, a tablet or a phone.
The file format support comes from the browser. If a file does not play, the status bar
tells you.

---

## Version history

### 1.1.1
- Phones with Bluetooth headphones: file playback now asks the phone for a media
  playback session. The headphones stay in full-quality stereo mode, not in the
  low-quality call (headset) mode.
- Only Live Input uses a recording session. When you stop Live Input, the headphones
  return to full quality.

### 1.1.0
- The top of the graph scale is now 0 dB (full scale) at start. Before, it was −6 dB,
  so the loudest peaks went off the top of the graph.

### 1.0.10
- Chartreuse slate theme: the greys are now neutral grey, with no blue tint. Each grey
  keeps the same brightness, so contrast does not change.
- Chartreuse slate theme: the warning colour is now amber #ffaa00, with the same
  saturation and lightness as the chartreuse, blue and red.

### 1.0.9
- Chartreuse slate theme: one blue (#00aaff) and one red (#ff0000) everywhere. Both have
  the same saturation and lightness as the chartreuse, so the three colours look equally
  strong. Blue shows the left channel and the main curves. Red shows the right channel
  and clipping.
- In this theme the record dot on the Live Input button uses the same red.

### 1.0.8
- The Graphite theme is now named **Chartreuse slate**.
- In this theme, the meters, the Third octave bars, the Loudness value and the
  correlation bar use the same chartreuse (#ccff00) as the Open button.
- The spectrogram colour scale in this theme goes from dark grey through slate to
  chartreuse.
- Browser dark modes and high-contrast modes can no longer change the colours of the
  displays.

### 1.0.7
- The Full suite layout now shows all nine displays. Third octave, Oscilloscope and
  Phase & balance were missing.
- The Loudness panel shows its values in two columns when the panel is short, so no values
  are hidden.

### 1.0.6
- Adaptive frequency detail: the analysis window changes smoothly from 32768 samples in the
  bass to 256 samples in the treble. Bass notes only 1–2 Hz apart now show as separate
  peaks, and the treble reacts faster.
- The FFT size setting is removed, because the size is now set automatically for each
  frequency.
- The Spectrum pointer readout shows the resolution at the pointer.
- The Readout shows the resolution and the window length at the peak frequency.

### 1.0.5
- On narrow screens (380 px and less), the time shows below the position bar, in the same row. This makes the position bar longer and easier to use.

### 1.0.4
- The top bar now has two rows. The first row has the file and input buttons, the layout and theme menus, settings and help. The second row has the play controls, the position bar, the time and the volume.
- The play-control row always stays on one line, at all window widths.

### 1.0.3
- The page tells browser dark modes and dark-mode extensions that it is already dark. This stops them from changing the colours of the buttons.

### 1.0.2
- The welcome window at start is removed. The workspace opens directly.
- The **Open file** button is now **Open**.
- The **in** button is now **Live Input**, with a red record dot.
- Graphite theme: confirm buttons use a lime accent (#ccff00).
- The volume button uses a flat speaker icon that matches the interface.

### 1.0.1
- New name: neoaudioscope. The browser tab shows the name only.

### 1.0.0 — first release
- Nine displays: spectrum, spectrogram, third octave, oscilloscope, stereo field,
  phase & balance, levels, loudness and readout.
- Modular workspace: split, resize, maximise and close any panel.
- Six layout presets and six themes.
- Audio files, video files (sound only) and live input.
- Loudness to the ITU-R BS.1770 method, with momentary, short term, integrated and range
  values.
- Peak and RMS meters with hold and clip indication.
- Tempo estimate, musical note detection and spectral descriptors.
- One file, offline, no libraries.
