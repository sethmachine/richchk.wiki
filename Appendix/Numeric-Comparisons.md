# Numeric Comparisons

This page documents the comparison operators used in trigger conditions that compare numeric values.

## Overview

Numeric comparisons are used in many trigger conditions to determine how a value should be compared against a target value. These comparisons are essential for conditions that check quantities, resources, time, and other numeric values.

## Values

| ID | Name | Symbol | Description |
|----|------|--------|-------------|
| 0 | At least | ≥ | The condition is true if the actual value is greater than or equal to the specified value |
| 1 | At most | ≤ | The condition is true if the actual value is less than or equal to the specified value |
| 10 | Exactly | = | The condition is true if the actual value is exactly equal to the specified value |

## Usage

These values are used in trigger conditions that involve numeric comparisons, such as:

- **Countdown Timer**: Check if the timer is at least/at most/exactly a certain value
- **Command**: Check if a player has at least/at most/exactly a certain number of units
- **Bring**: Check if a player has at least/at most/exactly a certain number of units at a location
- **Accumulate**: Check if a player has at least/at most/exactly a certain amount of resources
- **Kill**: Check if a player has killed at least/at most/exactly a certain number of units
- **Deaths**: Check if a certain number of units have died
- **Elapsed Time**: Check if at least/at most/exactly a certain amount of time has passed
- **Opponents**: Check if a player has at least/at most/exactly a certain number of opponents
- **Score**: Check if a player has at least/at most/exactly a certain score

## Notes

- The comparison type is stored as a byte value in the trigger condition data.
- The Exactly (10) value uses ID 10 rather than 2, likely for easier differentiation.
- These values are consistent across all numeric comparison conditions in the game.
- The original StarEdit interface presents these options as dropdown selections for clarity.

## Related References

- [Trigger Conditions](Trigger-Conditions.md)
- [Score Types](Score-Types.md)
- [Resource Types](Resource-Types.md)