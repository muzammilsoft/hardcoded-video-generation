# Hardcoded Video Generation

Build a complete video from images, text, and audio with ffmpeg and Python, when the system video generator is unavailable.

## What it does

- Renders every frame with Python (Pillow) and assembles with ffmpeg
- Sprite-sheet character animation, fades, slides and slow zooms
- Voiceover, music and sound effects mixed with ffmpeg
- Stock clips, green-screen (chroma key) overlays and meme clips
- Karaoke captions, word by word, in Arabic or English

## What's inside

- `SKILL.md` — the skill itself: your agent reads this and follows it
- `skill.yaml` — skill metadata
- `techniques.md` — proven techniques, learned from real videos built with this skill
- `references/drive-folders.md` — your media library layout (fill in your own folder IDs)

## How to use it

1. Give this folder to your Muse (upload the ZIP or the files) and say: "install this skill".
2. Set up your media library: create the folders listed in `references/drive-folders.md` (Google Drive or local folders) and put their IDs in that file.
3. Ask your Muse to make a video. It plans the scenes, renders them, and delivers the MP4.

## Requirements

- ffmpeg and Python 3 with Pillow (with raqm for correct Arabic text shaping)
- A voice source: your agent's text-to-speech, or your own recordings
- Stock clips from free licensed sources (Pexels, Pixabay); YouTube clips only when their license allows reuse

## Demo

This skill made the 85-second explainer video that launched it: images, voiceover, captions and transitions, all built this way.
