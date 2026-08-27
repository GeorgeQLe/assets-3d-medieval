# assets-3d-medieval

3D medieval assets (castles, towers, siege, village)

## Stats

- **Total assets**: 1133
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Castle Kit | 392 | CC0-1.0 | [Link](https://kenney.nl/assets/castle-kit) |
| Kenney Medieval Rts | 260 | CC0-1.0 | [Link](https://kenney.nl/assets/medieval-rts) |
| Kenney Mini Dungeon | 157 | CC0-1.0 | [Link](https://kenney.nl/assets/mini-dungeon) |
| Kenney Mini Forest | 115 | CC0-1.0 | [Link](https://kenney.nl/assets/mini-forest) |
| Kenney Modular Cave Kit | 209 | CC0-1.0 | [Link](https://kenney.nl/assets/modular-cave-kit) |

## Structure

```
assets-3d-medieval/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (1133 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
