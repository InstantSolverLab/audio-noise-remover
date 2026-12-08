# Audio Noise Remover

Remove background noise, hiss and hum from voice recordings, privately, right in your browser. It works offline and nothing is ever uploaded.

**Use it now:** [instantsolverlab.github.io/audio-noise-remover](https://instantsolverlab.github.io/audio-noise-remover/)

You don't need to install anything or know your way around GitHub. Open the link in any current browser (Chrome, Edge, Firefox or Safari), drop in a recording and download the cleaned version.

---

## Why use it

- **Private:** your audio is processed on your own device. The page is locked so it can't connect to the internet at all, so your recordings never leave your computer.
- **Works offline:** everything, including the AI models, is built into one HTML file. Once the page has loaded you can disconnect and keep working.
- **Free:** no account, no subscription, no watermark and no limits on how many files you clean.
- **Open source:** MIT licensed. Read it, change it or host it yourself.

## What it can clean up

- Fan, air-conditioning and computer noise
- Hiss and static
- Electrical hum from power and lighting (50 Hz or 60 Hz, found automatically)
- Low rumble from wind, traffic and desk bumps
- Steady background noise under music, instruments or nature recordings

## Supported files

- **Audio:** WAV, MP3, M4A, OGG, FLAC
- **Video:** MP4, MOV, WEBM. The sound track is cleaned, and you get the cleaned audio back to put into your video editor.
- **Length:** recordings up to about 90 minutes. Split anything longer into parts.

## How to use it

1. **Open the app** at the link above, or open the HTML file from this repository in your browser.
2. **Add your recording.** Drop an audio or video file onto the box at the top, or click the box to choose one. The app shows the file's length, whether it's mono or stereo, and its waveform.
3. **Pick what's in the recording** (see the table below). For speech, keep **Voice (Best)**.
4. **Adjust the settings** if you want to: strength, electrical hum, low rumble and volume.
5. **Click Clean up audio.** A progress bar shows how far along it is and roughly how much time is left.
6. **Listen and compare.** Press play, then switch between **Original** and **Cleaned** to hear the difference at the same moment. **Removed noise** plays only what was taken out, which should be hiss and hum, not words.
7. **Download.** Choose a format and sample rate, then click **Download cleaned audio**. The file keeps its original name with "(cleaned)" added.

If you change a setting after cleaning, the **Clean up audio** button lights up. Click it again to hear the new result.

## Settings

| Setting | What it does |
|---|---|
| **Voice (Best)** | For speech: podcasts, voice-overs, video calls and interviews. Uses two AI speech models together. |
| **Voice, gentler** | One lighter AI model. Try it if the best mode changes the voice too much. |
| **Any sound** | For music, instruments and nature recordings. It learns what the noise sounds like from a quiet part and removes it everywhere. |
| **Strength** | In the voice modes, 100% is the full clean-up, and lower settings blend some of the original back in for a more natural sound. In **Any sound**, it sets how much the noise is lowered. |
| **Electrical hum** | **Find and remove it** (the default) detects the hum for you. You can also force **60 Hz** (North America) or **50 Hz** (most other countries), or leave it alone. |
| **Cut low rumble** | Removes wind, traffic and desk bumps. On by default. |
| **Volume** | Keep it as it is, or set the loudness for where it's going: YouTube and streaming (−14 LUFS), podcast (−16 LUFS), quieter speech (−19 LUFS), or as loud as possible without clipping. |

### Using "Any sound"

Drag across a part of the waveform that has **only background noise**, with no voice or music. The app uses that section as the noise sample. If you don't select anything, it uses the quietest parts of the recording automatically.

## Listening and the waveform

- After cleaning, the cleaned waveform appears in teal on top of the original in grey.
- **Click** anywhere on the waveform to jump there.
- **Drag** over a section and tick **Loop the selected part** to replay it while you adjust settings.
- **Keyboard:** press **A** to switch between Original and Cleaned, and **Space** to play or pause.
- The summary under the player shows how much the background noise dropped, which hum was removed, and the final loudness.

## Download options

| Format | Sample rate |
|---|---|
| WAV 16-bit | 48 kHz (best for video) |
| WAV 24-bit (default) | 44.1 kHz (music, podcasts) |
| WAV 32-bit float | Same as the original |

**Cleaning a video?** Download the cleaned audio, then replace the video's sound with it in your video editor. The cleaned audio lines up exactly with the original.

## Using it fully offline

- **From the website:** open the link once and the whole app is loaded. You can then disconnect from the internet.
- **Keep your own copy:** save the page with **Ctrl + S** (**Cmd + S** on a Mac), or download the HTML file from this repository. Double-click it to open it in your browser at any time, with no internet needed.

## Host it yourself

The app is a single, self-contained HTML file with no build step and no dependencies to install. Put it on any static host, such as GitHub Pages, Netlify or your own server, or just share the file.

## Credits

Audio Noise Remover is built on these open-source components, which are bundled inside the HTML file along with their licence notices:

- **GTCRN** speech enhancement model, MIT License, Copyright (c) 2024 Rong Xiaobin. WebAssembly build by sapphi-red (MIT).
- **RNNoise**, BSD 3-Clause, by the Xiph.Org Foundation, Mozilla and Jean-Marc Valin. WebAssembly build by Shiguredo Inc. (Apache-2.0).
- **pffft** FFT library, BSD-style licence (FFTPACK/UCAR).

## License

MIT License. Copyright (c) 2026 Instant Solver Lab.

See the licence header at the top of the HTML file for the full text, and the end of the file for the third-party notices.
