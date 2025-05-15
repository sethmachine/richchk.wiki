# Scenario.chk File Format

> **Note:** This documentation was generated from the original content at [http://staredit.net/wiki/index.php/Scenario.chk](http://staredit.net/wiki/index.php/Scenario.chk). I am not the original author. The formatting and structure were generated using Claude Code and may contain errors.

## Table of Contents

- [Overview](#scenario.chk-file-format)
- ["TYPE" - Map Type](#type---map-type)
- ["VER " - Format Version](#ver---format-version)
- ["IVER" - Map Version](#iver---map-version)
- ["IVE2" - Map Version](#ive2---map-version)
- ["VCOD" - Verification Code](#vcod---verification-code)
- ["IOWN" - StarEdit Player Types](#iown---staredit-player-types)
- ["OWNR" - StarCraft Player Types](#ownr---starcraft-player-types)
- ["ERA " - Tileset](#era---tileset)
- ["DIM " - Map Dimensions](#dim---map-dimensions)
- ["SIDE" - Player Races](#side---player-races)
- ["MTXM" - StarCraft Terrain](#mtxm---starcraft-terrain)
- ["PUNI" - Player Unit Restrictions](#puni---player-unit-restrictions)
- ["UPGR" - Upgrade Restrictions](#upgr---upgrade-restrictions)
- ["PTEC" - Tech Restrictions](#ptec---tech-restrictions)
- ["UNIT" - Placed Units](#unit---placed-units)
- ["ISOM" - Isometric Terrain](#isom---isometric-terrain)
- ["TILE" - StarEdit Terrain](#tile---staredit-terrain)
- ["DD2 " - StarEdit Sprites/Doodads](#dd2---staredit-spritesdoodads)
- ["THG2" - StarCraft Sprites](#thg2---starcraft-sprites)
- ["MASK" - Fog of War Layer](#mask---fog-of-war-layer)
- ["STR " - String Data](#str---string-data)
- ["STRx" - Extended String Data](#strx---extended-string-data)
- ["UPRP" - CUWP Slots](#uprp---cuwp-slots)
- ["UPUS" - CUWP Slots Used](#upus---cuwp-slots-used)
- ["MRGN" - Locations](#mrgn---locations)
- ["TRIG" - Triggers](#trig---triggers)
- ["MBRF" - Mission Briefings](#mbrf---mission-briefings)
- ["SPRP" - Scenario Properties](#sprp---scenario-properties)
- ["FORC" - Force Settings](#forc---force-settings)
- ["WAV " - WAV String Indexes](#wav---wav-string-indexes)
- ["UNIS" - Unit Settings](#unis---unit-settings)
- ["UPGS" - Upgrade Settings](#upgs---upgrade-settings)
- ["TECS" - Tech Settings](#tecs---tech-settings)
- ["SWNM" - Switch Names](#swnm---switch-names)
- ["COLR" - Player Colors](#colr---player-colors)
- ["CRGB" - Remastered Player Colors](#crgb---remastered-player-colors)
- ["PUPx" - BW Upgrade Restrictions](#pupx---bw-upgrade-restrictions)
- ["PTEx" - BW Tech Restrictions](#ptex---bw-tech-restrictions)
- ["UNIx" - BW Unit Settings](#unix---bw-unit-settings)
- ["UPGx" - BW Upgrade Settings](#upgx---bw-upgrade-settings)
- ["TECx" - BW Tech Settings](#tecx---bw-tech-settings)
- [Appendix](#appendix)
  - [Trigger Conditions List](#trigger-conditions-list)
  - [Trigger Actions List](#trigger-actions-list)
  - [Mission Briefing Actions List](#mission-briefing-actions-list)
  - [Switch States](#switch-states)
  - [Numeric Comparisons](#numeric-comparisons)
  - [Score Types](#score-types)
  - [Resource Types](#resource-types)
  - [Alliance Statuses](#alliance-statuses)
  - [Unit Orders](#unit-orders)
  - [Action States](#action-states)
  - [Number Modifiers](#number-modifiers)
  - [Trigger Unit Types](#trigger-unit-types)
  - [List of Players/Group IDs](#list-of-playersgroup-ids)
  - [List of Technology IDs](#list-of-technology-ids)
  - [List of Upgrade IDs](#list-of-upgrade-ids)
  - [List of Unit Weapon IDs](#list-of-unit-weapon-ids)
  - [Complete Modifier List](#complete-modifier-list)

The CHK file is a very dense file found inside the SCM or SCX file (as "staredit\scenario.chk"), which is just a renamed MPQ archive.

The CHK is split into several named chunks (hence the file extension, an abbreviation of *CHunK*).

Each section begins with an 8-byte header:
- **u32 Name** - A 4-byte string uniquely identifying that chunk's purpose.
- **u32 Size** - The size, in bytes, of the chunk (not including this header)

Followed by as many bytes as 'Size', in a format described below.

Some things to keep in mind about the CHK section:

- Invalid sections can exist and will be ignored. While Size is unsigned, it can safely be a negative value to read a chunk earlier in the file. This allows for "section stacking", allowing smaller sections to be placed inside of larger ones or duplicate triggers or units to take less space in the file.
- All sections marked "Not required" are never read by StarCraft and can safely be omitted. However they may or may not be read by StarEdit, and may cause the map to be unreadable in an editor.
- Note "Hybrid", or "Enhanced", maps were introduced in 1.04. They are supported both by Original StarCraft and Brood War and usually contain sections for both types (e.g., UPGS and UPGx, TECS and TECx), but both sections aren't necessarily read.
- Duplicate sections will overwrite previously defined section data, except where noted. Note this only applies to those section that pass the specified "validation" parameters, as any section that does not successfully validate will be ignored.

In this article, some shorthand will be used for datatypes:

- **u8** for an unsigned byte
- **u16** for an unsigned short (2-byte integer)
- **u32** for an unsigned int (4-byte integer)
- **uT[a]** for an array of datatype T (8, 16, 32) with a number of elements
- **uT[a][b]** for a two-dimensional array of datatype T, where each element of T[a] will be an array of size b

## "TYPE" - Map Type

**Required:** No

This section specifies the type of scenario.

### Data Structure
- **u32:** Specifies the type of scenario:
  - **0x53574152** or **RAWS** - 1.04 StarCraft and above ("hybrid")
  - **0x42574152** or **RAWB** - Brood War

## "VER " - Format Version

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 2 bytes.

This section identifies the file format version.

### Data Structure
- **u16:** File format version:
  - **59** - Starcraft 1.00 (original retail release)
  - **63** - Starcraft 1.04 (hybrid)
  - **64** - Starcraft Remastered (1.21) (hybrid)
  - **205** - Brood War 1.00 (1.04)
  - **206** - Starcraft Remastered (1.21) (broodwar)

This is the only version code section to actually be read by StarCraft (of TYPE, VER, IVER, and IVE2). Any other value is invalid in retail StarCraft and is usually a beta version.

### Other Unsupported Versions
- **17** - Warcraft II retail (.PUD)
- **19** - Warcraft II Expansion (.PUD)
- **47** - Starcraft Beta
- **57** - Starcraft Prerelease
- **61** - Brood War internal (map version 61)
- **75** - Brood War internal (map version 75) (Broodwar Battle.net Beta)
- **201** - Brood War internal (map version 201)
- **203** - Brood War internal (map version 203)

## "IVER" - Map Version

**Required:** No

This section "additionally identifies" the map version.

### Data Structure
- **u16:** "Additional file format version:"
  - **9** - beta/obsolete versions
  - **10** - current versions

When saving as expansion this section gets removed entirely. Contrary to popular belief, it doesn't get "replaced" by IVE2 in hybrid/Brood War scenarios: both seem to be written by StarEdit but not read by StarCraft.

## "IVE2" - Map Version

**Required:** No

This section "additionally identifies" the map version.

### Data Structure
- **u16:** "Additional file format version:"
  - **11** - 1.04 StarCraft and above ("hybrid") or Brood War.

This section does not "replace" IVER in hybrid/Brood War scenarios: both seem to be written by StarEdit but not read by StarCraft.

## "VCOD" - Verification Code

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be equal to size of the VCOD data in the EXE resource. Must result in valid checksum.

This section has a verification code to make sure this is actually a CHK file.

### Data Structure
- **u32[256]:** Seed values.
- **u8[16]:** Operation codes to produce the resulting hash:
  - **00** - XOR's the current hash with the total values of OWNR, SIDE * 256, FORC * 65536
  - **01** - Adds to the current hash with the total values of OWNR, SIDE * 256, FORC * 65536
  - **02** - Subtracts from the current hash with the total values of OWNR, SIDE * 256, FORC * 65536
  - **03** - XOR's the current hash with the VCOD table at index OWNR, SIDE, FORC, and 0
  - **04** - same as 0x03
  - **05** - same as 0x03
  - **06** - Complex function consisting of ORs and shifts
  - **07** - Inverted version of 0x06, switching direction of all shifts
  - **08+** - Do nothing

Opcodes and seeds do not have to match those in EXE resource, as long as the same value is produced.
The only indexes in the seed table that are referenced are those that correspond individual values of OWNR, SIDE, FORC player assignments, and index 0.

## "IOWN" - StarEdit Player Types

**Required:** No

This section specifies the owner of each player.

### Data Structure
- **u8[12]:** One byte for each player, specifies the owner of the player:
  - **00** - Inactive
  - **01** - Computer (game)
  - **02** - Occupied by Human Player
  - **03** - Rescue Passive
  - **04** - Unused
  - **05** - Computer
  - **06** - Human (Open Slot)
  - **07** - Neutral
  - **08** - Closed slot

This section is separate from OWNR as a staredit value. Staredit does not display "inactive" as a valid option. Italicized settings denote invalid map options, which may involve a buffer overflow.

## "OWNR" - StarCraft Player Types

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 12 bytes.

This section designates the controller of a particular player. It is exactly the same as the "IOWN" section, except there is an additional value, 0x00 for Inactive.

### Data Structure
- **u8[12]:** One byte for each player, specifies the owner of the player:
  - **00** - Inactive
  - **01** - Computer (game)
  - **02** - Occupied by Human Player
  - **03** - Rescue Passive
  - **04** - Unused
  - **05** - Computer
  - **06** - Human (Open Slot)
  - **07** - Neutral
  - **08** - Closed slot

Italicized settings denote invalid map options, which may involve a buffer overflow.

## "ERA " - Tileset

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 2 bytes.

This section indicates the tileset of the scenario.

### Data Structure
- **u16:** Designates tileset:
  - **00** - Badlands
  - **01** - Space Platform
  - **02** - Installation
  - **03** - Ashworld
  - **04** - Jungle
  - **05** - Desert
  - **06** - Arctic
  - **07** - Twilight

StarCraft masks the tileset indicator's bit value, so bits after the third place (anything after the value "7") are removed. Thus, 9 (1001 in binary) is interpreted as 1 (0001), 10 (1010) as 2 (0010), etc.

Desert, Arctic, and Twilight are Brood War-only tilesets.

## "DIM " - Map Dimensions

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 4 bytes.

This section contains the dimensions of the map.

### Data Structure
- **u16:** Width of the map
- **u16:** Height of the map

The Width/Height of the map is measured in the number of square 32x32p tiles.
Standard Dimensions are 64, 96, 128, 192, and 256.

## "SIDE" - Player Races

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 12 bytes.

This section contains the species/race of each player.

### Data Structure
- **u8[12]:** 1 byte per player the species of that player:
  - **00** - Zerg
  - **01** - Terran
  - **02** - Protoss
  - **03** - Invalid (Independent), shown as "Unknown" in SC:R lobby
  - **04** - Invalid (Neutral), shown as "Unknown"
  - **05** - User Select
  - **06** - Random (Forced; Acts as a selected race)
  - **07** - Inactive, shown as locked "Select Race" option in SC:R lobby

Italicized settings denote invalid map options. Note Players 9-11 are defaultly Inactive and Player 12 is defaultly Neutral.

## "MTXM" - StarCraft Terrain

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be less than or equal to 131072 (0x20000) bytes (256 * 256 * 2).

Terrain section that contains a map of the level's appearance. StarEdit disregards this section and instead uses TILE; it is only used in Starcraft.

### Data Structure
- **u16[map width * height]:** one integer for each tile.

Notes about MTXM:

- The Width/Height of the map is measured in the number of square 32x32p tiles.
- Tiles in this section are listed from left to right, top to bottom.
- The values for each integer are their respective "MegaTile" values in the scenario's tileset. If the size of this section is greater than width*height*2, the data following is ignored. If the size of this section is less, the resulting tiles that have not been defined will be null tiles.
- This section includes doodads as terrain; TILE, which is otherwise identical, doesn't. Out of the terrain sections (TILE, ISOM, and MTXM), SC only reads MTXM for the sake of not having to generate this data on-the-fly: it contains the exact representation of the level's appearance, including doodads. TILE, on the other hand, is directly tied via a tile lookup function to ISOM, and exists for the sake of not having to generate tiles from ISOM on-the-fly in StarEdit.
- If MTXM section is smaller than (map width*height), then the remaining tiles will be filled with null tiles or tiles specified by previous MTXM sections.

## "PUNI" - Player Unit Restrictions

**Required:** Yes, for all versions. Not required for Melee.  
**Validation:** Must be size of 5700 bytes.

This section contains player unit restrictions: it indicates whether the player can or cannot build a particular unit.

### Data Structure
- **u8[12][228]:** 228 bytes for each player (1 byte for each unit in order of its unit id), for player availability:
  - **00** - That unit is not available for production if the player has 'override defaults' on
  - **01** - That unit is available for production if the player has 'override defaults' on
- **u8[228]:** 1 byte for each unit in order of it's unit id, for global availability defaults (for all players):
  - **00** - That unit is not available for production
  - **01** - That unit is available for production
- **u8[12][228]:** 228 bytes for each player (1 byte for each unit in order of its unit id), indicating whether a player uses the global availability defaults.
  - **00** - Player overrides defaults for this unit
  - **01** - Player uses defaults for this unit

## "UPGR" - Upgrade Restrictions

**Required:** Yes, for Vanilla and Hybrid (in Original mode). Not required for Melee.  
**Validation:** Must be size of 1748 bytes.  
In Brood War scenarios, this section is replaced by "PUPx".

This section contains player upgrade restrictions: it indicates the starting/maximum levels at/to which a player can perform a particular upgrade.

### Data Structure
- **u8[12][46]:** 46 bytes for each player (1 byte for each upgrade in order of its upgrade id), the maximum level a player can upgrade to
- **u8[12][46]:** 46 bytes for each player (1 byte for each upgrade in order of its upgrade id), the level of an upgrade a player starts off with
- **u8[46]:** 1 byte for the global default maximum level of each upgrade, in order of its upgrade id.
- **u8[46]:** 1 byte for the global default starting level of each upgrade, in order of its upgrade id.
- **u8[12][46]:** 46 bytes for each player (1 bytes for each upgrade in order of its upgrade id), indicates whether a player uses the global upgrade defaults:
  - **00** - Player does not use global upgrade defaults for this upgrade
  - **01** - Player uses upgrade defaults for this upgrade

See #List of Upgrade IDs.

## "PTEC" - Tech Restrictions

**Required:** Yes, for Vanilla and Hybrid (in Original mode). Not required for Melee.  
**Validation:** Must be size of 912 bytes.  
In Brood War scenarios, this section is replaced by "PTEx".

This section contains player technology availability restrictions: it indicates whether a player starts off with a particular technology or can research a particular technology.

### Data Structure
- **u8[12][24]:** 24 bytes per player (1 byte for each technology id), for player availability:
  - **00** - Technology is not available for a player
  - **01** - Technology is available for a player
- **u8[12][24]:** 24 bytes per player (1 byte for each technology id), for "already researched" status:
  - **00** - Technology is not already researched
  - **01** - Technology is already researched
- **u8[24]:** 1 byte for each technology for global availability defaults:
  - **00** - Technology is not available by default
  - **01** - Technology is available by default
- **u8[24]:** 1 byte for each technology for global "already researched" defaults:
  - **00** - Technology is not already researched by default
  - **01** - Technology is already researched by default
- **u8[12][24]:** 24 bytes per player (1 byte for each technology id), indicates whether a player uses the global defaults:
  - **00** - Technology overrides defaults for player
  - **01** - Technology uses default settings for player

See #List of Technology IDs.

## "UNIT" - Placed Units

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be a multiple of 36 bytes.

This section contains all the pre-placed units on the map and their properties. Each unit on the map gets the following structure:

### Data Structure
- **u32:** The unit's class instance (sort of a "serial number")
- **u16:** X coordinate of unit
- **u16:** Y coordinate of unit
- **u16:** Unit ID
- **u16:** Type of relation to another building (i.e. add-on, nydus link)
  - **Bit 9** - Addon Link
  - **Bit 10** - Nydus Link
- **u16:** Flags of special properties which can be applied to the unit and are valid:
  - **Bit 0** - Cloak is valid
  - **Bit 1** - Burrow is valid
  - **Bit 2** - In transit is valid
  - **Bit 3** - Hallucinated is valid
  - **Bit 4** - Invincible is valid
  - **Bit 5-15** - Unused
- **u16:** Out of the elements of the unit data, the properties which can be changed by the map maker:
  - **Bit 0** - Owner player is valid (the unit is not a critter, start location, etc.; not a neutral unit)
  - **Bit 1** - HP is valid
  - **Bit 2** - Shields is valid
  - **Bit 3** - Energy is valid (unit is a wraith, etc.)
  - **Bit 4** - Resource amount is valid (unit is a mineral patch, vespene geyser, etc.)
  - **Bit 5** - Amount in hangar is valid (unit is a reaver, carrier, etc.)
  - **Bit 6-15** - Unused
- **u8:** Player number of owner (0-based)
- **u8:** Hit points % (1-100)
- **u8:** Shield points % (1-100)
- **u8:** Energy points % (1-100)
- **u32:** Resource amount
- **u16:** Number of units in hangar
- **u16:** Unit state flags
  - **Bit 0** - Unit is cloaked
  - **Bit 1** - Unit is burrowed
  - **Bit 2** - Building is in transit
  - **Bit 3** - Unit is hallucinated
  - **Bit 4** - Unit is invincible
  - **Bit 5-15** - Unused
- **u32:** Unused
- **u32:** Class instance of the unit to which this unit is related to (i.e. via an add-on, nydus link, etc.). It is "0" if the unit is not linked to any other unit.

Notes about UNIT:

- The X/Y coordinates are the center of the sprite of the unit (in pixels).
- Please edit if you could confirm the bit values to be correct/if you know more bit values.
- Default values will apply if bit values are unchecked. Defaults: 100% HP, 100% SP, 100% EP, 0 resources, 0 hangar count.
- This section can be split. Additional UNIT sections will add more units.

## "ISOM" - Isometric Terrain

**Required:** No

This section is required to place isometric terrain on the map. It provides data about the nature of the isometric "diamonds" (the editing mode of StarEdit).

### Data Structure
- **u16[ (width / 2 + 1) * (height + 1) * 4 ]:** 4 integers for each 2x1 map rectangle tile (plus one extra tile to the right and bottom of the map), as per the RECT structure. Each rectangle border (left, top, right, bottom) is assigned an "ISOM value." These form the "diamond" pattern of the map, and each rectangle thus gets two ISOM values associated with it. The index of the rectangle's right tile is that of its left tile + 16.
  - **Bit 0 (0x0001)** - Flag used by the editor ("Edited"?)
  - **Bit 1-3** - Determines the position on the ISOM grid for the given tile edge. Each diamond covers four 2x1 map tiles, so each tile therefore has two edges per diamond.
    - **0 (0x0000)** - Top Left tile horizontal edge. Also the default value upon map creation for all tiles and directions.
    - **1 (0x0002)** - Top Left tile vertical edge
    - **2 (0x0004)** - Top Right tile horizontal edge
    - **3 (0x0006)** - Top Right tile vertical edge
    - **4 (0x0008)** - Bottom Right tile horizontal edge
    - **5 (0x000A)** - Bottom Right tile vertical edge
    - **6 (0x000C)** - Bottom Left tile vertical edge
    - **7 (0x000E)** - Bottom Left tile horizontal edge
  - **Bit 4-14** - ISOM terrain type ID, used to determine what type of terrain is on that edge. This value matches the corresponding edge on the adjacent tile. The ID is related to the CV5 Index, but the actual value is determined by a hardcoded lookup table in the editor. A value of 0 is for square terrain in StarEdit.
  - **Bit 15 (0x8000)** - Flag used by the editor ("Skipped"?)

ISOM Grid Values.png

First 1 in each value is the terrain type ID (1 for dirt), second digit is the ISOM edge ID. Values inside the diamond are associated with that diamond, values outside are associated with the adjacent diamonds on the ISOM grid. This arrangement of tiles is tiled across the entire map, forming the full ISOM grid.

## "TILE" - StarEdit Terrain

**Required:** No

Almost identical to the MTXM section in structure. This section is used for StarEdit to place terrain on the map.

### Data Structure
- **u16[map width * height]:** one integer for each tile.

Unlike MTXM, this section does not include doodads as terrain. Notes pertaining to MTXM otherwise apply. MTXM is read by StarCraft, while TILE is read by StarEdit. This data is directly tied to ISOM via a tile lookup function and exists for the sake of not having to generate tiles from ISOM on-the-fly in StarEdit.

## "DD2 " - StarEdit Sprites/Doodads

**Required:** No

Contains information to place sprites on the map, generated from ISOM.

### Data Structure

The size of this section can be variable. The number of entries in this section is the size of this section divided by 8.

- **u16:** "Unit" ID for doodad
- **u16:** X coordinate (pixels)
- **u16:** Y coordinate (pixels)
- **u8:** Player owner (0-based)
- **u8:** Enabled:
  - **00** - Placed as disabled with Ctrl-Alt
  - **01** - Normal

Although the player owner field exists, it is unmodifiable in the editor and always defaults to player 12 (Neutral).

## "THG2" - StarCraft Sprites

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be a multiple of 10 bytes.

Contains information to place sprites on the map, identical to DD2, except it includes more information per sprite (Flag and layer). THG2 is fully read by StarCraft.

### Data Structure

The number of entries in this section is the size of this section divided by 10.

- **u16:** "Unit" ID for doodad
- **u16:** X coordinate (pixels)
- **u16:** Y coordinate (pixels)
- **u8:** Player owner (0-based)
- **u8:** Enabled:
  - **00** - Placed as disabled with Ctrl-Alt
  - **01** - Normal
- **u16:** Flags and layer. The upper byte sets flag information, lower byte sets placement layer.
  - **Bit 0-7** - Placement layer
  - **Bit 8** - Draw as a sprite
  - **Bit 9** - Disabled
  - **Bit 10-15** - Unused

Notes about THG2:
Player owner is generally the Neutral player (11) for everything but trees in SCX maps.

## "MASK" - Fog of War Layer

**Required:** No

Holds data for the hidden map layer in StarEdit.

### Data Structure
- **u8[width * height]:** An array of bytes, one for each tile on the map. The values correspond to:
  - **00** - Not "hidden" in the original editor
  - **01** - "Hidden" in the original editor

The hidden tiles will be completely black when a new game is started until they are revealed by a player's units.

## "STR " - String Data

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be at least 1 byte in size.

This section contains string data referenced by triggers or MRGN section etc.

### Data Structure
- **u16:** Number of string entries in this section
- **u32[num_strings]:** Offset to each string from start of the section.
- **u8[]:** ASCII string data terminated by null bytes (\0)

To read a string, find the integer at STR+2+(string_number*4); this is the offset from the beginning of the section where the string is located. For example, to find string #0, look at the integer at STR+2, then go to STR+(that integer).

The string with ID 0 is not actually a string; it is a comment as to how the next section, STRX, works.

## "STRx" - Extended String Data

**Required:** Yes, Brood War only. Not required for vanilla or Hybrid.  
**Validation:** Must be at least 1 byte in size.

This section has exactly the same format and purpose as the STR section.

### Data Structure
- **u16:** Number of string entries in this section
- **u32[num_strings]:** Offset to each string from start of the section.
- **u8[]:** ASCII string data terminated by null bytes (\0)

Note that string numbers for both STR and STRx are 0-based.

## "UPRP" - CUWP Slots

**Required:** No

This section contains properties of Create-Unit-With-Properties units.

### Data Structure
- **u32[64]:** Class Instance (serial number) of the unit
- **u8[64]:** Slots to which properties will apply (listed in order by property slot 0..63):
  - **Bit 0** - Hit Points percentage is valid
  - **Bit 1** - Shield Points percentage is valid
  - **Bit 2** - Energy Points percentage is valid
  - **Bit 3** - Resource Amount is valid
  - **Bit 4** - Hangar Count is valid
  - **Bit 5** - Flags is valid
  - **Bit 6** - Unused
  - **Bit 7** - Disabled by user (appears grayed out in StarEdit)
- **u8[64]:** Hit Points % (1-100)
- **u8[64]:** Shield Points % (1-100)
- **u8[64]:** Energy Points % (1-100)
- **u32[64]:** Resource Amount
- **u16[64]:** Hangar Count (0-8)
- **u8[64]:** Flags to apply to unit:
  - **Bit 0** - Unit is cloaked
  - **Bit 1** - Unit is burrowed
  - **Bit 2** - Building is in transit
  - **Bit 3** - Unit is hallucinated
  - **Bit 4** - Unit is invincible
  - **Bit 5-7** - Unused

## "UPUS" - CUWP Slots Used

**Required:** No

This section determines which of the Create-Unit-With-Properties slots are used. It contains flags for each of the 64 CUWP slots.

### Data Structure
- **u8[64]:** Slot used flag:
  - **00** - CUWP slot not used
  - **01** - CUWP slot used

## "MRGN" - Locations

**Required:** Yes, for all versions. Not required for Melee.  
**Validation:** 1280 bytes for retail, 5100 bytes for Hybrid and Broodwar.

This section contains all the locations that the map uses. In a vanilla map, this section contains 64 locations. In a Hybrid or Brood War map, this section will expand to contain 255 locations.

Each location gets one of the following location entries. The 'Anywhere' location, is ALWAYS location 64.

### Data Structure
- **u32:** Left (X1) coordinate of location, in pixels (usually 32 pt grid aligned)
- **u32:** Top (Y1) coordinate of location, in pixels
- **u32:** Right (X2) coordinate of location, in pixels
- **u32:** Bottom (Y2) coordinate of location, in pixels
- **u16:** String number of the name of this location
- **u16:** Location elevation flags. If an elevation is disabled in the location, its bit will be on (1)
  - **Bit 0** - Low elevation
  - **Bit 1** - Medium elevation
  - **Bit 2** - High elevation
  - **Bit 3** - Low air
  - **Bit 4** - Medium air
  - **Bit 5** - High air
  - **Bit 6-15** - Unused

Note that in typical locations Right is always larger than Left and Bottom is always larger than Top. However, you can reverse one or both of these for Inverted Locations.

## "TRIG" - Triggers

**Required:** Yes, for all versions. Not required for Melee.  
**Validation:** Must be a multiple of 2400 bytes.

This section contains all the triggers in the map. This along with MBRF is the most complicated section in the entire scenario.chk file as there is a lot of data packed into too little of a space. For easy reference, since each trigger contains 2400 bytes, the amount of triggers can be gotten by taking the section length and dividing by 2400.

See [Trigger Conditions List](#trigger-conditions-list) and [Trigger Actions List](#trigger-actions-list) in the appendix for details on condition and action types.

### Data Structure

Every single trigger in the map will have the following format:

#### 16 Conditions (20 byte struct)
Every trigger has 16 of the following format, even if only one condition is used.
- **u32:** Location number for the condition (1 based -- 0 refers to No Location), EUD Bitmask for a Death condition if the MaskFlag is set to "SC"
- **u32:** Group that the condition applies to (see [List of Players/Group IDs](#list-of-playersgroup-ids))
- **u32:** Qualified number (how many/resource amount)
- **u16:** Unit ID condition applies to (see [Trigger Unit Types](#trigger-unit-types))
- **u8:** Numeric comparison, switch state (see [Numeric Comparisons](#numeric-comparisons), [Switch States](#switch-states), and [Complete Modifier List](#complete-modifier-list))
- **u8:** Condition byte (see [Trigger Conditions List](#trigger-conditions-list))
- **u8:** Resource type (see [Resource Types](#resource-types)), score type (see [Score Types](#score-types)), Switch number (0-based)
- **u8:** Flags
  - **Bit 0** - Unknown/unused
  - **Bit 1** - Enabled flag. If on, the trigger action/condition is disabled/ignored
  - **Bit 2** - Always display flag
  - **Bit 3** - Unit properties is used (Note: This is used in *.trg files)
  - **Bit 4** - Unit type is used. Cleared in "Offset + Mask" EUD conditions. May not be necessary otherwise?
  - **Bit 5-7** - Unknown/unused
- **u16:** MaskFlag: set to "SC" (0x53, 0x43) when using the bitmask for EUDs, 0 otherwise

#### 64 Actions (32 byte struct)
Immediately following the 16 conditions, there are 64 actions. There will always be 64 of the following structure, even if some of them are unused.
- **u32:** Location - source location in "Order" and "Move Unit", dest location in "Move Location" (1 based -- 0 refers to No Location), EUD Bitmask for a Death action if the MaskFlag is set to "SC"
- **u32:** String number for trigger text (0 means no string)
- **u32:** WAV string number (0 means no string)
- **u32:** Seconds/milliseconds of time
- **u32:** First (or only) Group/Player affected (see [List of Players/Group IDs](#list-of-playersgroup-ids))
- **u32:** Second group affected (see [List of Players/Group IDs](#list-of-playersgroup-ids)), secondary location (1-based), CUWP #, number, AI script (4-byte string), switch (0-based #)
- **u16:** Unit type (see [Trigger Unit Types](#trigger-unit-types)), score type (see [Score Types](#score-types)), resource type (see [Resource Types](#resource-types)), alliance status (see [Alliance Statuses](#alliance-statuses))
- **u8:** Action byte (see [Trigger Actions List](#trigger-actions-list))
- **u8:** Number of units (0 means All Units), action state (see [Action States](#action-states)), unit order (see [Unit Orders](#unit-orders)), number modifier (see [Number Modifiers](#number-modifiers) and [Complete Modifier List](#complete-modifier-list))
- **u8:** Flags
  - **Bit 0** - Ignore a wait/transmission once
  - **Bit 1** - Enabled flag. If on, the trigger action/condition is disabled
  - **Bit 2** - Always display flag - when not set: if the user has turned off subtitles (see sound options) the text will not display, when set: text will always display
  - **Bit 3** - Unit properties is used. Staredit uses this for *.trg files
  - **Bit 4** - Unit type is used. Cleared in "Offset + Mask" EUD actions
  - **Bit 5-7** - Unknown/unused
- **u8:** Padding
- **u16:** MaskFlag: set to "SC" (0x53, 0x43) when using the bitmask for EUDs, 0 otherwise

#### Player Execution
Following the 16 conditions and 64 actions, every trigger also has this structure:
- **u32:** execution flags
  - **Bit 0** - All conditions are met, executing actions, cleared on the next trigger loop
  - **Bit 1** - Ignore the following actions: Defeat, Draw
  - **Bit 2** - Preserve trigger (Can replace Preserve Trigger action)
  - **Bit 3** - Ignore execution
  - **Bit 4** - Ignore all of the following actions for this trigger until the next trigger loop: Wait, PauseGame, Transmission, PlayWAV, DisplayTextMessage, CenterView, MinimapPing, TalkingPortrait, and MuteUnitSpeech
  - **Bit 5** - This trigger has paused the game, ignoring subsequent calls to Pause Game (Unpause Game clears this flag only in the same trigger), may automatically call unpause at the end of action execution?
  - **Bit 6** - Wait skipping disabled for this trigger, cleared on next trigger loop
  - **Bit 7-31** - Unknown/unused
- **u8[27]:** 1 byte for each player in the [List of Players/Group IDs](#list-of-playersgroup-ids)
  - **00** - Trigger is not executed for player
  - **01** - Trigger is executed for player
- **u8:** Index of the current action, in StarCraft this is incremented after each action is executed, trigger execution ends when this is 64 (Max Actions) or an action is encountered with Action byte as 0

This section can be split. Additional TRIG sections will add more triggers.

## "MBRF" - Mission Briefings

**Required:** Yes, for all versions. Not required for Melee.  
**Validation:** Must be a multiple of 2400 bytes.

This section contains all of the mission briefings shown by the players.

See "TRIG" section for format, as it is exactly the same except for the conditions. In this section the 16 conditions are still there, they are all null except for the very first condition, which only has a condition byte of 13. See [Mission Briefing Actions List](#mission-briefing-actions-list) in the appendix for the action bytes for the mission briefing actions.

This section can be split. Additional MBRF sections will add more briefing triggers.

## "SPRP" - Scenario Properties

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be size of 4 bytes.

### Data Structure
- **u16:** String number of the scenario name
- **u16:** String number of the scenarios description

A string index of 0 for the map name will default it to its file name. A string index of 0 description will default to a predefined string.

## "FORC" - Force Settings

**Required:** Yes, for all versions and all game types.  
**Validation:** Must be less than or equal to 20 bytes.

This section specifies the forces and the information about them.

### Data Structure
- **u8[8]:** 1 byte for each active player, specifying which of the 4 forces (0-based) that the player's on
- **u16[4]:** 1 integer for each force, string number of the name of the force
- **u8[4]:** 1 byte for each force specifying the properties:
  - **Bit 0** - Random start location
  - **Bit 1** - Allies
  - **Bit 2** - Allied victory
  - **Bit 3** - Shared vision
  - **Bit 4-7** - Unused

Notes about FORC:
- If there is no string specified for a force name, it will default to a "Force #" string
- If this section is less than 20 bytes, the remaining bytes are defaulted to 0
- Players can be on a force greater than 4, however they will not appear in the game lobby

## "WAV " - WAV String Indexes

**Required:** No

There are 512 wav entries regardless of how many are actually used.

### Data Structure
- **u32[512]:** 1 long for each WAV. Indicates a string index is used for a WAV path in the MPQ. If the entry is not used, it will be 0.

## "UNIS" - Unit Settings

**Required:** Yes, for Vanilla and Hybrid (in Original mode). Not required for Melee.  
**Validation:** Must be size of 4048 bytes.  
In Brood War scenarios, this section is replaced by "UNIx".

This section contains the unit settings for the level:

### Data Structure
- **u8[228]:** 1 byte for each unit, in order of Unit ID
  - **00** - Unit does not use default settings
  - **01** - Unit does use default settings
- **u32[228]:** Hit points for unit (Note the displayed value is this value / 256, with the low byte being a fractional HP value)
- **u16[228]:** Shield points, in order of Unit ID
- **u8[228]:** Armor points, in order of Unit ID
- **u16[228]:** Build time (1/60 seconds), in order of Unit ID
- **u16[228]:** Mineral cost, in order of Unit ID
- **u16[228]:** Gas cost, in order of Unit ID
- **u16[228]:** String number, in order of Unit ID
- **u16[100]:** Base weapon damage the weapon does, in weapon ID order (see [List of Unit Weapon IDs](#list-of-unit-weapon-ids))
- **u16[100]:** Upgrade bonus weapon damage, in weapon ID order

## "UPGS" - Upgrade Settings

**Required:** Yes, for Vanilla and Hybrid (in Original mode). Not required for Melee.  
**Validation:** Must be size of 598 bytes.  
In Brood War scenarios, this section is replaced by "UPGx".

This section contains upgrade settings:

### Data Structure
- **u8[46]:** 1 byte per each upgrade, in order of upgrade id
  - **00** - Upgrade uses custom settings
  - **01** - Upgrade uses default settings
- **u16[46]:** 1 integer per upgrade, base mineral cost for each upgrade, in order of upgrade id
- **u16[46]:** 1 integer per upgrade, mineral cost factor for each upgrade, in order of upgrade id
- **u16[46]:** 1 integer per upgrade, base gas cost for each upgrade, in order of upgrade id
- **u16[46]:** 1 integer per upgrade, gas cost factor for each upgrade, in order of upgrade id
- **u16[46]:** 1 integer per upgrade, base time for each upgrade, in order of upgrade id
- **u16[46]:** 1 integer per upgrade, time factor for each upgrade, in order of upgrade id

See [List of Upgrade IDs](#list-of-upgrade-ids) for upgrade ids.

## "TECS" - Tech Settings

**Required:** Yes, for Vanilla and Hybrid (in Original mode). Not required for Melee.  
**Validation:** Must be size of 216 bytes.  
In Brood War scenarios, this section is replaced by "TECx".

This section contains technology/special abilities settings:

### Data Structure
- **u8[24]:** 1 byte per each technology, specifies if the tech overrides the default settings. In order of technology id
  - **00** - Technology uses custom settings
  - **01** - Technology uses default settings
- **u16[24]:** Mineral cost to develop technology. In order of technology id
- **u16[24]:** Gas cost to develop technology. In order of technology id
- **u16[24]:** Time required to develop technology. In order of technology id
- **u16[24]:** Energy cost to cast technology/special ability. In order of technology id

See [List of Technology IDs](#list-of-technology-ids) for technology ids. 

## "SWNM" - Switch Names

**Required:** No

This section contains the strings used for each switch. There are 256 switches, and can't be any more or any less.

### Data Structure
- **u32[256]:** One long for each switch, specifies the string number for the name of each switch. Unnamed switches will have an index of 0, and have a default switch name.

## "COLR" - Player Colors

**Required:** Yes, for Brood War only and all game types.  
**Validation:** Must be size of 8 bytes.

This section indicates what color each player is, but only has effect on Brood War.

### Data Structure
- **u8[8]:** 1 byte for each player, indicates the color of the player
  - **00** - Red (#F40404)
  - **01** - Blue (#0C48CC)
  - **02** - Teal (#2CB494)
  - **03** - Purple (#88409C)
  - **04** - Orange (#F88C14)
  - **05** - Brown (#703014)
  - **06** - White (#CCE0D0)
  - **07** - Yellow (#FCFC38)
  - **08** - Green (#088008)
  - **09** - Pale yellow (#FCFC7C)
  - **10** - Tan (#ECC4B0)
  - **11** - Azure (Neutral color, #4068D4)

Other values can be used but may have different results depending on the tileset. Any color value above 11 is an overflow. As of patch 1.18.6, values above 11 result in default player color.

When CRGB is present, this section still defines leaderboard colors.

## "CRGB" - Remastered Player Colors

**Required:** No, but can be in any map type including non-remaster maps.  
**Validation:** Must be size of 32 bytes.

### Data Structure
- **u8[8][3]:** 3 bytes for each player corresponding to an RGB color value
  - **u8:** R
  - **u8:** G
  - **u8:** B, or color ID for type 3
- **u8[8]:** Indicates how to select the color for each player
  - **0** - Random Predefined
  - **1** - Player's Choice
  - **2** - Custom RGB Color (RGB value for the corresponding player defined above)
  - **3** - Use color ID in the "B" color channel ("R" and "G" values appear to contain junk data); leaderboard color is still defined by COLR section and can be set independently

### SC:R Only color IDs
Extends the COLR section list of colors, but cannot be used in the COLR section.

- **12** - Pale Green (#74A47C)
- **13** - Blueish Grey (#7290B8)
- **14** - Cyan (#00E4FC)
- **15** - Pink (#FFC4E4)
- **16** - Olive (#808000)
- **17** - Lime (#D2F53C)
- **18** - Navy (#000080)
- **19** - Magenta (#F032E6)
- **20** - Grey (#808080)
- **21** - Black (#3C3C3C)
- **22+** - Random (can pick colors that have been used)

## "PUPx" - BW Upgrade Restrictions

**Required:** Yes, for Hybrid (in Expansion mode) and Brood War. Not required for Melee.  
**Validation:** Must be size of 2318 bytes.  
In Brood War scenarios this section replaces "UPGR".

This section is identical to UPGR section except it uses the Brood War set of 61 upgrades instead of the original 46. See [List of Upgrade IDs](#list-of-upgrade-ids) for details.

## "PTEx" - BW Tech Restrictions

**Required:** Yes, for Hybrid (in Expansion mode) and Brood War. Not required for Melee.  
**Validation:** Must be size of 1672 bytes.  
In Brood War scenarios this section replaces "PTEC".

This section is identical to PTEC section except it uses the Brood War set of 44 technologies instead of the original 24. See [List of Technology IDs](#list-of-technology-ids) for details.

## "UNIx" - BW Unit Settings

**Required:** Yes, for Hybrid (in Expansion mode) and Brood War. Not required for Melee.  
**Validation:** Must be size of 4168 bytes.  
In Brood War scenarios this section replaces "UNIS".

This section is identical to UNIS section except it uses the Brood War set of 130 weapons instead of the original 100. See [List of Unit Weapon IDs](#list-of-unit-weapon-ids) for details.

## "UPGx" - BW Upgrade Settings

**Required:** Yes, for Hybrid (in Expansion mode) and Brood War. Not required for Melee.  
**Validation:** Must be size of 794 bytes.  
In Brood War scenarios this section replaces "UPGS".

This section is the same as UPGS except it uses the Brood War set of 61 upgrades instead of the original 46, and there is an unused byte after the first set:

### Data Structure
- **u8[61]:** 1 byte per each upgrade, in order of upgrade id
  - **00** - Upgrade uses custom settings
  - **01** - Upgrade uses default settings
- **u8:** Unused
- **u16[61]:** 1 integer per upgrade, base mineral cost for each upgrade, in order of upgrade id
- **u16[61]:** 1 integer per upgrade, mineral cost factor for each upgrade, in order of upgrade id
- **u16[61]:** 1 integer per upgrade, base gas cost for each upgrade, in order of upgrade id
- **u16[61]:** 1 integer per upgrade, gas cost factor for each upgrade, in order of upgrade id
- **u16[61]:** 1 integer per upgrade, base time for each upgrade, in order of upgrade id
- **u16[61]:** 1 integer per upgrade, time factor for each upgrade, in order of upgrade id

## "TECx" - BW Tech Settings

**Required:** Yes, for Hybrid (in Expansion mode) and Brood War. Not required for Melee.  
**Validation:** Must be size of 396 bytes.  
In Brood War scenarios this section replaces "TECS".

This section is identical to TECS section except it uses the Brood War set of 44 technologies instead of the original 24.

# Appendix

A set of references and IDs that should help you easier in the trigger section and the technology/player ids, etc:

## Trigger Conditions List

- **0** = No Condition
- **1** = Countdown Timer(Comparison, QNumber)
- **2** = Command(Player, Comparison, TUnit, QNumber)
- **3** = Bring(Player, Comparison, TUnit, Loc, QNumber)
- **4** = Accumulate(Player, Comparison, QNumber, ResType)
- **5** = Kill(Player, Comparison, TUnit, QNumber)
- **6** = Command the Most(TUnit)
- **7** = Commands the Most At(TUnit, Loc)
- **8** = Most Kills(TUnit)
- **9** = Highest Score(Score)
- **10** = Most Resources(ResType)
- **11** = Switch(Switch)
- **12** = Elapsed Time(Comparison, QNumber)
- **13** = Data is a Mission Briefing. Conditions are N/A (Same as Never)
- **14** = Opponents(Player, Comparison, QNumber)
- **15** = Deaths(Player, Comparison, TUnit, QNumber)
- **16** = Command the Least(TUnit)
- **17** = Command the Least At(TUnit, Loc)
- **18** = Least Kills(TUnit)
- **19** = Lowest Score(Score)
- **20** = Least Resources(ResType)
- **21** = Score(Player, Comparison, Score, QNumber)
- **22** = Always (Same as No Condition)
- **23** = Never

## Trigger Actions List

- **0** = No Action
- **1** = Victory
- **2** = Defeat
- **3** = Preserve Trigger
- **4** = Wait(Time)
- **5** = Pause Game (Single player only)
- **6** = Unpause Game (Single player only)
- **7** = Transmission(Text, Unit, Loc, Time, Modifier, Wave, WavTime)
- **8** = Play WAV(Wav, WavTime)
- **9** = Display Text Message(Text)
- **10** = Center View(Loc)
- **11** = Create Unit with Properties(Player, Unit, Number, Loc, UnitProp)
- **12** = Set Mission Objectives(Text)
- **13** = Set Switch(Switch, SwAction)
- **14** = Set Countdown Timer(Time, Modifier)
- **15** = Run AI Script(AIScript)
- **16** = Run AI Script At Location(AIScript)
- **17** = Leader Board (Control) (Text, TUnit)
- **18** = Leader Board (Control At Location) (Text, TUnit, Loc)
- **19** = Leader Board (Resources) (Text, ResType)
- **20** = Leader Board (Kills) (Text, TUnit)
- **21** = Leader Board (Points) (Text, Score)
- **22** = Kill Unit (Player, TUnit)
- **23** = Kill Unit At Location(Player, TUnit, Number, Loc)
- **24** = Remove Unit(Player, TUnit)
- **25** = Remove Unit At Location(Player, TUnit, Number, Loc)
- **26** = Set Resources(Player, Number, Modifier, ResType)
- **27** = Set Score(Player, Number, Modifier, Score)
- **28** = Minimap Ping(Loc)
- **29** = Talking Portrait(Unit, Time)
- **30** = Mute Unit Speech
- **31** = Unmute Unit Speech
- **32** = Leaderboard Computer Players(State)
- **33** = Leaderboard Goal (Control) (Text, TUnit, Number)
- **34** = Leaderboard Goal (Control At Location) (Text, TUnit, Number, Loc)
- **35** = Leaderboard Goal (Resources) (Text, TUnit, Number, ResType)
- **36** = Leaderboard Goal (Kills) (Text, TUnit, Number)
- **37** = Leaderboard Goal (Points) (Text, Number, Score)
- **38** = Move Location(Player, TUnit, SLoc, DLoc)
- **39** = Move Unit(Player, TUnit, Number, SLoc, DLoc)
- **40** = Leaderboard (Greed) (Number)
- **41** = Set Next Scenario(Text) (Single player only)
- **42** = Set Doodad State(Player, TUnit, Loc, State)
- **43** = Set Invincibility(Player, TUnit, Loc, State)
- **44** = Create Unit(Player, Unit, Number, Loc)
- **45** = Set Deaths(Player, TUnit, Number, Modifier)
- **46** = Order(Player, TUnit, SLoc, DLoc, Order)
- **47** = Comment(Text)
- **48** = Give Units to Player(SPlayer, DPlayer, TUnit, Number, Loc)
- **49** = Modify Unit Hit Points(Player, TUnit, Number, ModAmount, Loc)
- **50** = Modify Unit Energy(Player, TUnit, Number, ModAmount, Loc)
- **51** = Modify Unit Shield Points(Player, TUnit, Number, ModAmount, Loc)
- **52** = Modify Unit Resource Amount(Player, Number, ModAmount, Loc)
- **53** = Modify Unit Hanger Count(Player, TUnit, Number, ModAmount, Loc)
- **54** = Pause Timer
- **55** = Unpause Timer
- **56** = Draw
- **57** = Set Alliance Status(Player, AllyStatus)
- **58** = Disable Debug Mode (Single player only)
- **59** = Enable Debug Mode (Single player only)

## Mission Briefing Actions List

- **0** - No Action
- **1** - Wait(Time)
- **2** - Play WAV(Wave, WavTime)
- **3** - Text Message(Text, Time)
- **4** - Mission Objectives(Text)
- **5** - Show Portrait(Unit, Slot)
- **6** - Hide Portrait(Slot)
- **7** - Display Speaking Portrait(Slot, Time)
- **8** - Transmission(Text, Slot, Time, Modifier, Wave, WavTime)
- **9** - Skip Tutorial Enabled

## Switch States

- **2** = Switch is set
- **3** = Switch is cleared

## Numeric Comparisons

- **0** = At least
- **1** = At most
- **10** = Exactly

## Score Types

- **0** = Total
- **1** = Units
- **2** = Buildings
- **3** = Units and Buildings
- **4** = Kills
- **5** = Razings
- **6** = Kills and Razings
- **7** = Custom

## Resource Types

- **0** = Ore
- **1** = Gas
- **2** = Ore and Gas

## Alliance Statuses

- **0** = Enemy
- **1** = Ally
- **2** = Allied Victory

## Unit Orders

- **0** = Move
- **1** = Patrol
- **2** = Attack

## Action States

- **4** = Enabled/Set switch
- **5** = Disabled/Clear switch
- **6** = Toggle/Toggle switch
- **11** = Randomize switch

## Number Modifiers

- **7** = Set to
- **8** = Add
- **9** = Subtract

## Trigger Unit Types

- All normal units (0-227)
- **228** = None
- **229** = Any unit
- **230** = Men
- **231** = Buildings
- **232** = Factories

## List of Players/Group IDs

- **0** = Player 1
- **1** = Player 2
- **2** = Player 3
- **3** = Player 4
- **4** = Player 5
- **5** = Player 6
- **6** = Player 7
- **7** = Player 8
- **8** = Player 9
- **9** = Player 10
- **10** = Player 11
- **11** = Player 12
- **12** = None (Unused, One-entry Overflow in some cases)
- **13** = Current Player
- **14** = Foes
- **15** = Allies
- **16** = Neutral Players
- **17** = All Players
- **18** = Force 1
- **19** = Force 2
- **20** = Force 3
- **21** = Force 4
- **22** = Unused 1
- **23** = Unused 2
- **24** = Unused 3
- **25** = Unused 4
- **26** = Non Allied Victory Players

## List of Technology IDs

- **0** = Stim Packs
- **1** = Lockdown
- **2** = EMP Shockwave
- **3** = Spider Mines
- **4** = Scanner Sweep
- **5** = Siege Mode
- **6** = Defensive Matrix
- **7** = Irradiate
- **8** = Yamato Gun
- **9** = Cloaking Field
- **10** = Personnel Cloaking
- **11** = Burrowing
- **12** = Infestation
- **13** = Spawn Broodling
- **14** = Dark Swarm
- **15** = Plague
- **16** = Consume
- **17** = Ensnare
- **18** = Parasite
- **19** = Psionic Storm
- **20** = Hallucination
- **21** = Recall
- **22** = Stasis Field
- **23** = Archon Warp
- **24** = Restoration
- **25** = Disruption Web
- **26** = Unused 26
- **27** = Mind Control
- **28** = Dark Archon Meld
- **29** = Feedback
- **30** = Optical Flare
- **31** = Maelstorm
- **32** = Lurker Aspect
- **33** = Unused 33
- **34** = Healing
- **35** = Unused 35
- **36** = Unused 36
- **37** = Unused 37
- **38** = Unused 38
- **39** = Unused 39
- **40** = Unused 40
- **41** = Unused 41
- **42** = Unused 42
- **43** = Unused 43

## List of Upgrade IDs

- **0** = Terran Infantry Armor
- **1** = Terran Vehicle Plating
- **2** = Terran Ship Plating
- **3** = Zerg Carapace
- **4** = Zerg Flyer Caparace
- **5** = Protoss Armor
- **6** = Protoss Plating
- **7** = Terran Infantry Weapons
- **8** = Terran Vehicle Weapons
- **9** = Terran Ship Weapons
- **10** = Zerg Melee Attacks
- **11** = Zerg Missile Attacks
- **12** = Zerg Flyer Attacks
- **13** = Protoss Ground Weapons
- **14** = Protoss Air Weapons
- **15** = Protoss Plasma Shields
- **16** = U-238 Shells
- **17** = Ion Thrusters
- **18** = Burst Lasers (Unused)
- **19** = Titan Reactor (SV +50)
- **20** = Ocular Implants
- **21** = Moebius Reactor (Ghost +50)
- **22** = Apollo Reactor (Wraith +50)
- **23** = Colossus Reactor (BC +50)
- **24** = Ventral Sacs
- **25** = Antennae
- **26** = Pneumatized Carapace
- **27** = Metabolic Boost
- **28** = Adrenal Glands
- **29** = Muscular Augments
- **30** = Grooved Spines
- **31** = Gamete Meiosis (Queen +50)
- **32** = Metasynaptic Node (Defiler +50)
- **33** = Singularity Charge
- **34** = Leg Enhancements
- **35** = Scarab Damage
- **36** = Reaver Capacity
- **37** = Gravitic Drive
- **38** = Sensor Array
- **39** = Gravitic Boosters
- **40** = Khaydarin Amulet (HT +50)
- **41** = Apial Sensors
- **42** = Gravitic Thrusters
- **43** = Carrier Capacity
- **44** = Khaydarin Core (Arbiter +50)
- **45** = Unknown Upgrade45
- **46** = Unknown Upgrade46
- **47** = Argus Jewel (Corsair +50)
- **48** = Unknown Upgrade48
- **49** = Argus Talisman (DA +50)
- **50** = Unknown Upgrade50
- **51** = Caduceus Reactor (Medic +50)
- **52** = Chitinous Plating
- **53** = Anabolic Synthesis
- **54** = Charon Booster
- **55** = Unknown Upgrade55
- **56** = Unknown Upgrade56
- **57** = Unknown Upgrade57
- **58** = Unknown Upgrade58
- **59** = Unknown Upgrade59
- **60** = Unknown Upgrade60

## List of Unit Weapon IDs

- **0** = Gauss Rifle (Normal)
- **1** = Gauss Rifle (Jim Raynor-Marine)
- **2** = C-10 Canister Rifle (Normal)
- **3** = C-10 Canister Rifle (Sarah Kerrigan)
- **4** = Fragmentation Grenade (Normal)
- **5** = Fragmentation Grenade (Jim Raynor-Vulture)
- **6** = Spider Mines
- **7** = Twin Autocannons (Normal)
- **8** = Hellfire Missile Pack (Normal)
- **9** = Twin Autocannons (Alan Schezar)
- **10** = Hellfire Missile Pack (Alan Schezar)
- **11** = Arclite Cannon (Normal)
- **12** = Arclite Cannon (Edmund Duke)
- **13** = Fusion Cutter
- **14** = Fusion Cutter (Harvest)
- **15** = Gemini Missiles (Normal)
- **16** = Burst Lasers (Normal)
- **17** = Gemini Missiles (Tom Kazansky)
- **18** = Burst Lasers (Tom Kazansky)
- **19** = ATS Laser Battery (Normal)
- **20** = ATA Laser Battery (Normal)
- **21** = ATS Laser Battery (Norad II+Mengsk+DuGalle)
- **22** = ATA Laser Battery (Norad II+Mengsk+DuGalle)
- **23** = ATS Laser Battery (Hyperion)
- **24** = ATA Laser Battery (Hyperion)
- **25** = Flame Thrower (Normal)
- **26** = Flame Thrower (Gui Montag)
- **27** = Arclite Shock Cannon (Normal)
- **28** = Arclite Shock Cannon (Edmund Duke)
- **29** = Longbolt Missile
- **30** = Yamato Gun
- **31** = Nuclear Missile
- **32** = Lockdown
- **33** = EMP Shockwave
- **34** = Irradiate
- **35** = Claws (Normal)
- **36** = Claws (Devouring One)
- **37** = Claws (Infested Kerrigan)
- **38** = Needle Spines (Normal)
- **39** = Needle Spines (Hunter Killer)
- **40** = Kaiser Blades (Normal)
- **41** = Kaiser Blades (Torrasque)
- **42** = Toxic Spores (Broodling)
- **43** = Spines
- **44** = Spines (Harvest)
- **45** = Acid Spray (Unused)
- **46** = Acid Spore (Normal)
- **47** = Acid Spore (Kukulza-Guardian)
- **48** = Glave Wurm (Normal)
- **49** = Glave Wurm (Kukulza-Mutalisk)
- **50** = Venom (Unused-Defiler)
- **51** = Venom (Unused-Defiler Hero)
- **52** = Seeker Spores
- **53** = Subterranean Tentacle
- **54** = Suicide (Infested Terran)
- **55** = Suicide (Scourge)
- **56** = Parasite
- **57** = Spawn Broodlings
- **58** = Ensnare
- **59** = Dark Swarm
- **60** = Plague
- **61** = Consume
- **62** = Particle Beam
- **63** = Particle Beam (Harvest)
- **64** = Psi Blades (Normal)
- **65** = Psi Blades (Fenix-Zealot)
- **66** = Phase Disruptor (Normal)
- **67** = Phase Disruptor (Fenix-Dragoon)
- **68** = Psi Assault (Normal-Unused)
- **69** = Psi Assault (Tassadar+Aldaris)
- **70** = Psionic Shockwave (Normal)
- **71** = Psionic Shockwave (Tassadar/Zeratul Archon)
- **72** = Unknown72
- **73** = Dual Photon Blasters (Normal)
- **74** = Anti-matter Missiles (Normal)
- **75** = Dual Photon Blasters (Mojo)
- **76** = Anti-matter Missiles (Mojo)
- **77** = Phase Disruptor Cannon (Normal)
- **78** = Phase Disruptor Cannon (Danimoth)
- **79** = Pulse Cannon
- **80** = STS Photon Cannon
- **81** = STA Photon Cannon
- **82** = Scarab
- **83** = Stasis Field
- **84** = Psi Storm
- **85** = Warp Blades (Zeratul)
- **86** = Warp Blades (Dark Templar Hero)
- **87** = Missiles (Unused)
- **88** = Laser Battery1 (Unused)
- **89** = Tormentor Missiles (Unused)
- **90** = Bombs (Unused)
- **91** = Raider Gun (Unused)
- **92** = Laser Battery2 (Unused)
- **93** = Laser Battery3 (Unused)
- **94** = Dual Photon Blasters (Unused)
- **95** = Flechette Grenade (Unused)
- **96** = Twin Autocannons (Floor Trap)
- **97** = Hellfire Missile Pack (Wall Trap)
- **98** = Flame Thrower (Wall Trap)
- **99** = Hellfire Missile Pack (Floor Trap)
- **100** = Neutron Flare
- **101** = Disruption Web
- **102** = Restoration
- **103** = Halo Rockets
- **104** = Corrosive Acid
- **105** = Mind Control
- **106** = Feedback
- **107** = Optical Flare
- **108** = Maelstrom
- **109** = Subterranean Spines
- **110** = Gauss Rifle0 (Unused)
- **111** = Warp Blades (Normal)
- **112** = C-10 Canister Rifle (Samir Duran)
- **113** = C-10 Canister Rifle (Infested Duran)
- **114** = Dual Photon Blasters (Artanis)
- **115** = Anti-matter Missiles (Artanis)
- **116** = C-10 Canister Rifle (Alexei Stukov)
- **117** = Gauss Rifle1 (Unused)
- **118** = Gauss Rifle2 (Unused)
- **119** = Gauss Rifle3 (Unused)
- **120** = Gauss Rifle4 (Unused)
- **121** = Gauss Rifle5 (Unused)
- **122** = Gauss Rifle6 (Unused)
- **123** = Gauss Rifle7 (Unused)
- **124** = Gauss Rifle8 (Unused)
- **125** = Gauss Rifle9 (Unused)
- **126** = Gauss Rifle10 (Unused)
- **127** = Gauss Rifle11 (Unused)
- **128** = Gauss Rifle12 (Unused)
- **129** = Gauss Rifle13 (Unused)
- **130** = None

## Complete Modifier List

- **0** = Condition: >= (greater than or equal to)
- **1** = Condition: <= (less than or equal to)
- **2** = Condition: == TRUE (Is True)
- **3** = Condition: == FALSE (Is False)
- **4** = Action: = TRUE (Set to True)
- **5** = Action: = FALSE (Set to False)
- **6** = Action: NOT (toggle)
- **7** = Action: = (Set to)
- **8** = Action: += (Add)
- **9** = Action: -= (Subtract)
- **10** = Condition: == (Exactly)
- **11** = Action: Randomize