# Mimban Clip Snapper

A small video editor for Windows. Cut clips, add captions, and export.

## What it does

- Cut and arrange video and audio on a timeline with several tracks.
- Show 2 or 3 videos side by side.
- Crop, move, and resize the picture. Use keyframes to change it over time.
- Turn speech into captions on your own computer. Edit the text, timing, and look.
- Build a sequence from chosen lines of speech in the transcript of a file.
- Match recordings from several cameras by sound and switch between them with keys 1–9.
- Find the beat of music and snap clips to it.
- Export video, one or more sequences at once, with a preview of each. You can set a maximum file size.
- Export in H.264, HEVC, or AV1.
- Export a sequence for Premiere Pro, with its captions.
- Choose a skin, the interface scale, the text size, and colours for seven kinds of colour vision.
- Work in English or Polish.
- Update itself when a new version is here.

Clip Snapper never changes your original files.

## Light and portable

- The program is one file of about 12 MB. There is no installer.
- The first time you start it, it offers to download FFmpeg (about 114 MB). It needs FFmpeg to read and export video.
- To move it, copy its folder. To remove it, delete the folder.
- It keeps its cache, logs, and downloads in that folder.
- It keeps one small settings file in `%LOCALAPPDATA%\Mimban`.

## How it is built

- The program is written in Go.
- The window shows a web page made with plain HTML, CSS, and JavaScript. Windows draws it with WebView2.
- The page talks to the program over a private connection on your computer.
- FFmpeg reads, previews, and exports video. It is a separate program in the `bin` folder.
- Speech recognition uses whisper.cpp and sherpa-onnx. The program downloads them the first time you use captions.

## What you need

- Windows 10 or 11, 64-bit.
- An internet connection the first time, to download FFmpeg.

## In this repository

- `ClipSnapper.exe` is the program.
- `update.json` tells the program which version is the newest.
- `CHANGELOG.md` lists what changed in each version.
- `src/src.zip` is the source code.
- `docs/README.md` is the full manual, in Polish.
