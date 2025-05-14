# "VER " - Format Version

## Overview

The VER section identifies the file format version of the Scenario.chk file. This is the only version code section that is actually read by StarCraft (among TYPE, VER, IVER, and IVE2).

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: 2 bytes
- **Validation**: Must be exactly 2 bytes in size

## Data Structure

```
"VER " [u32 Section Size]
u16 Format Version
```

### Format Version Values

| Value | Description |
|-------|-------------|
| 59 | StarCraft 1.00 (original retail release) |
| 63 | StarCraft 1.04 (hybrid) |
| 64 | StarCraft Remastered (1.21) (hybrid) |
| 205 | Brood War 1.00 (1.04) |
| 206 | StarCraft Remastered (1.21) (broodwar) |

### Unsupported Versions

| Value | Description |
|-------|-------------|
| 17 | Warcraft II retail (.PUD) |
| 19 | Warcraft II Expansion (.PUD) |
| 47 | StarCraft Beta |
| 57 | StarCraft Prerelease |
| 61 | Brood War internal (map version 61) |
| 75 | Brood War internal (map version 75) (Broodwar Battle.net Beta) |
| 201 | Brood War internal (map version 201) |
| 203 | Brood War internal (map version 203) |

## Description

The VER section is critical for determining the map's compatibility with different versions of StarCraft. It indicates whether the map is for the original StarCraft, Brood War, or is a hybrid map compatible with both.

Any value not listed in the officially supported versions is considered invalid in retail StarCraft and is usually associated with beta or internal development versions.

## Notes

- This is the only version code section actually read by StarCraft.
- "Hybrid" maps introduced in StarCraft 1.04 are compatible with both the original game and Brood War.
- The section must be exactly 2 bytes in size to be valid.

## Related Sections

- [TYPE](TYPE.md) - Map Type
- [IVER](IVER.md) - Map Version