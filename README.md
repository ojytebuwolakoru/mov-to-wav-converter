# MOV to WAV Converter

Extract a WAV soundtrack from MOV with Audio Extractor for Chrome. Open a local camera video, select WAV, and export stereo, 16-bit PCM audio for an editing workflow. You can keep the complete track or save a defined time range from the recording.

Download: https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github

[![Alt text](https://developer.chrome.com/static/docs/webstore/branding/image/HRs9MPufa1J1h5glNhut.png)](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)

## Camera sound ready for an audio editor

A MOV file may contain an interview, a filmed demonstration, room ambience, or a rehearsal reference. Converting MOV to WAV gives you a separate audio file that can be imported into software that accepts PCM WAV. This can be useful when you need to work on speech timing or arrange a sound alongside other material.

Before extracting, choose the passage that belongs in the next project. An interview answer may need a short lead-in. An ambience reference may benefit from a longer uninterrupted section. For an edit reference, record the same start and end points in your project notes so you can relate the audio excerpt to its source video.

The converter keeps the source sample rate and writes stereo, 16-bit PCM. The recording's existing quality determines the detail carried into the WAV.

## Export MOV audio in Chrome

1. Open the installed Audio Extractor extension from the Chrome toolbar.
2. Select **Choose a video** and open the MOV file saved on your computer.
3. Choose **WAV** under **Audio format**.
4. Optionally enable **Extract a time range** and enter the start and end in seconds.
5. Select **Extract audio**. Chrome downloads the WAV after conversion completes.

WAV uses the **Uncompressed** quality setting. You can adjust the range and extract another passage while the source remains selected. The available preview can help locate spoken cues or changes in the scene.

## Plan space for the exported audio

WAV output grows directly with duration. At **48 kHz, stereo, 16-bit**, one minute is approximately **11.5 MB** and five minutes approximately **57.6 MB**. At **44.1 kHz**, five minutes is approximately **52.9 MB**. These decimal-size estimates exclude a small file header.

The output budget is **256 MiB**, so a focused excerpt is useful for long recordings. The full input MOV must also fit within **128 MiB**. A short extraction range applies to the output duration, while the input check considers the whole video.

## Soundtrack selection and local processing

The extension processes one video at a time, on your computer, and works offline after installation. A marked default audio track is selected automatically. If the MOV has no marked default track, the first audio track supplies the export. Output is stereo.

Extraction depends on the audio codec inside the MOV. Preview playback depends on Chrome's separate codec support, so a preview warning is worth distinguishing from the outcome of an extraction attempt.

**[Open Audio Extractor in the Chrome Web Store](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)**
