# "TRIG" - Triggers

## Overview

The TRIG section contains all the triggers in the map. This is one of the most complex sections in the Scenario.chk file, as it defines all the programmatic logic that controls events, conditions, and actions in the game.

## Requirements

- **Required**: Yes for all versions, but not required for Melee maps
- **Size**: Must be a multiple of 2400 bytes
- **Validation**: Section size must be divisible by 2400

## Data Structure

```
"TRIG" [u32 Section Size]
[Trigger 1 Data - 2400 bytes]
[Trigger 2 Data - 2400 bytes]
...
[Trigger N Data - 2400 bytes]
```

Each trigger is exactly 2400 bytes and follows this format:

### Conditions (320 bytes total)
Each trigger has 16 condition slots (20 bytes each), even if not all are used:

```
For each condition (16 slots):
  u32 Location Number (1-based, 0 = No Location) or EUD Bitmask if MaskFlag is "SC"
  u32 Group/Player that the condition applies to
  u32 Qualified number (how many/resource amount)
  u16 Unit ID condition applies to
  u8  Numeric comparison or switch state
  u8  Condition type
  u8  Resource type, score type, or Switch number (0-based)
  u8  Flags:
      Bit 0 - Unknown/unused
      Bit 1 - Enabled flag (1 = disabled/ignored)
      Bit 2 - Always display flag
      Bit 3 - Unit properties is used (for *.trg files)
      Bit 4 - Unit type is used
      Bit 5-7 - Unknown/unused
  u16 MaskFlag: "SC" (0x53, 0x43) for EUDs, 0 otherwise
```

### Actions (2048 bytes total)
Each trigger has 64 action slots (32 bytes each), even if not all are used:

```
For each action (64 slots):
  u32 Location or EUD Bitmask if MaskFlag is "SC"
  u32 String number for trigger text (0 = no string)
  u32 WAV string number (0 = no string)
  u32 Seconds/milliseconds of time
  u32 First Group/Player affected
  u32 Second group, secondary location, CUWP #, number, AI script, or switch
  u16 Unit type, score type, resource type, or alliance status
  u8  Action type
  u8  Number of units (0 = All Units), action state, unit order, or number modifier
  u8  Flags:
      Bit 0 - Ignore a wait/transmission once
      Bit 1 - Enabled flag (1 = disabled)
      Bit 2 - Always display flag
      Bit 3 - Unit properties is used
      Bit 4 - Unit type is used
      Bit 5-7 - Unknown/unused
  u8  Padding
  u16 MaskFlag: "SC" (0x53, 0x43) for EUDs, 0 otherwise
```

### Player Execution (32 bytes)
Following the conditions and actions, each trigger has execution data:

```
u32 Execution Flags:
    Bit 0 - All conditions are met, executing actions, cleared on next trigger loop
    Bit 1 - Ignore Defeat and Draw actions
    Bit 2 - Preserve trigger (can replace Preserve Trigger action)
    Bit 3 - Ignore execution
    Bit 4 - Ignore certain game-pausing actions until next trigger loop
    Bit 5 - Trigger has paused the game, ignoring subsequent Pause Game actions
    Bit 6 - Wait skipping disabled for this trigger, cleared on next trigger loop
    Bit 7-31 - Unknown/unused

u8[28] - Unknown/padding
```

## Description

Triggers are the primary programming mechanism in StarCraft maps. They allow map creators to define custom events, missions, and interactive elements. Each trigger consists of:

1. **Conditions**: Define when the trigger's actions will execute. A trigger can have up to 16 conditions, which must all be true for the trigger to activate (logical AND).

2. **Actions**: Define what happens when the trigger activates. A trigger can have up to 64 actions, which are executed in sequence from top to bottom.

3. **Execution Data**: Controls how and when the trigger executes, including preservation flags, defeat/draw handling, and game pause behavior.

The total number of triggers in a map can be calculated by dividing the TRIG section size by 2400.

## Notes

- The Conditions and Actions use many reference values defined in the Appendix, such as unit types, player IDs, and comparison operators.
- Even unused condition and action slots must be present in the file (filled with zeros).
- The "MaskFlag" field is used for Extended Unit Death (EUD) triggers, which are advanced triggers that manipulate game memory.
- Trigger execution is handled by the game engine during gameplay on a continuous loop.
- Conditions are checked continuously, and actions are executed when all conditions become true.
- The "Preserve Trigger" flag allows a trigger to execute multiple times instead of just once.

## Related Sections

- [MBRF](MBRF.md) - Mission Briefings
- [STR](STR.md) - String Data
- [WAV](WAV.md) - WAV String Indexes
- [MRGN](MRGN.md) - Locations

## Related Appendix References

- [Trigger Conditions](../Appendix/Trigger-Conditions.md)
- [Trigger Actions](../Appendix/Trigger-Actions.md)
- [Players and Group IDs](../Appendix/Players-Group-IDs.md)
- [Trigger Unit Types](../Appendix/Trigger-Unit-Types.md)