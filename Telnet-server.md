# Telnet server

```sh
glc telnet movie.gcast --port 2323 --host 0.0.0.0
```

Anyone can then watch with `telnet <host> 2323`. Each connection gets its own player with seeking and modes; the picture fits the viewer's window.

- No sound: telnet carries only text.
- Viewers need 24-bit color (Windows Terminal, iTerm2, most Linux terminals). The Windows client is turned on with `dism /online /Enable-Feature /FeatureName:TelnetClient`.
- A public server needs a VPS with the port open; serverless platforms such as Cloudflare Workers cannot accept raw TCP.
- Traffic is the ANSI frames: a few Mbit/s per viewer at 120+ columns, less for small windows.
