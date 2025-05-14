# Scenario.chk File Format

The Scenario.chk file is the primary map data file used by StarCraft and StarCraft: Brood War. It contains all the map information including terrain, units, triggers, properties, and other essential data that defines a StarCraft map.

## File Structure Overview

The Scenario.chk file is organized into sections (or "chunks" - hence the .chk extension), each identified by a 4-character section identifier. 

Each section begins with an 8-byte header:
- **u32 Name** - A 4-byte string uniquely identifying that chunk's purpose
- **u32 Size** - The size, in bytes, of the chunk (not including this header)

Following this header is the section data, with a format specific to the section type.

## Important File Characteristics

When working with Scenario.chk files, there are several important characteristics to understand:

1. **Section Order**: The order of sections in the file doesn't generally matter, although the file typically begins with the "TYPE" section.

2. **Invalid Sections**: Invalid sections in the file will be ignored. The Size value can be a negative value to read a chunk earlier in the file. This allows for "section stacking," enabling smaller sections to be placed inside larger ones or duplicate triggers/units to take less space in the file.

3. **Required vs. Optional**: Sections marked "Not required" are never read by StarCraft and can safely be omitted. However, they may still be read by StarEdit, and their absence may cause the map to be unreadable in an editor.

4. **Hybrid Maps**: "Hybrid" or "Enhanced" maps (introduced in StarCraft 1.04) are supported by both Original StarCraft and Brood War. These maps usually contain sections for both game versions (e.g., UPGS and UPGx, TECS and TECx), though not all sections are necessarily read by every version.

5. **Section Overwriting**: Duplicate sections will overwrite previously defined section data (with some exceptions). This only applies to sections that pass their specified "validation" parameters—sections that don't validate successfully are ignored.

6. **Format Versions**: Different versions of StarCraft use different format versions, identified in the "VER " section.

## Data Types

The Scenario.chk file uses the following common data types:

- **u8** - Unsigned 8-bit integer (0-255)
- **u16** - Unsigned 16-bit integer (0-65535)
- **u32** - Unsigned 32-bit integer (0-4294967295)
- **string** - Null-terminated string (ends with a byte of value 0)
- **extended string** - String reference in the STR section

## Section Categories

The sections in the Scenario.chk file can be grouped into several categories:

1. **Map Information**: Basic map properties (TYPE, VER, IVER, VCOD, ERA, DIM, SPRP)
2. **Player Data**: Player settings and properties (IOWN, OWNR, SIDE, COLR, FORC)
3. **Map Data**: Terrain, units, and map elements (MTXM, UNIT, ISOM, TILE, DD2, THG2, MASK)
4. **String Data**: Text strings used throughout the map (STR, STRx)
5. **Gameplay Elements**: Triggers, briefings, locations (TRIG, MBRF, MRGN)
6. **Restrictions and Settings**: Unit, upgrade, and tech settings (PUNI, UPGR, PTEC, UNIS, UPGS, TECS)
7. **Brood War Specific**: Sections specific to Brood War (PUPx, PTEx, UNIx, UPGx, TECx)

For detailed information on each section, see the [Sections](Sections/README.md) documentation.

## Section List

For a complete list of all sections in the Scenario.chk file, see the [Sections README](Sections/README.md).