# Trigger Conditions List

This page documents all possible condition types used in the [TRIG](../Sections/TRIG.md) section of Scenario.chk files. Trigger conditions determine when a trigger will activate based on game events or states.

## Condition Types

| ID | Condition | Parameters |
|----|-----------|------------|
| 0 | No Condition | *None* |
| 1 | Countdown Timer | Comparison, QNumber |
| 2 | Command | Player, Comparison, TUnit, QNumber |
| 3 | Bring | Player, Comparison, TUnit, Location, QNumber |
| 4 | Accumulate | Player, Comparison, QNumber, ResourceType |
| 5 | Kill | Player, Comparison, TUnit, QNumber |
| 6 | Command the Most | TUnit |
| 7 | Commands the Most At | TUnit, Location |
| 8 | Most Kills | TUnit |
| 9 | Highest Score | ScoreType |
| 10 | Most Resources | ResourceType |
| 11 | Switch | Switch, SwitchState |
| 12 | Elapsed Time | Comparison, QNumber |
| 13 | Mission Briefing | *Data is a Mission Briefing. Conditions are N/A (Same as Never)* |
| 14 | Opponents | Player, Comparison, QNumber |
| 15 | Deaths | Player, Comparison, TUnit, QNumber |
| 16 | Command the Least | TUnit |
| 17 | Command the Least At | TUnit, Location |
| 18 | Least Kills | TUnit |
| 19 | Lowest Score | ScoreType |
| 20 | Least Resources | ResourceType |
| 21 | Score | Player, Comparison, ScoreType, QNumber |
| 22 | Always | *Same as No Condition* |
| 23 | Never | *None* |

## Parameter Types

### Player
Refers to a player or group of players. See [Players and Group IDs](Players-Group-IDs.md) for possible values.

### Comparison
Specifies how to compare numeric values. See [Numeric Comparisons](Numeric-Comparisons.md) for possible values.

### TUnit
Specifies a unit type for trigger conditions. See [Trigger Unit Types](Trigger-Unit-Types.md) for possible values.

### Location
Refers to a location defined in the [MRGN](../Sections/MRGN.md) section.

### QNumber
A quantity number (integer) used for numeric comparisons.

### ResourceType
Specifies a resource type. See [Resource Types](Resource-Types.md) for possible values.

### ScoreType
Specifies a score type. See [Score Types](Score-Types.md) for possible values.

### Switch
Refers to a switch (0-255) defined in the [SWNM](../Sections/SWNM.md) section.

### SwitchState
Specifies a switch state. See [Switch States](Switch-States.md) for possible values.

## Behavior Notes

- Conditions with ID 0 and 22 are functionally the same, representing a condition that is always true.
- Condition ID 23 (Never) represents a condition that is never true.
- Condition ID 13 indicates the trigger is actually a mission briefing, defined in the [MBRF](../Sections/MBRF.md) section.
- Multiple conditions in a trigger use logical AND (all conditions must be true for the trigger to activate).

## Usage in TRIG Section

Each trigger in the [TRIG](../Sections/TRIG.md) section can have up to 16 conditions. The condition type is stored as a u32 value, followed by parameters specific to that condition type.

## Related References

- [Trigger Actions](Trigger-Actions.md)
- [Numeric Comparisons](Numeric-Comparisons.md)
- [Players and Group IDs](Players-Group-IDs.md)
- [Trigger Unit Types](Trigger-Unit-Types.md)