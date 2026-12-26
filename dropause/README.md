# Dropause

[Français](README.fr.md)

**Dropause removes the silences from videos where someone talks.** Drop a video, check the cuts, export. Everything runs on your computer.

### [Download for Windows](https://github.com/zayqode/apps/releases/download/dropause-v1.0.0-beta.1/Dropause_1.0.0_x64-setup.exe)

Beta, 53 MB, Windows 10 or 11 (64-bit).

![Sound of the same video before and after: 53 seconds become 31 seconds](images/before-after.png)

*A demo video before and after Dropause. The yellow parts are the silences it removed.*

## What you can do

- **Drop one or several videos.** Dropause finds the voice and marks the silences.
- **Choose a pace:** Gentle, Normal or Tight, or set the durations yourself.
- **Check before you export.** Play the result, and click a yellow area to keep that silence.
- **Keep laughter, music and noises** with one switch, if you want them.
- **Export an MP4** of each video, or join them into one.

Your original videos are never changed. No account, no watermark, no length limit.

![The cuts of a video in Dropause](images/cuts-en.png)

![Several videos in Dropause](images/list-en.png)

## Install

1. Download the installer and open it.
2. Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.

Windows shows this message because Dropause is not signed: a signing certificate is a paid service. Only download Dropause from this page. If Smart App Control is turned on in Windows 11, it can block apps that are not signed, without offering a way to continue.

To remove Dropause, use **Settings > Apps** in Windows.

## Good to know

- This is a **beta**. Dropause can also create a timeline for DaVinci Resolve and Premiere Pro, but this has not been verified in those programs yet.
- Dropause removes silences. It does not remove "um" or repeated sentences.
- If a video has several audio tracks, only the first one is used.

## Privacy

Your videos stay on your computer. Dropause does not send them anywhere.

## Licence

Dropause is free for personal and commercial work, all rights reserved: see the [licence](LICENSE.txt). The videos you make with it are yours.

Dropause runs [FFmpeg](https://ffmpeg.org), a separate program under the LGPL version 3 licence. Its source code is attached to each [release](https://github.com/zayqode/apps/releases). Speech is detected by [Silero VAD](https://github.com/snakers4/silero-vad), under the MIT licence. All the licences are installed with the app, under **About**.
