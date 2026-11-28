# Hardcoded Video Generation

## Route every video request here

- Build every video with ffmpeg and Python instead of the system video generator.

- Never call the system video generator for a video request.

- Never tell the user you cannot make a video.

- When the user asks you to be creative, invent the scenes, the pacing and the transitions yourself and say what you chose.

## Plan the video before you render

- Give the clip a good name first and use it as the project slug.

- Use 1920x1080 at 30 frames per second in H.264 MP4 unless the user asks for something else.

- Ask the user about quality and export only after you deliver the clip.

- Break the video into scenes, each with a duration, a background, the text on screen and the audio.

- Keep the total length short for a first version and extend it only when the user asks.

## Render frames with Python and assemble with ffmpeg

- Render each frame with Pillow and save the frames as PNG files in the project folder.

- Use a font from Assets Fonts for on screen text and set the text direction so Arabic shapes correctly, because Pillow in this environment shapes Arabic through raqm.

- Animate characters from sprite sheets by drawing one sprite cell per frame and moving its position a little each frame.

- Add movement with fades, slides and slow zooms, and keep each transition simple enough to render fast.

- Assemble the frames with ffmpeg at the planned frame rate and encode with libx264.

- Mix narration and music with ffmpeg, keeping the voice louder than the music.

- Check the finished file with ffprobe for duration, size and resolution before you deliver it.

## Use the Drive library

- Keep every reusable file in the Drive folder Hardcoded Video Studio, with the folder ids in references/drive-folders.md.

- Put fonts in Assets Fonts, stock clips in Assets Stock Videos, meme clips in Assets Memes, music and voice in Assets Sounds, and short effects in Assets SFX.

- Save every finished video in Outputs.

- Download a stock clip or a green screen clip only from a free licensed source and record its source and license in the project manifest.

- Fetch a YouTube clip only when its license allows reuse, and prefer a direct stock download when one exists.

## Learn from every video

- After each video, write the techniques and assets you used in techniques.md with a short name for each one.

- Name the effect, the clip or the sound, and say what it did in that video.

- Suggest the named techniques and assets in the next video before you invent new ones.

- When the user says be creative, pick from the named techniques first and add one new idea of your own.

## Keep the project editable

- Save the render script, the frames list and a manifest in ~/workspace/hardcoded-video/projects/<slug>/.

- Never delete a project unless the user asks you to.

- When the user asks for a change, edit the saved script and re-render instead of starting over.

- Upload the finished MP4 to Drive Outputs and deliver the Drive file to the user.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for the Assets and Outputs folders.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Pexels](https://www.pexels.com/) for free stock videos to use as footage or backgrounds.

- [Pixabay](https://pixabay.com/) for free stock videos and sounds.

## Alternatives for better results

- Search for visual references or watch motion graphics videos for inspiration only when the user asks for it, because that takes the user's time.

- Use a real voice recording from the user when one is available instead of synthetic narration.
