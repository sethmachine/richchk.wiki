# "MTXM" - StarCraft Terrain

## Overview

The MTXM section contains the terrain data for the map as it appears in the game. This defines what terrain tiles are used for each location on the map.

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: Variable, depends on map dimensions
- **Validation**: None specified, but size should match map dimensions

## Data Structure

```
"MTXM" [u32 Section Size]
u16[width * height] Terrain tile values
```

Each u16 value represents a specific terrain tile from the tileset. The data is stored in row-major order, starting from the top-left corner of the map and proceeding left-to-right, top-to-bottom.

## Description

The MTXM section contains the actual terrain data used by StarCraft during gameplay. It defines which terrain tiles are used at each position on the map, determining the visual appearance and physical characteristics of the map.

The terrain tiles are stored as 16-bit values that reference specific tiles within the current tileset (defined in the [ERA](ERA.md) section). Different tile values represent different terrain types like:
- Walkable ground
- High ground
- Unwalkable areas
- Water
- Space
- Destructible terrain
- Special tileset-specific features

## Notes

- The size of the MTXM section should be width × height × 2 bytes, where width and height come from the [DIM](DIM.md) section.
- Terrain values are specific to the tileset defined in the [ERA](ERA.md) section.
- The MTXM section is used by the game, while the [TILE](TILE.md) section is used by the editor.
- Some terrain tiles have special properties like affecting unit movement or visibility.

## Related Sections

- [ERA](ERA.md) - Tileset
- [DIM](DIM.md) - Map Dimensions
- [TILE](TILE.md) - StarEdit Terrain
- [ISOM](ISOM.md) - Isometric Terrain