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

This wiki provides comprehensive documentation of the Scenario.chk file format in a single consolidated document:

### [Scenario.chk Format Documentation](Scenario.chk.md)

The documentation includes:

- Overview of the CHK file format
- Detailed documentation for all sections (TYPE, VER, IVER, etc.)
- Data structures for each section with proper data types
- Requirements and validation rules
- Comprehensive appendix with reference information:
  - Trigger condition and action codes
  - Unit, upgrade, and technology IDs
  - Player/Group IDs
  - Score and resource types
  - Flag values and constants
  - Game mechanic reference data

The document includes a detailed table of contents for easy navigation and cross-references between sections.

## For Map Makers

If you're creating or editing StarCraft maps, the information in this wiki can help you:
- Understand the data structure behind StarCraft maps
- Troubleshoot map issues by examining the raw data
- Create tools for working with Scenario.chk files
- Learn about the technical implementation of StarCraft map features