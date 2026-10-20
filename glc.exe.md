# glc.exe

A native console player for Windows, one file under 1 MB: no Node, no ffmpeg, sound and the hub built in. Download it from [Releases](https://github.com/MrProLopstar/glyphcast/releases/latest).

```sh
glc.exe                        # hub menu
glc.exe movie.gcast            # a file (or drag it onto the exe)
glc.exe https://host/movie.gcast
glc.exe hub:<id>               # a hub video
glc.exe --lang ru              # Russian interface
```

## Keys

Space pause · ←/→ 5 s · J/L 10 s · 0–9 jump · ↑/↓ volume · M mode · G glyphs · C colors · [ ] saturation · B background · X sharp · V smooth · S subtitles · Q / Esc back. The mouse works on the status bar.

## Notes

- Best in Windows Terminal; the old console works but is slower.
- SmartScreen may warn about an unsigned exe: More info → Run anyway.
- Sound plays for embedded Ogg Opus, which is what `glc encode --embed` writes.
