<div align="center">

<img src="../../assets/icons/asup.video.svg" width="80" alt="">

# Video

**The video engine of aSup: the Video editor, conversions, and video tools for your agents.**

`asup.video` · Linux and Windows (x86_64) · ≈ 35 MB · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.video.webp" alt="Video: a launch video with its subtitles and shots on the timeline" width="900"></p>

## What it adds

- **Video editor**: edit videos in aSup, with waveforms, thumbnails, a preview player, subtitles and texts drawn into the picture, automatic colors and sound mixing.
- **Edits by ear and by eye**: silences and hesitations cut in one go, several cameras or a separate microphone lined up by their sound, cuts on the beat of the music, a blur or a text that follows a face or an object, and a check of the whole edit before you deliver it.
- **Effects**: progressive slow motion, reverse, freeze frames, sound that starts before or after its picture, masks, blend modes, word by word subtitles, camera shake taken out.
- **Reads every common format**, AV1, HDR phone videos, iPhone photos (HEIC) and camera RAW files included, and turns phone videos upright.
- **Renders and converts** to MP4, WebM (AV1), MOV (ProRes), GIF, animated PNG, MP3, M4A, Opus, FLAC or WAV, with a transparent background where the format has one, faster than real time, also from **Convert…** in the Files tree.
- **Hands the edit over** to other video editors as FCPXML, Premiere XML, EDL or OpenTimelineIO files.
- **Screen recording.**

## For your agents

The `asup_video_editor` server holds 29 tools to open, edit, layer, annotate, align, tighten, check and render a project, extract stills and frames, treat a file (colors, shake, noise, upscaling, cutout), and listen: where voices speak, the silences, and the speech as text with its timestamps.

The `asup_audio_editor` server holds 13 more for sound files: loudness, silences, cuts, effects, mixing, beats, transcription, voices taken apart, speech and translation.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- FFmpeg built under the LGPL (no GPL parts) with royalty-free codecs: dav1d, SVT-AV1, Opus, LAME and openh264. One binary, nothing else to install.
