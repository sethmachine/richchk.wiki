# StarCraft Scenario.chk Wiki Documentation Project

This repository contains the wiki documentation for the StarCraft Scenario.chk file format. The documentation is organized in a wiki structure with markdown files.

## Structure

The wiki is organized into three main parts:

1. **Home.md** - Main landing page with overview and navigation
2. **Sections/** - Documentation for each section in the Scenario.chk file
3. **Appendix/** - Reference information and data values used throughout the format

## Contents

- **63 total markdown files** created
- **10 files with complete content**, including:
  - Home.md - Main landing page
  - Scenario.chk.md - Format overview
  - Sections/README.md - Section list and navigation
  - Sections/TYPE.md - Map type section
  - Sections/VER.md - Format version section
  - Sections/TRIG.md - Triggers section
  - Appendix/README.md - Appendix reference list
  - Appendix/Trigger-Conditions.md - Trigger conditions reference
  - Appendix/Trigger-Actions.md - Trigger actions reference
  - wiki-structure.md - Wiki organization documentation

- **53 files with template content** that needs to be filled in

## Helper Scripts

Two helper scripts are included to assist with filling in the remaining content:

1. **extract_section_content.sh** - Extracts content for a specific section
   ```
   ./extract_section_content.sh "UNIT"
   ```

2. **extract_appendix_content.sh** - Extracts content for a specific appendix item
   ```
   ./extract_appendix_content.sh "Resource_Types"
   ```

Both scripts extract content from the original HTML source file and provide instructions for updating the corresponding markdown file.

## Next Steps

1. Run the extraction scripts for each remaining section and appendix item
2. Fill in the template files with the extracted content
3. Update cross-references between files
4. Add examples, diagrams, or additional explanations where useful

## Source

The documentation is based on the Staredit Network Wiki's Scenario.chk page, which has been archived in the local/ directory.