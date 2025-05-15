# StarCraft Scenario.chk Wiki Documentation Project

This repository contains comprehensive wiki documentation for the StarCraft Scenario.chk file format. The documentation is organized in a wiki structure with markdown files.

## Structure

The wiki is organized into three main parts:

1. **Home.md** - Main landing page with overview and navigation
2. **Sections/** - Documentation for each section in the Scenario.chk file
3. **Appendix/** - Reference information and data values used throughout the format

## Contents

- **63 total markdown files** created
- **Core navigation files**:
  - Home.md - Main landing page with wiki overview
  - Scenario.chk.md - Format overview explaining file structure
  - Sections/README.md - Section list and organized navigation
  - Appendix/README.md - Reference list and categorized information

- **Section files (41)**:
  - 5 high-quality detailed section files with complete documentation:
    - TYPE.md - Map Type section
    - VER.md - Format Version section
    - TRIG.md - Triggers section
    - UNIT.md - Placed Units section 
    - DIM.md - Map Dimensions section
    - ERA.md - Tileset section
    - SIDE.md - Player Races section
    - MTXM.md - StarCraft Terrain section
  - 33 basic section files with fundamental information

- **Appendix files (17)**:
  - 4 high-quality detailed reference files:
    - Trigger-Conditions.md - Trigger conditions reference
    - Trigger-Actions.md - Trigger actions reference
    - Switch-States.md - Switch state values
    - Numeric-Comparisons.md - Numeric comparison values
    - Resource-Types.md - Resource type values
  - 12 basic reference files with core information

## Helper Scripts

Several helper scripts are included to assist with managing content:

1. **extract_section_content.sh** - Extracts content for a specific section
   ```
   ./extract_section_content.sh "UNIT"
   ```

2. **extract_appendix_content.sh** - Extracts content for a specific appendix item
   ```
   ./extract_appendix_content.sh "Resource_Types"
   ```

3. **process_all_sections.sh** - Attempts to process all sections at once
   ```
   ./process_all_sections.sh
   ```

4. **fix_remaining_files.sh** - Fills in basic content for placeholder files
   ```
   ./fix_remaining_files.sh
   ```

## Next Steps for Further Improvement

1. **Enhance remaining section files** - Add more detailed explanations for all remaining section files
2. **Expand reference data** - Fill in specific ID values and constants for appendix files
3. **Add examples** - Include example values and use cases for each section
4. **Improve cross-references** - Ensure all related sections are properly linked
5. **Add diagrams** - Create visual diagrams for complex sections like TRIG and UNIT

## Source

The documentation is based on the Staredit Network Wiki's Scenario.chk page, which has been archived in the local/ directory for reference.