# StarCraft Scenario.chk File Format Wiki

Welcome to the StarCraft Scenario.chk File Format Wiki. This wiki documents the binary structure of the Scenario.chk file, which contains all map data for StarCraft and StarCraft: Brood War maps.

## What is Scenario.chk?

The Scenario.chk file is the primary data file for StarCraft maps (.scm, .scx files). It contains all information about a map:
- Terrain and tileset data
- Unit placements
- Player information
- Triggers and mission objectives
- Custom properties and settings

Every map in StarCraft has a Scenario.chk file that defines all of its content and behavior.

## How to Use This Wiki

This wiki is organized into two main sections:

### [Scenario.chk Format](Scenario.chk.md)

General information about the Scenario.chk file format, including:
- Overall file structure
- How sections are organized
- Common properties and parsing information

### [Sections](Sections/README.md)

Documentation for each section in the Scenario.chk file. Each section is identified by a 4-character code and contains specific map data:

| Section | Description | Details |
|---------|-------------|---------|
| TYPE | Map Type | [Details](Sections/TYPE.md) |
| VER  | Format Version | [Details](Sections/VER.md) |
| IVER/IVE2 | Map Version | [Details](Sections/IVER.md) |
| MTXM | StarCraft Terrain | [Details](Sections/MTXM.md) |
| UNIT | Placed Units | [Details](Sections/UNIT.md) |
| TRIG | Triggers | [Details](Sections/TRIG.md) |
| ... | *and many more* | [See all sections](Sections/README.md) |

### [Appendix](Appendix/README.md)

Reference information used throughout the Scenario.chk format:
- Unit, upgrade, and technology IDs
- Trigger condition and action codes
- Flag values and constants
- Game mechanic reference data

## For Map Makers

If you're creating or editing StarCraft maps, the information in this wiki can help you:
- Understand the data structure behind StarCraft maps
- Troubleshoot map issues by examining the raw data
- Create tools for working with Scenario.chk files
- Learn about the technical implementation of StarCraft map features