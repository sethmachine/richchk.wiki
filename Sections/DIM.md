# "DIM " - Map Dimensions

## Overview

The DIM section contains the dimensions of the map, specifying its width and height in map tiles.

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: 4 bytes
- **Validation**: Must be exactly 4 bytes in size

## Data Structure

```
"DIM " [u32 Section Size]
u16 Width of the map (in tiles)
u16 Height of the map (in tiles)
```

## Description

The DIM section defines the overall size of the map in tiles. Each tile is 32x32 pixels in size. The width and height values determine the playable area of the map and affect memory usage, gameplay area, and visibility.

Standard map dimensions in StarCraft are:
- 64x64 tiles (small)
- 96x96 tiles (medium)
- 128x128 tiles (large)
- 192x192 tiles (huge)
- 256x256 tiles (enormous)

## Notes

- Map dimensions are measured in 32x32 pixel tiles.
- The maximum supported size is 256x256 tiles.
- Non-standard dimensions are possible but may cause compatibility issues with some tools.
- Larger maps consume more memory and may affect performance on older systems.
- The map dimensions directly affect the size of other sections like MTXM (terrain data) and MASK (fog of war).

## Related Sections

- [ERA](ERA.md) - Tileset
- [MTXM](MTXM.md) - StarCraft Terrain
- [MASK](MASK.md) - Fog of War Layer
- [UNIT](UNIT.md) - Placed Units (unit coordinates are relative to map dimensions)