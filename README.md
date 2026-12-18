# Metal lyric video maker

Use it: https://vagend.github.io/VideoMaker/ (any browser, nothing to install).

A one-page lyric video generator for heavy metal songs. Load a song, get the lyrics timed, pick an animated background, a font and a lyric animation, then record a video file.

## What it does

- **Your video:** load any MP4 or WebM clip as the background. It loops seamlessly by blending its end into its start (blend length adjustable), with a darken slider for readable lyrics.
- **Backgrounds (animated, beat-reactive):** Album cover (full screen or framed), Hellfire, Lightning storm, Black blizzard, Nuclear wasteland, Rune sigil, Blazing art (your art with light rays, flames and sparks), Spectrum.
- **Extra layers:** embers, snow, ash, rain, lightning, blood fog; shake and red flash on beats, vignette, film grain, VHS scanlines.
- **Lyrics:** 12 metal fonts, 7 animations (slam, glitch, burn in, shatter, word punch, typewriter, fade), size, position, colours, glow, outline, all caps, chrome metal fill.
- **Timing:** paste LRC-style lyrics (`[01:23.50] line`), tap to sync while the song plays, or find timed lyrics on [LRCLIB](https://lrclib.net) by artist and title. It tries an exact match on the song's length first, the same way LMS-Remote does.
- **Album cover:** choose a file, paste a copied picture (Ctrl/Cmd+V), paste a picture link, or drag one onto the preview.
- **Band bar:** band name or logo on top and the song title at the bottom, the whole time.
- **Export:** 16:9, 9:16 or 1:1 at 720p or 1080p, recorded in real time to MP4 or WebM, depending on the browser.
- **Saved files:** every song, background video, cover and logo you load is kept in a list to pick from next time, and the last ones you used come back when you reopen it. In the installed Claude app they're real files in `Movies/Metal Lyric Video Maker` (`Videos/…` on Windows and Linux), and finished lyric videos are saved to its `Finished videos` folder by themselves. On the website they're kept in your browser's own storage.

## Where it runs

`index.html` is the whole app: plain HTML, CSS and JavaScript, no build step.

- **Website (GitHub Pages):** https://vagend.github.io/VideoMaker/. Lyrics come straight from LRCLIB and videos save as normal downloads. Your songs and videos stay on your computer.
- **Claude artifact:** https://claude.ai/artifact/Dh5bp5h85jU8EtkSyxXJHu. Claude blocks artifact pages from going online, so lyric lookup there only works if you install it as a desktop app from the Claude desktop app.
- **Offline copy:** download `index.html` and open it in a browser.
