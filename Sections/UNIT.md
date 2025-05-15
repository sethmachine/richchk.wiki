# "UNIT" - Placed Units

## Overview

The UNIT section contains all the pre-placed units on the map and their properties. This includes all units, buildings, mineral patches, vespene geysers, critters, and other objects placed on the map in the editor.

## Requirements

- **Required**: Yes, for all versions and game types
- **Size**: Variable, must be a multiple of 36 bytes
- **Validation**: Section size must be divisible by 36

## Data Structure

```
"UNIT" [u32 Section Size]
[Unit 1 Data - 36 bytes]
[Unit 2 Data - 36 bytes]
...
[Unit N Data - 36 bytes]
```

Each unit entry is 36 bytes and follows this format:

```
u32 Unit class instance (serial number)
u16 X coordinate of unit
u16 Y coordinate of unit
u16 Unit ID
u16 Relation type (add-on relationships, Nydus connections)
    Bit 9 - Addon Link
    Bit 10 - Nydus Link
u16 Valid properties flags
    Bit 0 - Cloak is valid
    Bit 1 - Burrow is valid
    Bit 2 - In transit is valid
    Bit 3 - Hallucinated is valid
    Bit 4 - Invincible is valid
    Bit 5-15 - Unused
u16 Available property flags
    Bit 0 - Owner player is valid (not a neutral unit)
    Bit 1 - HP is valid
    Bit 2 - Shields is valid
    Bit 3 - Energy is valid
    Bit 4 - Resource amount is valid
    Bit 5 - Amount in hangar is valid
    Bit 6-15 - Unused
u8  Player number of owner (0-based)
u8  Hit points % (1-100)
u8  Shield points % (1-100)
u8  Energy points % (1-100)
u32 Resource amount
u16 Number of units in hangar
u16 Unit state flags
    Bit 0 - Unit is cloaked
    Bit 1 - Unit is burrowed
    Bit 2 - Building is in transit
    Bit 3 - Unit is hallucinated
    Bit 4 - Unit is invincible
    Bit 5-15 - Unused
```

## Description

The UNIT section defines all units placed on the map, their positions, properties, and initial states. These include:

- Player units and buildings
- Neutral units (minerals, geysers, critters, etc.)
- Special objects (start locations, beacons, etc.)

Each unit has a full set of properties, though not all are relevant for every unit type. The flags indicate which properties are valid and can be modified for a specific unit.

## Notes

- The total number of units can be calculated by dividing the section size by 36.
- The unit ID corresponds to the internal StarCraft unit type ID list.
- Unit coordinates are in map tile coordinates, with (0,0) at the top-left corner.
- Add-on and Nydus links allow certain buildings to be connected (Command Center to Comsat, etc.).
- Resource values are only valid for resource-containing units (minerals, geysers).
- Hangar values are only valid for units that can hold other units (Carriers, Reavers).
- Player 0-11 are regular players, 12 is neutral players, and other values have special meanings.

## Related Sections

- [MTXM](MTXM.md) - StarCraft Terrain (units are placed on terrain)
- [UPRP](UPRP.md) - CUWP Slots (relates to Create Unit with Properties in triggers)
- [OWNR](OWNR.md) - StarCraft Player Types (defines ownership of units)
- [PUNI](PUNI.md) - Player Unit Restrictions (can restrict which units are available)