# OpenPlace Tiles Archive

Automated daily snapshots of [OpenPlace](https://openplace.live) canvas tiles.

## Downloads

Check the [Releases](https://github.com/maanu113/openplace-tiles/releases) page for tile archives.

**Release naming:** `world-YYYY-MM-DDTHH-MM-SS.sssZ`

## Archive Contents

Each release contains a `.tar.zst` archive with:
- **2048 x 2048** tile grid (4,194,304 individual PNG tiles)
- Directory structure: `tiles-N/x/y.png`
- Each tile is a single pixel from the OpenPlace canvas

## Extraction

```bash
# With zstd
tar -I zstd -xf tiles-*.tar.zst

# Or with tar auto-detect (if supported)
tar -xf tiles-*.tar.zst
```

## Usage with wplace-archive-world-map

This archive is compatible with [wplace-archive-world-map](https://github.com/Hugi-R/wplace-archive-world-map):

```bash
export WPLACE_ARCHIVES_URL='https://github.com/maanu113/openplace-tiles/releases'
./bin/import -type latest
```

## License

Archive data sourced from OpenPlace. This repository only provides archival snapshots.
