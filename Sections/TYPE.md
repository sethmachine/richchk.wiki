# "TYPE" - Map Type

## Overview

The TYPE section specifies the type of scenario, indicating whether it's a Brood War map or a hybrid map compatible with both StarCraft and Brood War.

## Requirements

- **Required**: No
- **Size**: 4 bytes
- **Validation**: None specified

## Data Structure

```
"TYPE" [u32 Section Size]
u32 Map Type
```

### Map Type Values

| Value | Hex | ASCII | Description |
|-------|-----|-------|-------------|
| 0x53574152 | 0x53574152 | RAWS | StarCraft 1.04+ ("hybrid") |
| 0x42574152 | 0x42574152 | RAWB | Brood War |

## Description

The TYPE section indicates the map's compatibility:

- **RAWS** (0x53574152): The map is a "hybrid" map that works in both StarCraft 1.04+ and Brood War
- **RAWB** (0x42574152): The map is designed specifically for Brood War

## Notes

- This section is not required for a map to function properly.
- When this section is absent, the game determines the map type based on other sections and version information.
- Hybrid maps were introduced in StarCraft 1.04 and support features from both the original game and Brood War.

## Related Sections

- [VER](VER.md) - Format Version
- [IVER](IVER.md) - Map Version