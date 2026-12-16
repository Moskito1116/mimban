# Changelog

## 0.1.10-beta (2026-12-16)

- Order of preview copies of several files: the file shown in the preview goes first, and the copy of another file waits after the piece it is making. Until now the second file waited until the copy of the first one was finished. Sequence preview.
- “Full” quality on a computer without encoding on the graphics card: playback goes on from the preview copy, and when paused the frame of the film is shown at full resolution. No full-quality copy is made. Sequence preview → “Preview quality” list.
- The full-quality copy (on a computer with encoding on the graphics card) is made in the background and does not hold up the preview copies of other files.

## 0.1.9-beta (2026-12-15)

- Changed how the preview copy of long files the window cannot play by itself (e.g. HEVC, MKV) is made: in pieces of about 30 s, from the cursor on, and every finished piece plays at once. Until now the preview stayed empty until the whole copy was finished. Sequence preview.
- Added a standing picture for the places of a film whose piece of the preview copy is not made yet. The picture under the cursor is read straight from the film, so cut points can be set as soon as the file is added. Sequence preview.
- File preparation: a new file is read as soon as it is added, also while the preview copy of another file is still being made. Until now, on computers with fewer than 12 processor threads, the next file waited for the copy of the one before it.
- Full-quality copy: it is not made for a file removed from the project and stops when the quality is changed from “Full” to another one. Until now it could load the processor until the program was closed. Sequence preview → “Preview quality” list.
- Faster sound preparation: the waveform on the timeline is computed from the preview sound, not from the file decoded a second time.
- Added a list of speech recognition files with sizes and checkboxes: engine, fast model, more exact model, speakers, NVIDIA card. Both models can be downloaded at once and switched without downloading. “Captions” → “Recognise speech” and “Options” → “Speech recognition”.
- Added to the log: how long the timeline takes to follow the mouse wheel, and how long a standing picture takes to be read from the film.

## 0.1.8-beta (2026-12-13)

- Preview playback at cuts: the picture of the next clip is made ready before the cut and comes without a pause. Until now the picture stood for 0.1 to 0.5 s after a cut within the same file.
- MP4 files with a damaged structure, for example with data added after the end, are read: the preview uses the original file as soon as it is added, without waiting for a preview copy.
- The full-quality copy is made after the preview copy, not at the same time. Until now both were made at once and the picture of a long file came later.
- Captions can be loaded from .txt and .sub text files in the MicroDVD, MPL2 and TMPlayer formats, and from .txt files written as SRT. “Captions” tab → “Load captions from a file”.
- The export page shows an estimated file size for automatic bitrate. The estimate gets better after every export with automatic bitrate.
- “Captions” tab → “Look”: the label “Highlight colour” no longer lies over its colour field, and the name of the chosen list item ends before the arrow.
- Preview loudness of files with multichannel sound, for example 5.1: the sound is mixed down to stereo the same way as in the export and in media players. Until now the preview of such a file was about 8 dB quieter than the exported film. Sequence preview and source preview.
- Moving a picture from an image file: the picture follows its frame while it is dragged. Until now only the frame moved and the picture jumped when the mouse button was released. Sequence preview → frame of the selected clip.
- The track volume slider dragged with the mouse stops at 100% between 93% and 107%, which makes it easy to return to the original volume. The arrow keys change the volume by 1%. Timeline → track header.
- Added the note “1/2 for now, full copy N%” next to the preview quality list. It is shown while the “Full” quality still uses the half-height copy because the full-quality copy is being made. Sequence preview → “Preview quality” list.
- Playback start after moving to another place of a film with far keyframes: the preview starts at once from the preview copy, and the original takes over when it is ready. Until now the picture stuttered for the first seconds. Sequence preview, “Full” quality.

## 0.1.7-beta (2026-12-10)

- The preview is sharper when the picture is shown smaller than it is in the file.
- The “Drop to add” field has the colours of the program, not a green background.
- The “Blending” list is off on the lowest video track, because there is no picture under the clip there.
- Fixed the “Speech recognition” window: the “Second language” field stays hidden until “The recording has a second language” is checked.
- The Polish texts of the list of changes are written in plainer language.

## 0.1.6-beta (2026-12-09)

- Speed that changes within a clip: the “Speed %” row of the keyframe panel.
- Blending of layers: multiply, screen, overlay.
- “Remove silence…” in the “Edit” menu: the program finds the silent stretches, shows a list and removes only the ones you check.
- Markers with names and “Copy chapters” for the description of a film.
- Safe zones of TikTok, Reels and Shorts in the preview.
- The window remembers its size, its place and whether it was maximised.
- The program checks the free room before it moves the cache.
- “Look for updates” shows “Checking…” at once; the “Versions” choice is gone from “Updates”.

## 0.1.5-beta (2026-12-09)

- The cache in a folder you choose: “Options” → “Cache” → “Change folder” moves all of it.
- The list of changes follows the language of the program.

## 0.1.4-beta (2026-12-09)

- After it starts, the program asks whether to download a new version and shows what changed.
- “Look for updates” always shows the result.

## 0.1.3-beta (2026-12-08)

- A list of changes in “Options” → “Updates”.
- After it downloads a new version, the program asks to restart.

## 0.1.2-beta (2026-12-07)

- The program downloads FFmpeg by itself when it is missing.

## 0.1.1-beta (2026-12-07)

- The program checks for new versions and can update itself.

## 0.1.0-beta (2026-12-07)

- First beta version.
- Keyframes: select several at once, copy, and paste.
- Captions: a background behind the spoken word.
- Track lock, freeze frame, and your own keyboard shortcuts.
