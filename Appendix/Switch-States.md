# Switch States

This page documents the possible states of switches used in StarCraft triggers and conditions.

## Overview

Switches in StarCraft are binary flags (on/off states) that can be checked and manipulated by triggers. They are commonly used to track game states, progress, and conditions. When checking a switch in a trigger condition, these values define which state of the switch is being tested.

## Values

| ID | Name | Description |
|----|------|-------------|
| 2 | Set | The switch is turned on (true/1) |
| 3 | Cleared | The switch is turned off (false/0) |

## Usage

These values are used in trigger conditions that check switch states, and are stored in the [TRIG](../Sections/TRIG.md) section's condition data. When using the "Switch" condition (ID 11), the switch state value determines which state of the switch will satisfy the condition.

Switch names are defined in the [SWNM](../Sections/SWNM.md) section, which allows map creators to assign meaningful names to switches for easier identification.

When setting a switch using trigger actions, different values are used:
- Set (turns the switch on)
- Clear (turns the switch off)
- Toggle (changes the switch to the opposite state)
- Randomize (randomly sets the switch on or off)

## Notes

- StarCraft supports up to 256 switches per map (0-255).
- Switches are global variables that persist throughout the game.
- Switches are commonly used for tracking mission objectives, quest progress, and other game state information.
- Switch IDs used in trigger conditions and actions are 0-based.

## Related References

- [Trigger Conditions](Trigger-Conditions.md)
- [Trigger Actions](Trigger-Actions.md)
- [SWNM Section](../Sections/SWNM.md)