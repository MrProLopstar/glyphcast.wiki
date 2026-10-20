# glyphcast wiki

Video as colored glyphs: a `.gcast` stream stores character cells (a color and a 2×4 braille dot pattern each) instead of pixels, and plays in a browser, a terminal, a Windows console or over telnet.

| Start here | |
|---|---|
| [[Getting started]] | play a video in five minutes |
| [[Encoding]] | `glc encode`: options, sizes, quality |
| [[Embedding the player]] | `<glyph-player>`, React, Vue, quality switching |
| [[glc.exe]] | the native Windows player |
| [[Telnet server]] | stream to anyone with `telnet` |
| [[Rust crate]] | encode and decode from Rust |
| [[FAQ]] | common problems |

The format itself is in [FORMAT.md](https://github.com/MrProLopstar/glyphcast/blob/main/FORMAT.md). It is frozen: every player since 1.0 reads every file.
