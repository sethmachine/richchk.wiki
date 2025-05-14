# Scenario.chk Sections

This directory contains documentation for all sections in the Scenario.chk file format. Each section is identified by a 4-character code and contains specific map data.

## Section List

| Section | Description | Required | Version |
|---------|-------------|----------|---------|
| [TYPE](TYPE.md) | Map Type | No | All |
| [VER ](VER.md) | Format Version | Yes | All |
| [IVER](IVER.md) | Map Version | No | All |
| [IVE2](IVE2.md) | Map Version | No | All |
| [VCOD](VCOD.md) | Verification Code | No | All |
| [IOWN](IOWN.md) | StarEdit Player Types | No | All |
| [OWNR](OWNR.md) | StarCraft Player Types | Yes | All |
| [ERA ](ERA.md) | Tileset | Yes | All |
| [DIM ](DIM.md) | Map Dimensions | Yes | All |
| [SIDE](SIDE.md) | Player Races | Yes | All |
| [MTXM](MTXM.md) | StarCraft Terrain | Yes | All |
| [PUNI](PUNI.md) | Player Unit Restrictions | No | All |
| [UPGR](UPGR.md) | Upgrade Restrictions | No | All |
| [PTEC](PTEC.md) | Tech Restrictions | No | All |
| [UNIT](UNIT.md) | Placed Units | No | All |
| [ISOM](ISOM.md) | Isometric Terrain | No | All |
| [TILE](TILE.md) | StarEdit Terrain | No | All |
| [DD2 ](DD2.md) | StarEdit Sprites (Doodads) | No | All |
| [THG2](THG2.md) | StarCraft Sprites | No | All |
| [MASK](MASK.md) | Fog of War Layer | No | All |
| [STR ](STR.md) | String Data | Yes | All |
| [STRx](STRx.md) | String Data | No | All |
| [UPRP](UPRP.md) | CUWP Slots | No | All |
| [UPUS](UPUS.md) | CUWP Slots Used | No | All |
| [MRGN](MRGN.md) | Locations | No | All |
| [TRIG](TRIG.md) | Triggers | No | All |
| [MBRF](MBRF.md) | Mission Briefings | No | All |
| [SPRP](SPRP.md) | Scenario Properties | No | All |
| [FORC](FORC.md) | Force Settings | No | All |
| [WAV ](WAV.md) | WAV String Indexes | No | All |
| [UNIS](UNIS.md) | Unit Settings | No | All |
| [UPGS](UPGS.md) | Upgrade Settings | No | All |
| [TECS](TECS.md) | Tech Settings | No | All |
| [SWNM](SWNM.md) | Switch Names | No | All |
| [COLR](COLR.md) | Player Colors | No | All |
| [CRGB](CRGB.md) | Remastered Player Colors | No | Remastered |
| [PUPx](PUPx.md) | BW Upgrade Restrictions | No | Brood War |
| [PTEx](PTEx.md) | BW Tech Restrictions | No | Brood War |
| [UNIx](UNIx.md) | BW Unit Settings | No | Brood War |
| [UPGx](UPGx.md) | BW Upgrade Settings | No | Brood War |
| [TECx](TECx.md) | BW Tech Settings | No | Brood War |

## Section Format

Each section page follows a standard format:

1. **Section Name and Identifier**: The name of the section and its 4-character identifier
2. **Requirement**: Whether the section is required for the map to function
3. **Validation**: Criteria for the section to be considered valid
4. **Data Structure**: Detailed breakdown of the binary format
5. **Description**: Explanation of the section's purpose and usage
6. **Notes**: Additional information, quirks, or version-specific details

## Section Categories

For easier navigation, sections can be grouped into these functional categories:

### Map Information
- [TYPE](TYPE.md) - Map Type
- [VER ](VER.md) - Format Version
- [IVER](IVER.md)/[IVE2](IVE2.md) - Map Version
- [VCOD](VCOD.md) - Verification Code
- [ERA ](ERA.md) - Tileset
- [DIM ](DIM.md) - Map Dimensions
- [SPRP](SPRP.md) - Scenario Properties

### Player Data
- [IOWN](IOWN.md) - StarEdit Player Types
- [OWNR](OWNR.md) - StarCraft Player Types
- [SIDE](SIDE.md) - Player Races
- [COLR](COLR.md) - Player Colors
- [CRGB](CRGB.md) - Remastered Player Colors
- [FORC](FORC.md) - Force Settings

### Map Data
- [MTXM](MTXM.md) - StarCraft Terrain
- [ISOM](ISOM.md) - Isometric Terrain
- [TILE](TILE.md) - StarEdit Terrain
- [UNIT](UNIT.md) - Placed Units
- [DD2 ](DD2.md) - StarEdit Sprites (Doodads)
- [THG2](THG2.md) - StarCraft Sprites
- [MASK](MASK.md) - Fog of War Layer
- [MRGN](MRGN.md) - Locations

### String Data
- [STR ](STR.md) - String Data
- [STRx](STRx.md) - String Data
- [SWNM](SWNM.md) - Switch Names
- [WAV ](WAV.md) - WAV String Indexes

### Gameplay Elements
- [TRIG](TRIG.md) - Triggers
- [MBRF](MBRF.md) - Mission Briefings
- [UPRP](UPRP.md) - CUWP Slots
- [UPUS](UPUS.md) - CUWP Slots Used

### Unit and Upgrade Settings
- [PUNI](PUNI.md) - Player Unit Restrictions
- [UPGR](UPGR.md) - Upgrade Restrictions
- [PTEC](PTEC.md) - Tech Restrictions
- [UNIS](UNIS.md) - Unit Settings
- [UPGS](UPGS.md) - Upgrade Settings
- [TECS](TECS.md) - Tech Settings

### Brood War Specific
- [PUPx](PUPx.md) - BW Upgrade Restrictions
- [PTEx](PTEx.md) - BW Tech Restrictions
- [UNIx](UNIx.md) - BW Unit Settings
- [UPGx](UPGx.md) - BW Upgrade Settings
- [TECx](TECx.md) - BW Tech Settings