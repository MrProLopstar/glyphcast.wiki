# Getting started

## Just watch

- In the browser: [gcast hub](https://glc-hub.1lop.ru/) or the [playground](https://glc.1lop.ru/).
- In a terminal: `npx glyphcast hub`, then `npx glyphcast play hub:<id>`.
- On Windows without Node: download [glc.exe](https://github.com/MrProLopstar/glyphcast/releases/latest) and double-click it.

## Make your own

Needs Node 20+ and ffmpeg in PATH.

```sh
npm i -g glyphcast
glc encode movie.mp4 --detail --embed --poster   # movie.gcast with sound + movie.jpg
glc play movie.gcast
```

No ffmpeg? The [converter](https://gcast.1lop.ru/) encodes short clips right in the browser.

## Put it on a page

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/glyphcast@1/dist/element.js/+esm"></script>
<glyph-player src="movie.gcast" poster="movie.jpg"></glyph-player>
```

Serve `.gcast` with range requests (any static host does) so seeking jumps straight to the right chunk.
