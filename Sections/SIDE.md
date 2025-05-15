# "SIDE" - Player Races

## Overview

The SIDE section contains the race/species assignment for each player in the map.

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: 12 bytes
- **Validation**: Must be exactly 12 bytes in size

## Data Structure

```
"SIDE" [u32 Section Size]
u8[12] Race assignment for each player (one byte per player)
```

### Race Values

| Value | Race |
|-------|------|
| 0 | Zerg |
| 1 | Terran |
| 2 | Protoss |
| 3 | Independent/Neutral (unused) |
| 4 | Inactive |
| 5 | Human (User Selectable) |
| 6 | Neutral/Rescuable |
| 7 | Random |

## Description

The SIDE section defines which race each player is assigned in the map. There are always 12 player slots defined, corresponding to the 12 possible players in a StarCraft game (8 active players plus 4 additional slots for neutral forces).

The race assignment affects:
- Starting units
- Available technologies and structures
- Which building types can be constructed
- Race-specific abilities and upgrades
- UI and audio during gameplay

## Notes

- Race values 0-2 (Zerg, Terran, Protoss) are the standard races.
- Value 5 (Human) is used in single-player campaigns to allow the player to choose their race.
- Value 7 (Random) will randomly select one of the three main races when the game starts.
- Race values 3, 4, and 6 are rarely used in standard maps.
- SIDE values can be overridden by certain game modes (e.g., Use Map Settings vs Melee).
- Player 12 is typically the "neutral" player that controls critters and resources.

## Related Sections

- [OWNR](OWNR.md) - StarCraft Player Types
- [IOWN](IOWN.md) - StarEdit Player Types
- [COLR](COLR.md) - Player Colors
- [FORC](FORC.md) - Force Settings