# FAQ

**"Unsupported .gcast version 6"**: the player is older than 1.0. Update `glyphcast` (or the CDN link to `glyphcast@1`).

**No sound in the terminal**: `glc play` uses ffplay from ffmpeg. Install ffmpeg, or use glc.exe, which has its own audio.

**Question marks instead of the picture**: the terminal font lacks braille. Use Windows Terminal, or press M for glyphs or blocks.

**Colors look wrong**: the terminal lacks 24-bit color (old Windows console, macOS Terminal.app). Windows Terminal, iTerm2, kitty and Alacritty work.

**Seeking waits for the whole file**: the server ignores range requests. Static hosts and `glyphcast serve` support them.

**Why not just H.264?** A tiny H.264 at grid size is even smaller, but `.gcast` needs no video decoder, plays in a text terminal, keeps text as dots and can be generated frame by frame. Numbers are in the README.

**Will the format change?** No. Format 6 is frozen; new versions only improve the encoder.
