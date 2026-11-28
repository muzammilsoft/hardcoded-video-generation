# Techniques and assets learned

Named techniques and assets reused across videos. Add one entry per video with the effect name, what it did, and where it lives.

## Techniques

- Slide-in + fade title: Arabic title slides from the side while fading in over 0.5s, fades out in the last 0.5s. Proven in proof-test 2026-11-28.
- Sine-motion sprite: a shape moves horizontally on a sine wave, one position per frame, like a sprite cell animation. Proven in proof-test 2026-11-28.
- Arabic text with PIL + raqm: Noto Sans Arabic Bold through Pillow with layout_engine RAQM shapes Arabic correctly. Proven in proof-test 2026-11-28.
- Dark gradient background: vertical gradient rendered per frame in Python. Proven in proof-test 2026-11-28.
- Chroma key with numpy: use int32 arrays for the color distance, int16 overflows and makes keyed layers semi-transparent with holes. Proven in skill-explainer 2026-11-28 (first pass failed, fixed pass verified).
- YouTube download with yt-dlp: use `--no-check-certificate` plus `--extractor-args youtube:player_client=android`, otherwise SSL fails and downloads hit a sign-in bot wall. Proven in skill-explainer 2026-11-28.
- Cairo variable font: download from google/fonts, set weight with set_variation_by_axes([0, 700]); the weight check via get_variation_names returns bytes, compare accordingly. Weight stayed light in skill-explainer 2026-11-28, still open.
- Voiceover sync by measured durations: synthesize each line separately with tts (Magnus, Arabic), read each clip duration with ffprobe, place with adelay in the mix. Proven in skill-explainer 2026-11-28.
- Synthesized SFX with numpy: celebration arpeggio (C5 E5 G5 C6) and wrong-answer buzz (110 + 117.5 Hz). Proven in skill-explainer 2026-11-28.
- Slide-up and slide-left transitions: render both scenes and offset them by progress over 0.5s. Proven in skill-explainer 2026-11-28.
- Karaoke captions word by word: split each voiceover line into words, give each word a time slot proportional to its length, color spoken white / current gold / upcoming gray on a translucent dark bar. Wrap lines at 1080 px max; when the caption is shifted (e.g. right during a meme overlay) narrow the wrap to fit the shifted center. Latin words need a Latin font (DejaVu Sans Bold) — Noto Sans Arabic renders them as tofu boxes. Proven in skill-explainer v2 2026-11-28.
- Overlay aspect: center-crop a keyed video frame to square BEFORE resizing, or a round object (clock) comes out oval. Proven in skill-explainer v2 2026-11-28.
- Meme audio: a green-screen meme clip from YouTube usually carries its own audio (mellstroy mean -14.9 dB) — mix it in with adelay and duck the voiceover under it. Proven in skill-explainer v2 2026-11-28.
- Mascot rule: the video mascot must be Muse's real avatar Jolly, never an invented robot

## Assets

- (none yet)

## Kufi caption font (2026-11-29, skill-explainer full video)
- Noto Kufi Arabic Bold is a good modern caption font, BUT it has NO ASCII period "." glyph: sentence-final periods render as tofu boxes. Fix: replace "." with the Arabic full stop "۔" (U+06D4) in caption text. "؟" and "،" render fine in Kufi.
- Kufi is WIDE: bullet text that fit in Noto Sans at 34pt overflows the same width in Kufi. For a 410px right edge, drop to 30pt and widen the panel (40..490).
- Never put scene text in the bottom ~200px of the frame: the karaoke caption bar lives there (y_top can reach 490 with 3-line captions). Removed an S8 subtitle that collided with it.
- End-card characters must clear the caption bar: Jolly 400 tall and OC 500 tall keep Jolly's sign fully readable; at 460/560 the sign's bottom edge sat behind the bar.
- For an exact total duration (85s), pad the audio mix with apad (whole_dur=85) and use `-t 85` on the mux — NOT `-shortest`, which trims the video to the last voiceover.

## Karaoke captions: RTL vs LTR direction (2026-11-29, English version)
- The caption renderer was written RTL-only (words drawn right-to-left, cursor starts at the right). English captions came out with words in REVERSE order. Fix: detect direction per line — any Arabic char (U+0600-U+06FF) means RTL, else LTR — and draw LTR words left-to-right (cursor starts at cx - line_width/2, advances right). Applied to both the Arabic and English build scripts.
- Same rule for bullet lists: Arabic bullets right-aligned with the marker on the right; English bullets left-aligned with the marker on the left.
- Cairo font is Arabic-only: English scene titles use DejaVu Sans Bold (S2 two lines at 72pt, S9 at 48pt).
- English TTS (Magnus, --language en) is faster than Arabic: vo1en 5.52s vs vo1 6.60s. Same scene delays still fit.
