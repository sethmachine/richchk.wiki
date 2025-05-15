# "ERA " - Tileset

## Overview

The ERA section indicates the tileset of the scenario, which determines the terrain graphics and environmental theme of the map.

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: 2 bytes
- **Validation**: Must be exactly 2 bytes in size

## Data Structure

```
"ERA " [u32 Section Size]
u16 Tileset value
```

### Tileset Values

| Value | Tileset | Game Version |
|-------|---------|--------------|
| 0 | Badlands | Original |
| 1 | Space Platform | Original |
| 2 | Installation | Original |
| 3 | Ashworld | Original |
| 4 | Jungle | Original |
| 5 | Desert | Brood War |
| 6 | Arctic | Brood War |
| 7 | Twilight | Brood War |

## Description

The tileset defines the visual style and terrain types available on the map. It affects both the appearance of the map and certain gameplay mechanics like movement speed and terrain height. Each tileset offers a unique visual theme and set of available terrain patterns.

## Notes

- StarCraft masks the tileset indicator's bit value, so any value larger than 7 is interpreted by taking only the lowest 3 bits (value % 8).
- Desert, Arctic, and Twilight tilesets are only available in Brood War.
- The tileset affects the available doodads and sprites that can be placed on the map.
- Some tilesets have different movement characteristics (e.g., Installation has unique collision properties).

## Related Sections

- [DIM](DIM.md) - Map Dimensions
- [MTXM](MTXM.md) - StarCraft Terrain
- [TILE](TILE.md) - StarEdit Terrain
- [ISOM](ISOM.md) - Isometric Terrain