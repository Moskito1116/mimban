# Changelog

## 0.1.12-beta (2026-12-17)

- Changed “Even out loudness” (clip menu, sound properties): the clip gets the level of films on the internet (about −14 LUFS, up to 400%). One loud moment in the file no longer blocks it – the limiter turns it down. Clip properties → Sound.
- Added a limiter at the output of the preview and the export: sound that would go over full scale (a clip turned up, several tracks at once) is turned down for a moment instead of distorting. Below full scale it changes nothing.
- Added a hint for a quiet clip: when the clip playing is much quieter than typical films (below about −20 LUFS), a notice with an “Even out” button appears once per file. Timeline → playback.
- Changed the loudness measurement: it is counted once per file from the preview sound already made, so a long file is measured in seconds instead of minutes.
- Fixed the measurement of decoding on the graphics card: every interface was turned down over the format of the frames, so preview copies were always made on the processor (log of 18.12, GTX 960, HEVC 10-bit). Earlier results are measured again.
- Changed the “1/2” and “1/4” preview quality: a file the graphics card decodes and plays smoothly plays from the original, with no copy made. A copy is made when the original does not keep up – then at once. Under the preview → quality list.
- Fixed asking for a preview copy: the file is no longer read and described in the log a second time.

## 0.1.11-beta (2026-12-17)

- Added pictures straight from the film: a file the window does not play by itself (e.g. HEVC in MKV) shows and plays its picture at once at any place, without waiting for the preview copy. The copy goes on being made in the background. A moving cursor shows keyframes on the way. Sequence preview.
- Added pictures straight from the film in the “Źródło” preview: a file without a ready copy can be watched, played with sound and given a range at once. When the copy is ready, the preview moves over to it at the same place.
- Changed the start of playback of a file without a copy: while the cursor stands, the program already has the next frames of the place ready, so “Odtwórz”, resuming after a pause and the next frame work without waiting. Sequence preview and “Źródło”.
- Changed the preview copy of long files: it is made in pieces of about 2 seconds instead of 30. After a jump to another place of the film the picture and playback are available soon after the click, without waiting for a whole half-minute piece. Sequence preview.
- Added a decoding measurement: with the first file of a kind the program checks whether the graphics card decodes it faster than the processor, and uses the faster way for preview copies. The result is in the log.
- Changed the order of background work: the thumbnails of a film on the timeline are made at the lowest priority and do not slow the preview copy down.
- Extended the log: the picture and sound of every file, how fast the preview copy is made compared with the length of the film, the time from a click to the picture, and the processor load during background work.
- Changed saving of the project, the settings and the recovery copy: the data reaches the disk first and the old file is never removed before it is replaced. A crash, a power cut or a file briefly locked by an antivirus or OneDrive no longer leaves an empty or cut-off project.
- Changed closing of the program: ffmpeg and speech recognition end together with the program, also when it is closed by the Task Manager or by an error. They no longer stay in the background, take the processor or lock files in the cache folder.
- Sped up work with many clips: “Select all” with 600 clips takes several times less time, and moving many selected clips about half as long. Timeline.
- Fixed the English messages about adding files: they point to the “Add files” button, as it is labelled in the window.
- Default preview volume changed from 80% to 100%: the sound of a film has the same level as in the file and in players. A volume saved earlier is set to 100% once. Export is not affected. Top bar of the window → volume slider.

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
