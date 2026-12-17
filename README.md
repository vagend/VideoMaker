# Metal lyric video maker

Live app: https://claude.ai/artifact/Dh5bp5h85jU8EtkSyxXJHu (install it as a desktop app from the Claude desktop app).

A one-page lyric video generator for heavy metal songs. Load a song, get the lyrics timed, pick an animated background, a font and a lyric animation, then record a video file.

## What it does

- **Backgrounds (animated, beat-reactive):** Album cover (full screen or framed), Hellfire, Lightning storm, Black blizzard, Nuclear wasteland, Rune sigil, Blazing art (your art with light rays, flames and sparks), Spectrum.
- **Extra layers:** embers, snow, ash, rain, lightning, blood fog; shake and red flash on beats, vignette, film grain, VHS scanlines.
- **Lyrics:** 12 metal fonts, 7 animations (slam, glitch, burn in, shatter, word punch, typewriter, fade), size, position, colours, glow, outline, all caps, chrome metal fill.
- **Timing:** paste LRC-style lyrics (`[01:23.50] line`), tap to sync while the song plays, or (desktop app) find timed lyrics on [LRCLIB](https://lrclib.net) by artist and title. It tries an exact match on the song's length first, the same way LMS-Remote does.
- **Band bar:** band name or logo on top and the song title at the bottom, the whole time.
- **Export:** 16:9, 9:16 or 1:1 at 720p or 1080p, recorded in real time to MP4 or WebM, depending on the browser.

## Where it runs

`index.html` is the whole app: plain HTML, CSS and JavaScript, no build step. It's hosted as a Claude artifact and can be installed as a desktop app from the Claude desktop app. The LRCLIB lookup only works in the desktop app, because it needs network access through `curl`.
