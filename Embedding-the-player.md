# Embedding the player

```html
<script type="module">import 'glyphcast/element';</script>
<glyph-player src="movie.gcast" poster="movie.jpg" subtitles="movie.vtt"></glyph-player>
```

## Quality switching

```html
<glyph-player sources='[{"cols":120,"src":"movie-120.gcast"},{"cols":180,"src":"movie-180.gcast"}]'></glyph-player>
```

The player picks a grid by its width and steps down after repeated stalls (Auto in the settings menu). Smaller grids may come without sound: they borrow it from the main file.

## React / Vue

```tsx
import { GlyphPlayer } from 'glyphcast/react';
<GlyphPlayer src="/movie.gcast" onReady={(p) => p.play()} />
```

```vue
<script setup>import { GlyphPlayer } from 'glyphcast/vue';</script>
<template><GlyphPlayer src="/movie.gcast" @ended="next" /></template>
```

## Theming and control

CSS variables `--accent` and `--radius`; `element.player` is the engine (`play`, `pause`, `seek`, `currentTime`, `configure(look)`). The full attribute table is in the [README](https://github.com/MrProLopstar/glyphcast#the-player).
