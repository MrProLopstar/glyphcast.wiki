# Rust crate

[![crates.io](https://img.shields.io/crates/v/glyphcast)](https://crates.io/crates/glyphcast) · [docs.rs](https://docs.rs/glyphcast)

```toml
[dependencies]
glyphcast = "1"
```

No dependencies. Writes byte-for-byte the same `.gcast` as the JS encoder, about 3.5× faster.

## Decode

```rust
use glyphcast::format::{decode_chunk, Reader};

let mut reader = Reader::new();
reader.push(&std::fs::read("movie.gcast")?)?;
let info = reader.info.unwrap();
for chunk in &reader.chunks {
    for frame in decode_chunk(&info, &chunk.data)? {
        // frame.rgb, frame.masks (2×4 dots), frame.motion
    }
}
```

## Encode

Feed RGB at one pixel per dot (2·cols × 4·rows):

```rust
use glyphcast::format::{detail_masks, EncodeOptions, Encoder};

let mut encoder = Encoder::new(EncodeOptions { detail: true, ..EncodeOptions::new(cols, rows, 24.0) });
let found = detail_masks(&pixels, cols, rows, 3, None);
encoder.add(&found.cells, Some(&found.masks), None)?;
std::fs::write("out.gcast", encoder.finish())?;
```

`render::frame` turns frames into console cells; glc.exe is built on it.
